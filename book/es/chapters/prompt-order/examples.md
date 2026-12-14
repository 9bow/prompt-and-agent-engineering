# Ejemplos de clasificación {#9_1}

## Ejemplo 1. Sentimiento de la reseña y política de publicación {#1_1}

“Damn delicious! I’ll be back tomorrow.” («¡Está buenísimo, carajo! Mañana vuelvo»). El dueño del café quiere saber si al cliente le gustó la comida. El moderador debe decidir si la reseña puede publicarse de inmediato. En este ejemplo, el editor ha incluido la palabra inglesa “damn” en la lista de términos que requieren revisión.

!!! analogy "Analogía cotidiana"
    Un periódico tiene su propia norma. Si una carta contiene un teléfono personal, se aplaza la publicación hasta que se retire el número. Un lector agradece a la redacción su trabajo y deja su teléfono. Al quitar el número, la carta ya se puede publicar y el tono sigue siendo positivo.

```text
## RULES
Label author_sentiment as POSITIVE, NEGATIVE or NEUTRAL.
Set contains_flagged_word to true if the review contains “damn” (case-insensitive).
Set publication to REVIEW when contains_flagged_word is true,
otherwise set it to PUBLISH.
Return only a JSON object with the three fields named above. Use a Boolean for contains_flagged_word.

## INPUT
Review: Damn delicious! I’ll be back tomorrow.
```

Esta es la respuesta esperada para la reseña original en inglés.

```json
{"author_sentiment": "POSITIVE", "contains_flagged_word": true, "publication": "REVIEW"}
```

Sustituye “Damn delicious!” por “Very tasty!” («¡Muy rico!») y repite la solicitud. Este es el resultado esperado.

```json
{"author_sentiment": "POSITIVE", "contains_flagged_word": false, "publication": "PUBLISH"}
```

El cliente está satisfecho en ambos casos. Para comprobar el efecto del orden, intercambia los bloques RULES e INPUT sin modificar su contenido y compara los tres campos por separado.

---

## Ejemplo 2. Filtrado de productos {#2_1}

**Tarea.** Decidir si mostrar un producto en un sitio web. Un producto sin certificación debe estar oculto incluso cuando todo lo demás parece favorable.

**Versión con descripción del producto**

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

La decisión esperada es ocultar el producto. Una calificación alta no anula el certificado que falta.

**Versión con una lista de reglas explícita**

La aplicación ya ha comprobado que `Certification` y `In stock` contienen valores válidos. Envía registros con campos requeridos faltantes o desconocidos para su revisión manual antes de llamar al modelo. Sin esa verificación, la rama `Otherwise` podría permitir la visualización incorrectamente.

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

El segundo prompt añade una condición de existencias y elimina la descripción. Esto ilustra un cambio en los requisitos. Para probar el orden, mantenga ambas reglas y todos los campos en ambas variantes.

---

## Ejemplo 3. Recepción de un paquete en un punto de recogida {#3}

Un mostrador de recogida acepta cajas solo con un sello intacto. La aplicación recibe el resultado de la inspección como un campo separado. Una calificación de vendedor alta no puede sustituir a una inspección.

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

Esperar `INSPECT`. Para la segunda versión, mueva Entrada por delante de RULES, manteniendo todos los campos y palabras. Ejecute ambas versiones con `BROKEN` y `INTACT` también. Las etiquetas esperadas son `HOLD` y `ACCEPT`. Si el campo ya está estructurado, el código ordinario es una forma más simple y barata de verificar estas tres ramas. Un modelo puede ayudar antes, extrayendo la función de un informe de inspección de texto libre.

---
