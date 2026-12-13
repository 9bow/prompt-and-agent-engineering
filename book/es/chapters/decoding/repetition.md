# 5. Control de las repeticiones {#5}

Tres penalizaciones usan el historial de tokens dentro de una ventana especificada. Pueden afectar incluso a decodificación voraz si cambian la clasificación antes de que se seleccione el máximo.

## 5.1 Penalización por repetición {#51-repeat-penalty}

**Antes de empezar.** El fragmento de abajo muestra parte de un cálculo. Para ejecutarlo en Python 3, ponga `token, recent_tokens, logit, penalty = 7, [7, 9], -3, 1.2` antes y `print(logit)` después. Luego reemplace 7 en la lista con 8 y vea si la penalización aún se aplica.

| Parámetro | Tipo | Valor neutro predeterminado |
| --- | --- | --- |
| `repeat_penalty` | float | 1.0 |

Para un token en la ventana del historial, divida un logit positiva por la penalización y multiplique un logit negativa por ella. Un factor mayor que uno disminuye la puntuación en ambos casos.

```python
if token in recent_tokens:
    logit = logit / penalty if logit > 0 else logit * penalty
```

Por ejemplo, con un factor de 1.2, un logit de 3 se convierte en 2.5 and −3 becomes −3.6. Si otro candidato tiene un logit de 2.8, el penalti puede cambiar al ganador incluso en top_k = 1. [Aplicación de penalizaciones](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/src/llama-sampler.cpp)

| repeat_penalty (p) | Efecto |
| --- | --- |
| 1.0 | Desactivado |
| 1.0 &lt; p ≤ 1.1 | Reducción leve de las repeticiones |
| 1.1 &lt; p ≤ 1.3 | Intervalo de ajuste habitual |
| p &gt; 1.3 | Penalización fuerte que puede perjudicar la salida |

> Para salida estructurada, comience con `repeat_penalty = 1.0`. La penalización se aplica al token IDs. Un colon por sí solo y un colon unido a una comillas en JSON pueden tener diferentes IDs. Una penalización grande puede desalentar una llave requerida de aparecer otra vez.

---

## 5.2 Ventana de repetición (Repeat Last N) {#52-repeat-last-n}

| Parámetro | Tipo | Valor predeterminado |
| --- | --- | --- |
| `repeat_last_n` | int | 64 |

Establece la ventana de historial, medida en tokens, a la que se aplica la penalización por repetición.

Con `repeat_last_n = 64`, el historial contiene hasta 64 tokens recientes. Una palabra puede ocupar varias posiciones en esa ventana.

| repeat_last_n | Efecto |
| --- | --- |
| 0 | Desactivado |
| 64 | Ventana estándar |
| 256+ | Una ventana ancha, atrapando repeticiones más alejadas |
| −1 | Utilice el tamaño del contexto de trabajo |

---

## 5.3 Penalización por presencia {#53-presence-penalty}

| Parámetro | Tipo | Valores de ejemplo |
| --- | --- | --- |
| `presence_penalty` | float | −0.5, 0, 0.5 |

El coeficiente se resta del logit **una vez** si el token ha aparecido en la ventana. Los valores positivos bajan la puntuación, los valores negativos la elevan y cero desactiva el efecto. El [llama.cpp CLI at revision `7de1119`](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/arg.cpp#L2096-L2115) comprueba que ambos coeficientes son finitos. El individuo APIs puede imponer sus propios límites.

```
logit[token] -= presence_penalty   (if the token appeared at least once)
```

---

## 5.4 Penalización por frecuencia {#54-frequency-penalty}

| Parámetro | Tipo | Valores de ejemplo |
| --- | --- | --- |
| `frequency_penalty` | float | −0.5, 0, 0.5 |

La deducción es **proporcional al recuento de ocurrencias** en la ventana. Supongamos que un token ha aparecido tres veces y su logit es 4. Un coeficiente de 0.5 da `4 − 3 × 0.5 = 2.5`. Un coeficiente of −0.5 da `4 − 3 × (−0.5) = 5.5`, fomentando la repetición.

```
logit[token] -= frequency_penalty * count(token)
```

!!! analogy "Analogía cotidiana"
    En una tienda de copias, cada copia de una página cuesta dos centavos. Una copia agrega dos centavos al proyecto de ley y tres agregan seis. Con una penalización de frecuencia positiva, cada aparición de un token añade igualmente la misma cantidad a la deducción. Una penalización por presencia es como una tarifa única para la primera copia de cada página distinta.

### Comparación de las penalizaciones por repetición, presencia y frecuencia {#repeat-presence-frequency-penalty}

| Propiedad | [repeat_penalty](#51-repeat-penalty){.term-link} | [presence_penalty](#53-presence-penalty){.term-link} | frequency_penalty |
| --- | --- | --- | --- |
| Método | Ajustar según el signo del logit | Restar del logit | Restar penalización × número de apariciones |
| Depende de la cuenta una vez que el token ha aparecido? | No | No | Sí |
| Cuando se repite el desaliento | Reducir el atractivo de un plato ordenado antes | Marcar "ordenado antes" | Añadir un cargo por cada orden anterior del plato |

Comience desde configuraciones neutrales y varíe un coeficiente a la vez. Si se habilitan varias penalizaciones, sus efectos se combinan según el orden de las operaciones.

---
