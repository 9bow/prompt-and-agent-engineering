# Apéndice A. Guía rápida de parámetros de decodificación {#appendix-a}

Estos valores describen las configuraciones comunes de llama.cpp en la revisión `7de1119`. Una implementación particular puede usar valores específicos del modelo o anulaciones de servidor. Los parámetros de generación usan nombres de campo `/completion` nativos. El tamaño del contexto es una opción de inicio. [Declaraciones de parámetros en la fuente](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/common.h)

| Parámetro | Tipo | Valor predeterminado | Valores u orientación | Finalidad |
| --- | --- | --- | --- | --- |
| `temperature` | float | 0.8 | 0.0–2.0+ | Escalar los [logits](#logits){.term-link} |
| `top_k` | int | 40 | 0 (desactivado) o un entero positivo | Límite por posición en la clasificación |
| `top_p` | float | 0.95 | 0.0 – 1.0 | [Muestreo](#sampling){.term-link} por núcleo |
| `min_p` | float | 0.05 | 0.0–1.0 | Umbral relativo a la probabilidad máxima |
| `typical_p` | float | 1.0 | 0.0 – 1.0 | Muestreo típico |
| [`top_n_sigma`](#top-n-sigma) | float | −1 | n ≤ 0 lo desactiva | Umbral basado en la desviación estándar de los logits |
| `repeat_penalty` | float | 1.0 | 1 lo desactiva, valores mayores que 1 reducen la repetición | Penalización por repetición de tokens |
| `repeat_last_n` | int | 64 | 0 lo desactiva, −1 usa el tamaño del contexto | Ventana de historial en tokens |
| `presence_penalty` | float | 0.0 | 0 lo desactiva | [Un ajuste si el token aparece](#53-presence-penalty) |
| `frequency_penalty` | float | 0.0 | 0 lo desactiva | [Un ajuste por cada aparición](#54-frequency-penalty) |
| `mirostat` | int | 0 | 0, 1, 2 | Modo [Mirostat](#72-mirostat){.term-link} |
| `mirostat_tau` | float | 5.0 | Bits por token | Información propia media objetivo |
| `mirostat_eta` | float | 0.1 | 0.0–1.0 | Velocidad de adaptación |
| `seed` | int | −1 | −1 para inicialización aleatoria | Estado inicial del generador de números pseudoaleatorios |
| `n_predict` | int | −1 | −1 elimina este límite | Máximo de tokens nuevos. Siguen vigentes las demás condiciones de parada. |
| `stop` | Array de cadenas | [] | — | Secuencias de parada |
| `grammar` | Cadena | "" | — | Gramática [GBNF](#4-grammar-gbnf){.term-link} |
| `logit_bias` | Array de pares | `[]` | ID con un sesgo numérico o `false` | Modificar una puntuación o prohibir un token |
| `dry_multiplier` | float | 0.0 | 0.0–∞ | Penalización [DRY](#73-dry-dont-repeat-yourself){.term-link} |
| `xtc_threshold` | float | 0.1 | 0.0–1.0 | Umbral de XTC |
| `xtc_probability` | float | 0.0 | 0.0–1.0 | Probabilidad de XTC |
| `dynatemp_range` | float | 0.0 | 0.0–∞ | Intervalo de temperatura dinámica |
| `n_ctx` (CLI `--ctx-size`) | int | 0 | 0 usa el valor del modelo | Tamaño del contexto de trabajo |

---

## Otros métodos para elegir un token {#additional-samplers}

Estos parámetros son útiles cuando se reproduce una configuración existente o se ejecuta un experimento específico. Para una comparación inicial, comience con [temperatura y límites candidatos](#2-sampling).

**¿Cuánta incertidumbre queda en este paso?** La información propia de un token con probabilidad p es `−log₂ p` bits. La **entropía** es el valor medio de esa información para todos los posibles tokens siguientes. Multiplica la información de cada token por su probabilidad y suma los resultados.

| Probabilidades | Información propia por token | Entropía |
| --- | --- | --- |
| P(A) = 1 | −log₂ 1 = 0 bits | 1 × 0 = 0 bits |
| P(A) = ½, P(B) = ½ | −log₂ ½ = 1 bit | ½ × 1 + ½ × 1 = 1 bit |

En el primer caso ya sabemos cuál será el siguiente token. En el segundo, un bit basta para indicar cuál de los dos sigue. Incluso con entropía cero, la respuesta puede ser errónea. Por ejemplo, una gramática podría haber dejado un solo token válido.

!!! analogy "Analogía cotidiana"
    Sacas una bola al azar de una bolsa. Si todas son blancas, ya sabes el color. Si hay tantas blancas como azules, basta una respuesta de sí o no a «¿Es blanca?» para saberlo. Son los casos de 0 y 1 bit de la tabla.

### Temperatura dinámica {#dynamic-temperature}

En `llama.cpp`, la temperatura dinámica se adapta a la entropía de la distribución de corriente.

| Parámetro | Finalidad |
| --- | --- |
| `dynatemp_range` | Rango de variación alrededor de la temperatura base |
| `dynatemp_exponent` | Exposición de la curva de adaptación |

Para dos candidatos, la entropía máxima es de 1 bit. Para n candidatos es `log₂ n` bits. Cuando hay varios candidatos, [llama.cpp divides the entropy by this maximum](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/src/llama-sampler.cpp#L2153-L2171). Con el exponente predeterminado, cuanto más cerca esté esa fracción de 1, más cerca estará la temperatura del extremo superior de su rango. Si solo queda un candidato, cambiar la temperatura ya no puede afectar la elección.

---

## 2.2a. Top-N-Sigma y dispersión de los logits {#top-n-sigma}

[Top-K](#22-top-k) limita el número de candidatos. En `top_n_sigma`, n indica el número de desviaciones estándar. En la revisión estudiada, llama.cpp calcula el máximo y la desviación estándar σ de los logits disponibles, omitiendo los ya enmascarados con `−∞`. Si n > 0, conserva los candidatos con puntuación **mayor o igual que `max_logit − n × σ`**. Si n ≤ 0, esta etapa no tiene efecto. El valor predeterminado es n = −1. [Implementación de Top-N-Sigma](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/src/llama-sampler.cpp#L3210-L3246)

Toma logits `[4, 3, 2, 1, 0]`. Su media es 2 y la desviación estándar es `√((4 + 1 + 0 + 1 + 4) / 5) = √2 ≈ 1.41`. Cada fila a continuación aplica independientemente una configuración a esta misma entrada.

| Configuración | Regla de selección | Sobrevivir logits |
| --- | --- | --- |
| `top_n_sigma = 1` | Umbral `4 − 1.41 ≈ 2.59` | 4 y 3 |
| `top_n_sigma = 2` | Umbral `4 − 2 × 1.41 ≈ 1.17` | 4, 3 y 2 |
| `top_k = 2` | Las dos posiciones con mayor puntuación | 4 y 3 |

Un positivo mayor n baja el límite. Con cinco iguales logits, σ = 0 y `top_n_sigma = 1` conserva los cinco. En `top_k = 2`, solo sobreviven dos posiciones. [Top-P](#23-top-p-nucleus-sampling) ofrece otro criterio basado en la masa de probabilidad acumulativa.

!!! analogy "Analogía cotidiana"
    **Elegir un equipo de relevos.** Un entrenador puede llevar a los dos corredores más rápidos. Otra opción es tomar a todos dentro de un margen del líder, con el margen basado en la propagación de los tiempos de hoy. Si todos los corredores empatan, la segunda regla admite a todos. En el muestreador, un logit más grande es un mejor resultado, y n controla qué tan lejos está el líder de un candidato.

---

## 2.5 Muestreo típico (Locally Typical Sampling) {#25-typical-sampling-locally-typical-sampling}

| Parámetro | Tipo | Valor predeterminado | Desactivar con |
| --- | --- | --- | --- |
| `typical_p` | flotar (0-1) | 1.0 | 1.0 |

Compare el **surprisal** de cada candidato con el [Entropía de la distribución](#additional-samplers). Una diferencia absoluta más pequeña pone el token más temprano en la lista. El muestreador acumula masa de probabilidad en ese orden, usando `typical_p` como umbral. En el ejemplo con dos tokens igualmente probables, la supervivencia de cada token es igual a la entropía, por lo que ambos son igualmente típicos en esta medida. [Implementation in llama.cpp](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/src/llama-sampler.cpp#L1917-L1965)

!!! analogy "Analogía cotidiana"
    En 10 días, el trayecto al trabajo duró 20 minutos en 5 ocasiones, 30 en 3 y 55 en 2. La duración más frecuente fue de 20 minutos y la media de todos los trayectos fue de 30. El muestreo típico da prioridad a los tokens cuya sorpresa está más cerca de la media ponderada por las probabilidades.

| typical_p | Efecto |
| --- | --- |
| 1.0 | Desactivado |
| 0.9–0.99 | Filtro de luz de tokens atípicos |
| 0.5–0.8 | Restricciones notables |
| &lt;0.5 | Filtrado agresivo |

> Cuando una etiqueta específica importa, verifique si su primer token sobrevive al muestreo típico. Incluso el token más probable puede caer fuera del límite.

---

## 2.6 Muestreo sin cola (parámetro histórico) {#26-tail-free-sampling-tfs}

El muestreo sin cola estima dónde la secuencia de probabilidad descendente entra en su cola y la corta. Las configuraciones anteriores pueden especificar `tfs_z`. Este muestreador está ausente del llama.cpp CLI común en la revisión examinada. Al portar un ajuste preestablecido antiguo, compruebe las etapas compatibles en la salida `--help` de su compilación.

---

## 2.7 XTC (Exclude Top Choices) {#27-xtc-exclude-top-choices}

| Parámetro | Tipo | Valor predeterminado |
| --- | --- | --- |
| `xtc_threshold` | float | 0.10 |
| `xtc_probability` | float | 0.0 (apagado) |

Cuando XTC activa y varios candidatos despejan el umbral, elimina los candidatos más probables en ese grupo mientras mantiene al menos un miembro. Si solo un token borra el umbral, no hay nada que excluir bajo esta regla.

**XTC es experimental.** Pruébelo por sus propias peticiones. Los ajustes inadecuados pueden reducir drásticamente la calidad.

---
