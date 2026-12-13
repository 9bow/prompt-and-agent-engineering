# 7. Parámetros especializados {#7}

## 7.1 Sesgo de logits {#71-logit-bias}

| Parámetro | Tipo | Finalidad |
| --- | --- | --- |
| `logit_bias` | Array de pares | En `/completion`, `[token_id, bias]` ajusta la puntuación de un token y `[token_id, false]` lo prohíbe. |

Aplicado **Antes de [muestreo](#sampling){.term-link}**, cuando se modifican logits.

```
logit[token_id] += bias_value
```

| Sesgo | Efecto | Ejemplo cotidiano |
| --- | --- | --- |
| Valor positivo grande | Aumentar la puntuación de un token permitido | Poner un producto en una pantalla prominente |
| De +5 a +10 | Preferencia fuerte | Promocionar la leche y descontarla |
| De +1 a +3 | Preferencia leve | Mueva la leche más cerca de la copia del repositorio |
| 0 | Sin cambios | Deja el estante como está |
| De −1 a −3 | Penalización leve | Coloca la leche en un estante alto |
| `false` en la API nativa | Excluir el token | Saque el artículo del estante |

IDs depende del tokenizador. Por ejemplo, `"logit_bias": [[123, -2.0]]` baja la puntuación del token 123. Una palabra puede abarcar varias tokens o tener una variante que incluye un espacio principal. [Formato de parámetro llama-server](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/tools/server/README.md)

---

## 7.2 Mirostat {#72-mirostat}

Mirostat utiliza la retroalimentación para adaptar el muestreo. Después de generar un token, compara la sorpresa `−log₂ p` de ese token con un `tau` promedio objetivo y actualiza su umbral. Una sorpresa promedio de cinco bits por token corresponde a perplejidad `2⁵ = 32`. Este es un objetivo de control. Una sola respuesta corta puede tener un promedio diferente. [Basu et al., Mirostat](https://arxiv.org/abs/2007.14966)

| Parámetro | Tipo | Finalidad |
| --- | --- | --- |
| `mirostat` | int | Modo 0 = desactivado, 1 = v1, 2 = v2 |
| `mirostat_tau` | float | Objetivo significa sorpresa, por defecto 5 bits por token |
| `mirostat_eta` | float | Tasa de adaptación (0.1) |

### Comparación de Mirostat v1 y v2 {#mirostat-v1-vs-v2}

- **v1** estima la forma de la distribución y selecciona un recuento de candidatos k.
- **v2** filtra los candidatos por el umbral de sorpresa actual y ajusta ese umbral después del sorteo.

### Compatibilidad {#_10}

Para `mirostat = 1` o `2`, el muestreador común construye una rama “temperature → Mirostat” separada. Las cadenas ordinarias top-K, top-P y min-P no se ejecutan en esa rama. Una gramática activa todavía comprueba la validez del token. Una restricción estricta puede dejar una sola opción. [Construcción de las dos ramas](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/sampling.cpp)

---

## 7.3 DRY (Don't Repeat Yourself) {#73-dry-dont-repeat-yourself}

| Parámetro | Tipo | Finalidad |
| --- | --- | --- |
| `dry_multiplier` | float | Multiplicador de penalidades (0 desactiva DRY) |
| `dry_base` | float | Base de la penalización exponencial (1.75) |
| `dry_allowed_length` | int | Repetir la longitud por debajo de la cual no se aplica ninguna penalización |
| `dry_penalty_last_n` | int | Ventana retrospectiva |
| `dry_sequence_breakers` | Conjunto de cuerdas | Un separador como una nueva línea termina una coincidencia. Un separador puede abarcar múltiples tokens. |

DRY detecta **secuencias repetidas** (n-gramos) y los penaliza exponencialmente. Mientras que [repeat_penalty](#51-repeat-penalty){.term-link} actúa sobre tokens individuales, DRY responde a **Patrones de repetición**.

!!! analogy "Analogía cotidiana"
    Un editor ve “por qué” varias veces en una página. Puede pertenecer a varias oraciones diferentes. Si el escritor comienza una vez más un largo discurso con “por qué en este día en particular”, la frase repetida ahora merece atención. Del mismo modo, DRY tiene en cuenta la longitud de la secuencia repetida.

Trate de textos representativos. ¿La configuración frena las repeticiones no deseadas mientras conserva las citas y expresiones fijas necesarias?

---

## 7.4 Penalizaciones y saltos de línea {#74-penalties-n-}

En la revisión examinada, el CLI común no tiene ninguna bandera `no_penalize_nl`. Si el formato requiere nuevas líneas, expréselas en la gramática. Para detener el seguimiento de repetición DRY en un límite de línea, use `dry_sequence_breakers`. Esta configuración se aplica específicamente a DRY.

---
