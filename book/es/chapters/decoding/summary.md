# 12. Cómo elegir una estrategia inicial de decodificación {#12-summary}

| Resultado deseado | ¿Por dónde empezar? | Qué comprobar |
| --- | --- | --- |
| Una etiqueta por elemento (por ejemplo, si se puede publicar una reseña) | [Decodificación voraz](#102-classification-extraction-grammar) | ¿Coincide la decisión con la del equipo de moderación? ¿Qué ocurre si faltan datos? |
| Un objeto JSON que procesará un programa | [Generación restringida por un esquema](#103-classification-gbnf-json-schema) | ¿Se puede analizar la respuesta completa? ¿Son correctos los tipos de los campos? ¿Coinciden los valores con los datos originales? |
| Varias maneras de expresar la misma idea | [Muestreo con temperatura positiva](#101-chat-general) | ¿Cambia la redacción sin alterar el significado? |
| Texto largo con pasajes repetidos | [Penalización por repetición](#51-repeat-penalty) | ¿Desaparecen las repeticiones innecesarias? ¿Se conservan los nombres y términos que deben repetirse? |

Consulta las [configuraciones de ejemplo](#10) para ver las solicitudes completas. Si una ejecución falla, empieza con la [tabla de solución de problemas](#132).
