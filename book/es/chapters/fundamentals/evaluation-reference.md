# Evaluación de respuestas en detalle {#eval-statistics}

Utilice esta referencia para cuantificar la incertidumbre en una comparación, seleccionar una métrica de generación de código o decidir qué respuestas necesitan revisión humana. En el [ejemplo trabajado](#eval-paired-holdout), la nueva versión fijó 15 respuestas y rompió cinco en los mismos 100 registros. La ganancia promedio fue de diez puntos porcentuales.

**¿Qué tan estable es esa estimación?** En un bootstrap pareado, dibuje una muestra del mismo tamaño que el conjunto de prueba, con reemplazo. Mantenga los resultados de ambas versiones juntos para cada registro seleccionado. Esto preserva qué errores específicos corrigió la nueva versión. El siguiente código reproduce un intervalo de percentil 95% aproximado para la tabla de ejemplo.

!!! analogy "Analogía cotidiana"
    Cada una de 100 fichas contiene dos notas del mismo trabajo, una por cada sistema de evaluación. Saca una ficha, copia las dos notas y devuélvela a la caja. Haz 100 extracciones en total. Algunos trabajos pueden aparecer varias veces y otros ninguna, pero cada par sigue correspondiendo al mismo trabajo.

**Antes de empezar.** Mira el [100 casos emparejados](#eval-paired-holdout). Las dos versiones acordaron la corrección en 80 casos, por lo que esos pares contribuyen con cero a la diferencia. Guarde el código como `bootstrap.py` y ejecute `python3 bootstrap.py`. Los datos están incluidos. La biblioteca estándar Python 3.12 es suficiente.

```python
from random import Random

# Aporte de cada caso al cambio de exactitud. Corregir un error suma 1 e introducirlo resta 1.
changes = [0] * 80 + [1] * 15 + [-1] * 5
rng = Random(42)
gains_pp = []
for _ in range(10_000):
    sample = rng.choices(changes, k=len(changes))
    gains_pp.append(100 * sum(sample) / len(sample))
gains_pp.sort()
print(gains_pp[249], gains_pp[9749])  # De 2.0 a 19.0 puntos porcentuales
```

El intervalo de +2 a +19 puntos porcentuales describe la incertidumbre para muestras similares, suponiendo que los registros son independientes. Si una incidencia produce varias observaciones, vuelve a muestrear incidencias enteras. Para otro público hay que repetir la comprobación. Las ocho generaciones del [experimento sobre el orden de los bloques](#2) proceden de un único par de registros de control. Variar la semilla mide la variabilidad con la misma entrada sin aumentar el número de entradas independientes. [Comparación estadística en PLN](https://aclanthology.org/P18-1128/)

## Rúbricas para un modelo que actúa como juez {#53-eval-rubrics}

Un operador pregunta por el estado de A-17 en Passage. Dele al juez la pregunta, la respuesta y el registro de esa tienda y número de pedido en el momento de la solicitud. Marcar un registro que falta explícitamente. En este ejemplo, una respuesta debe dar un estado. Puede omitir el número y almacenar, pero cualquier identificador que proporcione debe coincidir con la solicitud.

```
Comprueba las condiciones en orden y aplica la primera que se cumpla.
1. reject si falta el estado o si se menciona explícitamente otro pedido u otra tienda.
2. human_review si las pruebas del pedido y de la tienda indicados no bastan
   para verificar el estado en el momento de la solicitud.
3. reject si el estado contradice el estado confirmado del pedido.
4. accept si el estado coincide con el estado confirmado del pedido.

Justifica la decisión. Puntúa de 1 a 5 los aspectos que puedas verificar.
Si no se puede comprobar la exactitud, usa null para accuracy.

1. EXACTITUD. ¿Son correctas todas las afirmaciones?
   5 = todos los datos son correctos
   3 = imprecisiones menores
   1 = errores de hecho graves

2. EXHAUSTIVIDAD. ¿La respuesta cubre todos los aspectos de la pregunta?
   5 = respuesta completa
   3 = incluye lo esencial, pero omite detalles
   1 = incompleta o fuera de tema

3. FORMATO. ¿La respuesta respeta el formato solicitado?
   5 = coincidencia exacta
   3 = pequeñas desviaciones
   1 = incumple los requisitos de formato

Devuelve un objeto JSON con decision, reason, accuracy, completeness y format.
```

El registro del pedido A-17 en la tienda Passage indica “Enviado”, pero la respuesta dice “Listo para recoger”. Aunque las puntuaciones de 1, 5 y 5 den una media de 3,67, la decisión es `reject`. Las puntuaciones de exhaustividad y formato sirven para elegir entre las respuestas aceptables.

```{.text .ascii-diagram role="img" aria-label="Rechaza la respuesta si falta el estado o si el pedido o la tienda no coinciden. Si faltan pruebas, pide una revisión humana. Con pruebas suficientes, acepta solo un estado coincidente."}
¿La respuesta indica un estado?
  +-- no ----------------------------------> reject
  v sí
¿Menciona otro pedido u otra tienda?
  +-- sí  ---------------------------------> reject
  v no
¿Se puede verificar el estado en el momento de la consulta?
  +-- no ----------------------------------> human_review
  v sí
¿Coincide el estado con el registro?
  +-- no ----------------------------------> reject
  v sí
accept
```

**Si falta el registro**, compare tres respuestas a la misma pregunta. “I’ll check later” obtiene `reject` por omitir el estado. “A-71 Enviado” obtiene `reject` por nombrar otro orden. “A-17 Enviado” obtiene `human_review` y `accuracy: null` porque el estado aún no se puede verificar.

!!! analogy "Analogía cotidiana"
    El paquete indica el número 8 y el albarán el 6. Por impecable que sea el embalaje, las direcciones no coinciden. Si la lluvia ha borrado el número del albarán, el repartidor tendrá que verificarlo. En el primer caso se conoce la discrepancia. En el segundo faltan datos.

Verifique el acuerdo sobre los ejemplos anotados de forma independiente por dos personas, especialmente cerca del umbral de decisión.

## Cómo elegir una métrica de evaluación {#53-eval-metrics}

| Tarea | Métrica | Qué mide |
| --- | --- | --- |
| Clasificación | Exactitud, precisión, exhaustividad y F1 | Proporción de etiquetas correctas, proporción de predicciones positivas acertadas, proporción de positivos reales detectados y media armónica de precisión y exhaustividad. [Ejemplo con 100 reseñas](#48-safety-filter-content-moderation) |
| Extracción | Coincidencia exacta, token F1 | Acuerdo exacto o solapamiento de token con una referencia |
| Resumen | ROUGE-L, BERTScore | ROUGE-L utiliza la subsecuencia común más larga. BERTScore compara las representaciones de token contextuales. |
| Generación de código | pase .k | Probabilidad estimada de que al menos una de las k soluciones pase todas sus pruebas |
| Preguntas abiertas | LLM-as-a-juez con una rúbrica | Evaluación de un modelo contra los criterios establecidos |
| Evaluación de expertos | Evaluación humana | Calificaciones de la gente usando instrucciones acordadas |

Supongamos que se generaran cinco soluciones para una tarea. Dos pasaron todas las pruebas y tres fallaron. Hay diez posibles pares de soluciones distintas, y solo tres contienen dos fallas. La estimación de paso +2 es `1 − 3/10 = 0.7`. En general, con n intentos, c éxitos, y n ≥ k, usar `1 − C(n−c, k)/C(n, k)`, tratar el numerador como cero cuando n−c < k. Promedio de las estimaciones a través de las tareas. [Métrica HumanEval](https://arxiv.org/abs/2107.03374)

Utilice la revisión humana donde un error es costoso, la respuesta de referencia se disputa o un control automatizado cubre solo una parte de la tarea. Un validador a menudo es suficiente para el formato. Para el tono o fundamentación en fuentes en una fuente, decida de antemano qué casos revisará la gente y qué rúbrica utilizará.

Mantenga el [prompt revisión](#58-prompt-versioning){.term-link} con los resultados de la evaluación para que pueda volver a la redacción exacta que probó.

---

## Calibración de la confianza y derivación a una persona {#calibration-abstention}

Un clasificador devuelve `{"label":"allow","confidence":0.95}` y el esquema lo acepta. ¿Qué significa 0.95? Antes de interpretar la puntuación como la probabilidad de una decisión correcta, compare puntuaciones similares con precisión observada en datos etiquetados separados. Esto prueba **calibración**. Una puntuación también se puede derivar de la etiqueta logprobs. [Probabilidad del siguiente token](#20-token-probability-log-probability) describe la continuación del texto. Su relación con la corrección de la decisión debe medirse empíricamente.

Aquí hay un conjunto de sintonización ilustrativo de 100 incidencias. Cada fila agrupa los casos para los que el modelo dio la puntuación indicada.

| Puntuación | Incidencias | Etiquetas correctas | La fracción observada es correcta |
| ---: | ---: | ---: | ---: |
| 0.60 | 30 | 18 | 60% |
| 0.85 | 40 | 32 | 80% |
| 0.95 | 30 | 28 | 93.3% |

Una política simple acepta una etiqueta automáticamente en o por encima de un umbral y envía el resto para revisión humana (*abstención*). **Cobertura** es la fracción de todos los casos decididos automáticamente. **Riesgo entre los casos aceptados** es la tasa de error dentro de esas decisiones automáticas.

| Umbral | Cobertura | Errores entre los casos aceptados | Enviado para revisión |
| ---: | ---: | ---: | ---: |
| 0.85 | 70/100 = 70% | 10/70 ≈ 14.3% | 30 |
| 0.95 | 30/100 = 30% | 2/30 ≈ 6.7% | 70 |

Si una aprobación false es especialmente costosa, cuéntela por separado entre las aprobaciones automáticas. Elija el umbral basado en el riesgo aceptable y la capacidad de revisión humana. Arréglalo y confirma el resultado en una prueba de retención. Las tarifas en grupos pequeños son ruidosas. Vuelva a verificar la calibración cuando cambie el modelo o la audiencia. [Calibración de probabilidad](https://proceedings.mlr.press/v70/guo17a.html), [Predicción selectiva bajo cambio de dominio](https://aclanthology.org/2020.acl-main.503/)

!!! analogy "Analogía cotidiana"
    **Decidir cuándo pintar una valla.** Un pronóstico da una probabilidad 90% de tiempo seco. Para juzgar ese número, pregunte cuántos de cada cien días comparables realmente se quedaron secos. Pintar solo en los días con las previsiones más seguras pospone más trabajo. La fracción de días que tomas un pincel se parece a la cobertura. La fracción de esos trabajos de pintura arruinados por la lluvia se asemeja al riesgo.

---
