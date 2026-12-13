# Guía de consulta para corregir fallos de clasificación {#appendix-a_1}

| Elemento | Qué especificar | Cómo comprobarlo |
| --- | --- | --- |
| Artículo 5 | Condición, prioridad y rama “de lo contrario” | Un par de discos con diferentes etiquetas esperadas |
| Entrada | Un bloque separado, tipos de campo y valores permitidos | Valores conocidos, ausentes y contradictorios |
| Formato de respuesta | Tipos de campo y esquema de objetos | Analizar la respuesta completada con un validador |
| Ejemplos | Registros de ambas clases con respuestas de referencia | Evaluar en otros registros |
| Posición de bloque | Un orden fijo dentro del mensaje | Una comparación emparejada que intercambia los bloques textualmente |

## Reformulación de una regla {#appendix-b}

| Original | Posible edición | Qué comprobar |
| --- | --- | --- |
| `This is a famous person` | `Famous person: YES` | ¿La fuente confirma el campo? |
| `set to false if possible` | `If famous_person = YES, return false` | ¿Es realmente obligatoria la norma? |
| Regla y entrada comparten un párrafo | Dos bloques claramente etiquetados | ¿Cambia la precisión cuando los intercambia? |
| `It appears to be...` | `UNKNOWN` y una cita de la fuente | ¿Se preservó la incertidumbre? |
| Una respuesta parecía buena | Una tabla de errores para ambas clases | ¿Cuántos ejemplos pertenecían a cada clase? |

## Errores frecuentes en los prompts {#13_1}

### Una regla perdida por truncamiento {#131_1}

Supongamos que una solicitud contiene una instrucción, un historial de conversaciones y un registro de producto. Cuando la entrada excede la ventana, la aplicación puede descartar parte del historial o rechazar la solicitud. Pruebe la entrada final cerca del límite de longitud, incluyendo tokens de plantilla de chat y espacio para la respuesta.

### Reglas contradictorias {#132_1}

"Mostrar todos los productos en stock" y "ocultar productos sin certificado" dan decisiones opuestas para un producto en stock, no certificado. Establezca la prioridad, indique la etiqueta esperada para ese caso y agréguela a las pruebas.

### Una regla obligatoria expresada como preferencia {#133}

“Ocultar productos no certificados si es posible” deja espacio para excepciones. Si las excepciones no están previstas, especifique “cuando `Certification = NONE`, devuelva `display = false`”. Defina el comportamiento para un estado desconocido por separado.

## Qué ajustes comparar {#8-sampling}

Cambiar el orden de bloques puede cambiar el logits sin procesar. El decodificador aplica entonces sus restricciones configuradas a los candidatos en cada paso.

### Temperatura {#81-temperature}

Con una temperatura positiva y un conjunto fijo de candidatos, la reducción de T fortalece la ventaja del token líder. Si la etiqueta incorrecta conduce, una T inferior puede reforzar el error. En llama.cpp decodificación ordinario, T = 0 selecciona un máximo entre los candidatos restantes.

### Top-K y Min-P {#82-top-k-min-p}

Top-K limita a los candidatos por rango. Min-P establece un umbral relativo a la probabilidad del token principal. En ese paso no se puede seleccionar un token excluido. Incluso si ambas etiquetas permanecen disponibles, sus frecuencias dependen de toda la distribución y los ajustes.

### Gramática GBNF {#83-gbnf-grammar}

Una gramática solo puede permitir un objeto con un campo `can_be_used` booleano. Tanto `true` como `false` tienen una forma válida. Compruebe el valor real contra las características de entrada. Greedy decodificación funciona con esta restricción. [Ejemplo GBNF](#104-json-gbnf)

### Semilla y reproducibilidad {#84-seed}

Una semilla establece el estado inicial de un generador de números pseudoaleatorios. No selecciona el token más probable. Utilice el mismo conjunto de semillas en ambas variantes de una comparación emparejada. Registra las opciones de compilación, hardware y inicio. Pure argmax no hace ninguna elección aleatoria entre tokens con puntuaciones desiguales.
