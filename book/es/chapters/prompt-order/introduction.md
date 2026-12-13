# Parte 3. Cómo influye el orden del prompt en la respuesta {#llm}

## ¿Qué estamos comparando? {#_11}

Un clasificador a veces permite publicar una foto de una persona famosa aunque la regla lo prohíba. ¿Cambia el resultado si ponemos la regla antes de los datos? En una primera lectura, sigue la [comparación de las cuatro variantes](#2), la [plantilla de trabajo](#11_1) y la [lista de verificación](#14-).

Para medir el efecto del orden, usa las mismas descripciones de fotos en las dos versiones. Mantén fijos el modelo, los roles de los mensajes, los separadores y el texto de la regla. Intercambia solo los bloques de la regla y la descripción. Después, compara las dos decisiones para cada foto.

## Cuándo implementar la condición en el código {#1-llm}

Si `famous_person` se conoce de manera confiable y es la única razón para bloquear la publicación, la aplicación puede calcular `can_be_used = not famous_person`. La misma entrada siempre dará la misma respuesta. Si la función todavía tiene que ser extraída de una descripción, el modelo puede ayudar allí. Compruebe por separado qué hecho extrajo y qué etiqueta de la aplicación asignada a partir de ese hecho.

En la [siguiente ejemplo](#2), le pedimos deliberadamente al modelo que aplique la regla también, para que podamos medir cuán sensible es su respuesta al orden de las palabras.
