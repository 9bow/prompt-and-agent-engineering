# 6. Límites de longitud y condiciones de parada {#6}

| Parámetro | Tipo | Finalidad |
| --- | --- | --- |
| `n_predict` | int | Número máximo de tokens a generar |
| `max_tokens` | int | Límite equivalente (alias compatible con OpenAI) |
| `stop` | lista de cadenas | Secuencias que detienen la generación |
| `n_keep` | int | Cantidad de tokens del inicio del prompt que se conservan al desplazar la ventana de contexto |

### Secuencias de parada {#-_1}

El servidor busca las secuencias de parada **después** de generar cada token. La cadena puede abarcar varios tokens. En cuanto el servidor la encuentra, detiene la generación y **excluye** esa cadena de la respuesta.

**Cómo elegir una secuencia de parada.** Por ejemplo, `"\n\nUser:"` funciona si marca el inicio del siguiente turno y nunca aparece en la propia respuesta. Tres acentos graves consecutivos pueden detener la generación justo donde empieza un bloque de código. Si necesitas el código, elige un marcador de cierre distinto y pruébalo con una respuesta que incluya código.

El motor de inferencia gestiona los tokens de fin de generación (EOS/EOG). Incluir la cadena literal `"</s>"` en `stop` indica al servidor que busque esos caracteres en el texto. En el endpoint nativo `/completion`, distingue entre los motivos de parada `eos`, `word` y `limit`. [Campos de la respuesta de llama-server](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/tools/server/README.md)

En una primera lectura, continúa con el [ejemplo de dos valores JSON válidos](#11-temperature00-top_k1-grammar). Para revisar una configuración existente, consulta las secciones sobre [penalizaciones por repetición y Mirostat](#7) y [tamaño del contexto](#8).
