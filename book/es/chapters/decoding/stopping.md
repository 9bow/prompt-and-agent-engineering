# 6. Límites de longitud y condiciones de parada {#6}

| Parámetro | Tipo | Finalidad |
| --- | --- | --- |
| `n_predict` | int | Número máximo de tokens que se generarán |
| `max_tokens` | int | Misma limitación (alias compatible con OpenAI). |
| `stop` | string\[\] | Secuencias de detención (detención de la generación) |
| `n_keep` | int | El número de tokens que se conservan desde el inicio de la solicitud, cuando se corta el contexto. |

### Cómo detienen la generación las secuencias de parada {#-_1}

El servidor verifica si existe una secuencia de «stop» **después** de que genere cada token. Una coincidencia puede abarcar varios tokens. Una vez que el servidor encuentra una cadena que coincida, la generación de tokens se detiene. La salida final **excluye esa secuencia de stop**.

**Cómo seleccionar la línea de parada.** Por ejemplo, `"\n\nUser:"` es adecuado si indica el inicio de la próxima repetición y no aparece en el contenido de la respuesta. Se pueden utilizar tres barras invertidas para terminar el proceso de generación tan pronto como se abra el bloque de código. Si quieres usar un marcador separado para indicar el final del bloque, selecciónelo por separado y prueba su funcionamiento con el código de ejemplo.

El motor de inferencia reconoce los tokens especiales de fin de secuencia o de generación (EOS/EOG). Si incluyes la cadena `"</s>"` en la lista `stop`, el servidor busca esos caracteres literales en el texto.

**¿Cómo podemos averiguar por qué el servidor dejó de generar respuestas?** En la respuesta proveniente del endpoint nativo `/completion`, busca el campo llamado `stop_type`.

- `eos` significa el modelo seleccionado el token de fin de secuencia.
- `word` - El servidor ha encontrado la cadena de caracteres especificada. Esto puede incluir hasta varios signos de puntuación.
- `limit` - Los tokens disponibles para la generación se han agotado. Compara el número de tokens emitidos con `n_predict`, y verifica cuánto espacio queda en el contexto.

Si estás esperando JSON, verifica si puedes analizar completamente el objeto, por alguna razón. [Campos de respuesta de llama-server](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/tools/server/README.md)

Para el curso básico, ve a [Context size en §8](#8). Luego, continúe con la experiencia con cuatro tokens en §9.1. Si actualmente está trabajando con JSON dañado, abre [el ejemplo con dos valores permitidos en §11](#11-temperature00-top_k1-grammar) de inmediato. Los parámetros especializados, incluyendo [DRY penalties y Mirostat](#7), se tratan en §7.
