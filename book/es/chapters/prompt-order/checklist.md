# Lista de verificación del prompt antes del lanzamiento {#14-}

<span id="15"></span>Decide qué características debe extraer el modelo y qué decisiones se pueden implementar en el código. Compara los dos prompts con los mismos registros.

- ¿Has definido las etiquetas esperadas para la aprobación, el rechazo y el caso de un dato desconocido?
- Una vez aplicados la plantilla de chat y el límite de longitud, ¿puede el modelo ver tanto la regla como el registro?
- Al probar el orden, ¿mantuviste fijos el texto de los bloques, los separadores, los roles de los mensajes y el formato de respuesta?
- ¿Anotaste las versiones del modelo y del entorno de ejecución, los parámetros de decodificación y las semillas del muestreo aleatorio?
- ¿Contaste por separado los resultados que no se pudieron interpretar, las aprobaciones erróneas y los rechazos erróneos?
- ¿Con qué frecuencia se aprobó un registro que requería revisión humana? ¿Con qué frecuencia se devolvió `null` cuando los datos permitían decidir automáticamente?
- ¿Hay casos con un único motivo de rechazo, sin ninguno y con datos incompletos?
- ¿Indicaste el número de ejemplos y el denominador de cada métrica? Repetir un registro con distintas semillas mide la variabilidad de ese registro concreto.

<span id="16"></span>Si cambian a la vez el orden de los bloques y la frase explicativa, un cambio de etiqueta no basta para determinar la causa. Repasa las [cuatro variantes del experimento](#2).

<span id="17"></span>Guarda el prompt elegido junto con las respuestas de referencia y las condiciones de ejecución. Continúa con la [primera tarea del agente](#agent-development) o consulta los [ejemplos de clasificación](#9_1) y la [guía de estructura del prompt](#appendix-a_1) para un caso concreto.
