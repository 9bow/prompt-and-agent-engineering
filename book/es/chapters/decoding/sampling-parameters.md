# 2. Parámetros básicos de muestreo {#2-sampling}

## 2.1 Temperatura {#21-temperature}

| Parámetro | Tipo | Rango | Efecto |
| --- | --- | --- | --- |
| `temperature` | float | 0.0–2.0+ | Escala [logits](#logits){.term-link} antes de la selección del token |

### Fórmula {#_2}

```
logits[i] = logits[i] / temperature
```

La fórmula se aplica a T > 0. A medida que disminuye T, la masa de probabilidad sobre un conjunto fijo de candidatos se concentra cerca del máximo. En T = 0, llama.cpp utiliza la selección voraz. En T > 1, la distribución es más plana que en T = 1.

### Comportamiento {#_3}

| Temperatura | Efecto con logits fijo y un conjunto de candidatos fijo |
| --- | --- |
| 0 en el llama.cpp decodificación ordinario | Seleccione un máximo |
| Entre 0 y 1, exclusivo | Aumentar la ventaja de los líderes |
| 1 | Conservar las proporciones de probabilidad originales |
| Por encima de 1 | Reducir las diferencias |

Elija la configuración para la clasificación, traducción o conversación abierta utilizando ejemplos de esa tarea. Si solo se permite un token, ajustar la temperatura no puede cambiar la elección.

## 2.2 Top-K {#22-top-k}

| Parámetro | Tipo | Valor predeterminado | Desactivar con |
| --- | --- | --- | --- |
| `top_k` | int | 40 | 0 o -1 |

Con k positivo, el filtro retiene a lo sumo k candidatos disponibles. No puede restaurar tokens ya excluidos.

| top_k | Comportamiento |
| --- | --- |
| 1 | Estricta [elección voraz](#greedy-sampling){.term-link} (argmax) |
| 10–40 | [Muestra](#sampling){.term-link} de una preselección de tamaño moderado |
| 100+ | Permitir hasta k candidatos. El grado de restricción depende de la distribución y el vocabulario. |
| 0 | Desactivado |

> **En la práctica.** Top-K ignora la forma de la distribución. La misma k puede retener casi toda la masa de probabilidad de una distribución agudamente pico o sólo una pequeña fracción de una plana. Comparación de [Min-P](#24-min-p){.term-link} y [Top-P](#23-top-p-nucleus-sampling){.term-link}.

---

## 2.3 Top-P (muestreo por núcleo) {#23-top-p-nucleus-sampling}

| Parámetro | Tipo | Valor predeterminado | Desactivar con |
| --- | --- | --- | --- |
| `top_p` | flotar (0-1) | 0.95 | 1.0 |

Ordena los tokens por probabilidad descendente y conserva la **el conjunto principal más pequeño** cuya probabilidad acumulativa alcanza o excede a `p`. Enmascara el resto.

| top_p | Efecto |
| --- | --- |
| 1.0 | Deja el conjunto actual intacto |
| 0.9–0.95 | Cubrir al menos 90-95% de la masa de probabilidad actual |
| 0.5–0.8 | Restringir las continuaciones disponibles |
| &lt;0.5 | Filtrar agresivamente |

### Comparación de Top-P y Top-K {#top-p-vs-top-k}

En top_p = 0.9, un líder con probabilidad 0.95 despeja el umbral por sí mismo. Una distribución plana puede requerir muchas tokens. Esto supone un tamaño de conjunto mínimo de uno. Por el contrario, top-K positivo establece un límite superior en el recuento de candidatos.

!!! analogy "Analogía cotidiana"
    Para preseleccionar las solicitudes por votos, puede reservar cinco lugares o tomar tantos líderes como sea necesario para cubrir al menos 90% de los votos. Solo la primera regla te indica el número máximo de plazas con antelación.

---

## 2.4 Min-P {#24-min-p}

| Parámetro | Tipo | Valor predeterminado | Desactivar con |
| --- | --- | --- | --- |
| `min_p` | flotar (0-1) | 0.05 | 0.0 |

Min-P considera los candidatos dejados por filtros anteriores. Mantiene tokens cuya probabilidad es al menos `min_p` veces la probabilidad más alta en ese conjunto.

### Fórmula {#_4}

```
threshold = min_p * max(P(t) for t in candidates)
candidates = [t for t in candidates if P(t) >= threshold]
```

!!! analogy "Analogía cotidiana"
    Un concurso admite entradas que obtuvieron al menos la mitad de los puntos del ganador. Si el ganador anotó 80, el límite es 40. Si el ganador obtuvo 60, 30 es suficiente. Min-P también mueve su umbral con el líder.

### Comportamiento {#_5}

| min_p | Efecto |
| --- | --- |
| 0.0 | Desactivado |
| 0.01–0.05 | Filtrado de luz de candidatos de baja probabilidad |
| 0.05–0.1 | El punto de corte es 5-10% de la probabilidad del líder. |
| 0.1–0.3 | Filtrado más agresivo |
| &gt;0.5 | En `min_p = 0.7`, los tokens necesitan al menos 70% de la probabilidad del líder. Muchos pueden calificar cuando los puntajes están cerca. |

> **Ejemplo.** En `min_p = 0.1`, una probabilidad líder de 0.6 da un corte de 0.06. Con la misma configuración y un líder en 0.2, el punto de corte es 0.02.

---

Para otros métodos de selección, véase [referencia de muestreadores adicionales](#additional-samplers).
