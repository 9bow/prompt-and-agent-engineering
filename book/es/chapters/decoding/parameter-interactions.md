# 9. Interacciones entre parámetros {#9}

## 9.1 Cómo combinar parámetros {#91}

**Antes de empezar.** Revisión [top-P](#23-top-p-nucleus-sampling) y [min-P](#24-min-p). Una calculadora es suficiente para ‘9.1’. Después de cada corte, divida cada probabilidad de supervivencia por la suma de los sobrevivientes.

| Combinación | Efecto en la cadena normal de llama.cpp |
| --- | --- |
| `temperature=0` y `top_k=1` | Con el orden estándar, basta cualquiera de los dos ajustes para elegir el primer candidato. |
| Selección voraz y [GBNF](#4-grammar-gbnf) | Elige la continuación válida con mayor puntuación. |
| `top_k` y `top_p` | El primero limita el número de candidatos. El segundo conserva el prefijo más corto que alcanza la probabilidad acumulada requerida. |
| `top_k=1` y `repeat_penalty` | Si la penalización se aplica antes de top-K, puede cambiar el primer puesto. |
| [Mirostat](#72-mirostat) y top-K/top-P | La rama Mirostat omite la cadena normal. |
| Mirostat y una gramática | La gramática sigue determinando qué es válido. |
| `top_p` y `min_p` | El orden estándar, top-P → min-P, conserva los candidatos que superarían ambos filtros por separado. |
| Penalizaciones y JSON | La penalización puede alterar la preferencia entre continuaciones válidas, incluidos los tokens estructurales. |

**Cuatro tokens y dos órdenes de filtrado.** Supón que A, B, C y D tienen probabilidades de 0.50, 0.30, 0.15 y 0.05. Fija [top-P](#23-top-p-nucleus-sampling) en 0.60 y [min-P](#24-min-p) en 0.40. Desactiva las demás transformaciones y permite que quede un único token.

| Filtro por separado | Cómo se aplica el umbral | Tokens restantes |
| --- | --- | --- |
| Solo top-P | A solo aporta 0.50. A y B suman 0.80 y superan 0.60 | A, B |
| Solo min-P | El umbral es 0.40 × 0.50 = 0.20. C y D quedan por debajo | A, B |

Con cualquiera de los dos filtros, A y B conservan entre los dos 0.80 de la masa original tras la primera etapa. Divide las dos probabilidades por 0.80 para que vuelvan a sumar 1. Se obtiene `P(A) = 0.625` y `P(B) = 0.375`. ¿Qué filtro viene ahora?

!!! analogy "Analogía cotidiana"
    Cuatro platos reciben 50, 30, 15 y 5 votos. Retira los dos últimos platos y sus votos. El primero reúne ahora 50 de los 80 votos restantes y supera por sí solo el 60%. El segundo sigue teniendo 30 votos frente a los 50 del primero. Cambia la proporción del total que usa top-P y se mantiene la proporción respecto al líder que usa min-P.

En el [orden estándar](#12-sampler-chain), min-P va en segundo lugar y su umbral es `0.40 × 0.625 = 0.25`. En el orden inverso, top-P va en segundo lugar con un umbral de 0.60.

```{.text .ascii-diagram role="img" aria-label="Ambos filtros conservan A y B al aplicarse primero. Tras top-P, B pasa min-P porque 0.375 supera 0.25. Tras min-P, A alcanza por sí solo el umbral de top-P con 0.625."}
                  A, B, C, D
                 /          \
          top-P = 0.60      min-P = 0.40
               |                  |
              A, B               A, B
               |                  |
          min-P = 0.40      top-P = 0.60
          B supera el corte Basta con A
          0.375 >= 0.25     0.625 >= 0.60
               |                  |
               v                  v
              A, B                A
```

Fíjate en B. La relación entre su probabilidad y la del primer token se mantiene en `0.30 / 0.50 = 0.375 / 0.625 = 0.60`. Por tanto, normalizar de nuevo no cambia la decisión de min-P sobre B. Top-P usa la masa acumulada. Sin C y D, basta con A.

## 9.2 Cómo medir el efecto en las respuestas {#92}

| Cambio | Efecto inmediato | Qué medir en la tarea |
| --- | --- | --- |
| Bajar una temperatura positiva | Con candidatos fijos, más masa va al líder | Fracción de etiquetas correctas y diversidad de respuestas |
| top-K o top-P inferiores | El conjunto disponible se encoge cuando el corte tiene efecto | Si las alternativas necesarias desaparecen |
| Subir min-P | Elevar el límite en relación con la probabilidad del líder | Fracción de pasos con un solo candidato |
| Añadir una penalización por repetición | Cambiar las puntuaciones de tokens vistos anteriormente | Repeticiones no deseadas y preservación de los campos requeridos |

Medir la coherencia, la exactitud de los hechos y la precisión de la clasificación en las respuestas completas. Ningún valor de parámetro único determina esas propiedades.

---
