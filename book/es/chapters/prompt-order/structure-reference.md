# Cómo diagnosticar errores de clasificación {#appendix-a_1}

| Elemento | ¿Qué se debe especificar? | Cómo verificarlo |
| --- | --- | --- |
| Regla | Condiciones, prioridades y alternativas | Dos registros con etiquetas diferentes de lo esperado. |
| Datos de entrada | Un bloque separado, tipo y valores permitidos para los campos. | Valores conocidos, ausentes y contradictorios |
| Formato de respuesta | Esquema de objetos y tipos de campos | Valida la respuesta completa. |
| Ejemplos | Registros de ambas clases con las respuestas correspondientes. | Evaluar en diferentes registros. |
| Orden de los bloques | En qué orden aparecen dentro del mensaje | Compara los mismos textos en dos órdenes distintos. |

## Cómo precisar la regla de clasificación en el prompt {#appendix-b}

| Original | Posible revisión | Qué comprobar |
| --- | --- | --- |
| `This is a famous person` | `Famous person: YES` | ¿Confirma la fuente el valor del campo? |
| `set to false if possible` | `If famous_person = YES, return false` | Que la regla sea obligatoria o no |
| La regla y la entrada comparten un mismo párrafo. | Dos bloques claramente etiquetados. | ¿Cambia la proporción de etiquetas correctas cuando estos bloques se reordenan? |
| `It appears to be...` | `UNKNOWN` y la cita original | ¿Se conserva la incertidumbre de la fuente? |
| Una de las respuestas me pareció buena. | Tabla de errores para ambas clases | Número de ejemplos en cada clase |

## Errores frecuentes en los prompts de clasificación {#13_1}

### Cómo puede desaparecer una regla al truncar el prompt {#131_1}

Supongamos que una solicitud contiene instrucciones, historial de conversaciones y detalles del producto. Si la ventana de contexto se llena, la aplicación podría eliminar parte del historial o rechazar la solicitud. Cuenta los tokens en la entrada final, incluyendo los tokens especiales, y deja espacio suficiente para la respuesta.

### Cómo resolver conflictos entre reglas de clasificación {#132_1}

Las condiciones «mostrar todos los productos disponibles» y «ocultar los productos que no tienen certificado» proporcionan soluciones diferentes para los productos que están disponibles, pero no tienen certificado. Especifica la prioridad en este caso, indica la etiqueta que se espera utilizar para tales casos, y incluye esa información en las pruebas.

### Cuando el modelo interpreta un requisito como una preferencia {#133}

«Si es posible, oculta los productos sin certificado» deja margen para las excepciones. Si no las hay, escribe la condición exacta. «Devuelve `display = false` cuando `Certification = NONE`». Indica también cómo proceder cuando se desconoce el estado del certificado.

Al dar instrucciones a un agente, puedes [cometer el error contrario](#agent-design-brief). «Si falta el certificado, oculta el producto» describe el comportamiento esperado. «Añade una comprobación del certificado en cada pantalla» también decide dónde poner el código. Si aún no tienes claro dónde hacer la comprobación, pide al agente que busque la regla común de selección de productos y averigüe qué pantallas la usan.

## Qué parámetros de decodificación conviene comparar tras un error de clasificación {#8-sampling}

Cambiar de sitio las instrucciones y los datos del prompt puede alterar las puntuaciones iniciales (logits) de los posibles tokens siguientes. En cada paso de generación, el decodificador aplica a esas puntuaciones los ajustes elegidos, como la temperatura y el filtro top-K.

### Cómo influye la temperatura en la selección de etiquetas {#81-temperature}

Supón que cada etiqueta corresponde a un único token. Si la temperatura `T` es positiva y el conjunto de candidatos se mantiene fijo, reducir `T` hace más probable la etiqueta con mayor puntuación. Si va en cabeza la etiqueta incorrecta, bajar la temperatura puede reforzar el error. Con T = 0, el decodificador estándar de llama.cpp elige el candidato de mayor puntuación entre los que quedan.

### Cómo restringen top-K y min-P la selección de tokens durante la clasificación {#82-top-k-min-p}

Top-K limita el número de candidatos por orden de puntuación. Min-P fija un umbral relativo a la probabilidad más alta. Si un filtro descarta un token, el decodificador ya no puede elegirlo en ese paso. Si ambas etiquetas siguen disponibles (por ejemplo, `true` y `false`), la frecuencia con que aparece cada una depende de la distribución de probabilidad y de los parámetros de muestreo.

### Qué garantiza GBNF cuando el modelo selecciona una etiqueta {#83-gbnf-grammar}

En la tarea de moderar las fotografías, la gramática GBNF solo permite objetos JSON con un campo lógico llamado `can_be_used` («Puede ser publicado»). Para gramáticas que aceptan tanto `true` como `false`, ambos valores son igualmente válidos en términos de forma. Verifica el valor de acuerdo con las reglas de publicación y las características de la fotografía. Por ejemplo, si `Famous person: YES`, entonces un valor de `true` violaría la regla, aunque el objeto pasara la verificación de forma. Greedy es compatible con tales restricciones. [Ejemplo utilizando GBNF](#104-json-gbnf)

### Semillas y reproducibilidad en la clasificación {#84-seed}

La semilla fija el estado inicial del generador de números pseudoaleatorios. El muestreador puede elegir un token distinto del más probable. Compara ambas versiones con el mismo conjunto de semillas y anota la versión del ejecutable, el hardware y los parámetros de ejecución. Si los logits son distintos, argmax elige el mayor sin recurrir al azar.
