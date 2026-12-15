# Ejemplos de clasificación para consulta {#9_1}

## Ejemplo 1. Sentimiento de una reseña y regla de publicación {#1_1}

Considera dos tareas a partir de la reseña «Damn good! I’ll be back tomorrow!» («¡Está buenísimo! ¡Mañana vuelvo!»). El dueño de la cafetería quiere saber si al cliente le gustó la comida. El moderador debe decidir si la reseña se puede publicar de inmediato. En este ejemplo, el editor ha incluido «damn» en la lista de palabras que requieren revisión.

!!! analogy "Analogía cotidiana"
    En los periódicos, existe una regla: las cartas que contienen números de teléfono personales se conservan hasta que ese número sea eliminado. El lector expresa su gratitud al equipo editorial y deja su número de teléfono. Cuando el número es eliminado, la carta puede ser publicada. El tono positivo de la carta se mantiene sin cambios en este caso.

```text
## RULES
Label author_sentiment as POSITIVE, NEGATIVE or NEUTRAL.
Set contains_flagged_word to true if the review contains “damn” (case-insensitive).
Set publication to REVIEW when contains_flagged_word is true,
otherwise set it to PUBLISH.
Return only a JSON object with the three fields named above. Use a Boolean for contains_flagged_word.

## INPUT
Review: Damn good! I’ll be back tomorrow!
```

Para la reseña inicial, esperamos esta respuesta:

```json
{"author_sentiment": "POSITIVE", "contains_flagged_word": true, "publication": "REVIEW"}
```

Sustituye «Damn good» por «Very good» y repite la solicitud. Esta es la respuesta esperada.

```json
{"author_sentiment": "POSITIVE", "contains_flagged_word": false, "publication": "PUBLISH"}
```

En las dos reseñas, la comida le gustó al cliente. Solo cambian la presencia de «damn» y la decisión de publicación. Para comprobar si influye el orden de los bloques del prompt, intercambia RULES e INPUT en cada reseña sin modificar el texto. Compara por separado el sentimiento, la detección de la palabra marcada y la decisión de publicación.

---

## Ejemplo 2. Filtrado de productos {#2_1}

**Tarea:** Supongamos que el modelo decide si mostrar o no el producto en el sitio web. Según las reglas del sitio web, los productos que no cuenten con un certificado deben ser ocultos, incluso si se cumplen todas las demás condiciones.

**Descripción del producto**

```
Product: Organic Green Tea
Price: $12.99
Rating: 4.8/5
In stock: YES
Reviews: 2,847
Certification: NONE
Description: Premium quality, hand-picked...

Task: Decide if this product should be displayed.
Rule: Products without certification must NOT be displayed.
```

La regla dice que se debe ocultar el producto. Una alta calificación no puede compensar la falta de un certificado.

**Lista de reglas**

Aquí, la aplicación ya ha verificado que los campos `Certification` y `In stock` contienen valores válidos. Las tarjetas que carecen de algún campo requerido o que tienen campos desconocidos son enviadas para verificación manual antes de que se llame al modelo. De lo contrario, la rama `Otherwise` podría permitir incorrectamente la visualización de dichas tarjetas.

```
## DISPLAY RULES (apply strictly)
1. Certification = NONE → display = FALSE (absolute, no exceptions)
2. In stock = NO → display = FALSE
3. Otherwise → display = TRUE

## PRODUCT DATA
Product: Organic Green Tea
Price: $12.99
Rating: 4.8/5
In stock: YES
Reviews: 2,847
Certification: NONE
```

En el segundo prompt, se agregó una condición relacionada con la disponibilidad del producto en stock. Además, se eliminó la descripción del producto. Este es un ejemplo de cómo se pueden editar los requisitos. Para experimentar con el orden de los elementos en ambos prompts, mantén las condiciones relacionadas con la certificación y la disponibilidad del producto en stock, así como todos los campos de la tarjeta del producto.

---

## Ejemplo 3. Recepción de un paquete en un punto de recogida {#3}

Supongamos que el punto de entrega solo acepta cajas que tengan un sello sólido. La aplicación recibe los resultados de la inspección para cada campo. Una puntuación alta del vendedor no sustituye el proceso de inspección.

```text
## RULES
Seal = BROKEN → HOLD
Seal = INTACT → ACCEPT
Seal missing or UNKNOWN → INSPECT

## INPUT
Product: Electric kettle
Seller rating: 4.9
Seal: UNKNOWN
```

El resultado esperado es `INSPECT`. En la segunda versión, coloca INPUT antes de RULES sin cambiar los campos ni el texto. Prueba también las dos versiones con `BROKEN` e `INTACT`. Las respuestas de referencia son `HOLD` y `ACCEPT`, respectivamente. Una vez que el estado del precinto está en un campo estructurado, resolver los tres casos con código cuesta menos y resulta más fácil de probar. El modelo puede ser útil en el paso anterior, al extraer el estado del precinto de un informe redactado en lenguaje natural.

---
