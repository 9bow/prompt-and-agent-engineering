# Parte 3. Cómo afecta el orden del prompt a la respuesta {#llm}

## ¿Qué prompts de moderación de fotos vamos a comparar? {#_11}

Supongamos que las reglas de moderación de tu aplicación prohíben publicar fotos de personas famosas, pero el clasificador a veces las permite. ¿Cambiaría su decisión si pusieras la regla antes de la descripción de la foto? Empieza por [comparar cuatro variantes del prompt](#2), prueba la [plantilla de clasificación](#11_1) y repasa la [lista de comprobación](#14-).

Para medir el efecto del orden, prepara dos solicitudes por foto. En la primera, coloca la regla que prohíbe publicar fotos de personas famosas antes de la descripción. En la segunda, coloca esa misma regla después de la descripción. Conserva el modelo, los roles de los mensajes, los separadores y el texto de cada bloque. Compara ambas respuestas con la decisión que tomó de antemano el equipo de moderación.

## Cuándo conviene aplicar en el código una regla de publicación de fotos {#1-llm}

Si ya conoces el valor booleano de `famous_person` y esa es la única condición que impide publicar la foto, la aplicación puede calcular `can_be_used = not famous_person`. Con la misma entrada se obtiene siempre la misma decisión. Si hace falta extraer ese dato de una descripción, puedes pedirle al modelo que lo haga. Evalúa por separado la extracción de los hechos y la decisión que toma la aplicación a partir de ellos.

En el [siguiente ejemplo](#2), dejamos que el modelo decida si se puede publicar una foto. Así podemos observar qué ocurre cuando intercambiamos la posición de la regla y la descripción.
