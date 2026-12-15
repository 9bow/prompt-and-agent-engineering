# 10. Configuraciones iniciales de llama.cpp para tareas habituales {#10}

**Para los ejercicios 10.3 y 10.4** necesitas dos terminales, `curl` y [un servidor local con un modelo GGUF](#prompt-order-reproduction).

1. En el primer terminal, ejecuta `llama-server` desde la carpeta que contiene el modelo. Deja que este programa continúe en ejecución. Si ve mensajes provenientes del servidor en este terminal, y no hay ningún prompt para la entrada de comandos, eso es lo que debería ocurrir.
2. En el segundo terminal, ejecuta el comando `curl -fsS http://127.0.0.1:8080/health`. Si el modelo todavía se está cargando, repite la comprobación más tarde. Espera a que el estado se convierta en `ok`.
3. En el segundo terminal, cambia a un directorio de trabajo vacío. Guarda una solicitud completa de la sección §10.3 o §10.4 como `request.json`. Ejecuta la [ordenación de comandos de la sección §10.4](#104-json-gbnf) desde ese directorio. Para el segundo experimento, reemplé el contenido del archivo y ejecuta nuevamente la ordenación de comandos.

En ambos experimentos, se utiliza el endpoint `POST /completion`. Los otros bloques de este capítulo configuran las opciones de configuración; es necesario agregar su `prompt` a esas opciones también. Prueba la calidad de los resultados en su propio modelo.

## 10.1 Conversación general {#101-chat-general}

```json
{
  "temperature": 0.7,
  "top_k": 40,
  "top_p": 0.95,
  "min_p": 0.05,
  "repeat_penalty": 1.1,
  "repeat_last_n": 64
}
```

Evalúa las respuestas no solo en conversaciones normales, sino también en solicitudes, donde es necesario mantener los nombres o números tal como están.

---

## 10.2 Clasificación y extracción sin gramática {#102-classification-extraction-grammar}

```json
{
  "temperature": 0.0,
  "top_k": 1
}
```

Cuando `temperature = 0` y `top_k = 1`, el decodificador selecciona el token que tenga la puntuación más alta entre los candidatos restantes. Durante la clasificación, se verifica si la etiqueta obtenida está incluida en la lista de etiquetas permitidas, y si es válida para este ejemplo.

---

## 10.3 Clasificación con restricciones de JSON Schema {#103-classification-gbnf-json-schema}

En este ejemplo, el modelo determina si se permite la publicación de una fotografía, basándose en su descripción. El esquema define solo un campo lógico: `can_be_used`. Envía la solicitud a la endpoint `POST /completion` del servidor llama.cpp, con el tipo de contenido `application/json` y el esquema en el campo `json_schema`. El campo `content` en la respuesta del servidor contendrá el texto generado.

```json
{
  "prompt": "If Famous person is YES, can_be_used must be false; otherwise true. Famous person: YES. Return a JSON object with boolean can_be_used.",
  "temperature": 0,
  "repeat_penalty": 1,
  "n_predict": 64,
  "json_schema": {
    "type": "object",
    "properties": {
      "can_be_used": {
        "type": "boolean"
      }
    },
    "required": [
      "can_be_used"
    ],
    "additionalProperties": false
  }
}
```

Si la descripción contiene `Famous person: YES`, se espera `false` en `can_be_used`. Al final del prompt, sustituye solo `Famous person: YES` por `Famous person: NO`. Deja intacta la regla y comprueba que ahora el campo valga `true`. El esquema JSON admite ambos valores.

---

## 10.4 Cómo especificar un formato JSON con GBNF {#104-json-gbnf}

Para enviar la respuesta en formato JSON al modelo, la gramática GBNF permite que haya solo un campo llamado `code`, cuyos valores pueden ser `red` o `blue`. La elección del color deseado se determina según las instrucciones dadas en el prompt. En JSON, las barras incluidas en la cadena de gramática se escapan nuevamente al ser escrita.

```json
{
  "prompt": "Return a JSON object with code equal to blue.",
  "temperature": 0,
  "top_k": 1,
  "n_predict": 32,
  "grammar": "root ::= \"{\\\"code\\\":\\\"\" (\"red\" | \"blue\") \"\\\"}\""
}
```

Guarda el cuerpo de la solicitud en `request.json` y ejecuta el comando `curl -sS -H 'Content-Type: application/json' --data-binary @request.json http://127.0.0.1:8080/completion`.

**¿Por qué hay barras verticales invertidas visibles en el resultado?** El servidor retorna el objeto JSON, y el texto generado por el modelo se pasa como una cadena de texto al campo `content`. Por lo tanto, en la respuesta del servidor, se puede ver algo como `"content":"{\"code\":\"blue\"}"`. Los guiones alrededor de la cadena de texto están entre paréntesis.

Interpreta la respuesta del servidor como JSON, y lee el campo `content`. El valor esperado es la cadena de texto `{"code":"blue"}`. Ahora, interprete esta cadena de texto como JSON, y compara el valor del campo `code` con el valor `blue`. Si la generación falla debido a algún límite, la primera interpretación podría tener éxito, mientras que la segunda interpretación detectará un objeto incompleto. [API nativa llama-server](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/tools/server/README.md)

---

## 10.5 Escritura creativa y narrativa {#105-storytelling}

```json
{
  "temperature": 0.9,
  "top_k": 0,
  "top_p": 0.95,
  "min_p": 0.05,
  "repeat_penalty": 1.15,
  "repeat_last_n": 256
}
```

> `top_k = 0` (desactivado) - Dependemos de [top_p](#23-top-p-nucleus-sampling){.term-link} y [min_p](#24-min-p){.term-link} para el filtrado adaptativo.
>
> En este modo, existe una amplia selección de palabras para el texto creativo. La penalidad `repeat_penalty = 1.15` tiene en cuenta los últimos 256 tokens. El parámetro `repeat_last_n` determina la profundidad de la historia de penalizaciones. El tamaño de la ventana de contexto se mantiene sin cambios.

---

## 10.6 Generación de código {#106-code-generation}

```json
{
  "temperature": 0.2,
  "top_k": 40,
  "top_p": 0.9,
  "min_p": 0.05,
  "repeat_penalty": 1.0
}
```

Para comparar varias variantes de código para una misma tarea, genere dichas variantes utilizando el mismo prompt. Luego, ejecuta el mismo conjunto de pruebas para cada una de ellas.

---

## 10.7 Generación con Mirostat v2 {#107-mirostat}

```json
{
  "mirostat": 2,
  "temperature": 0.8,
  "mirostat_tau": 5,
  "mirostat_eta": 0.1
}
```

Con `tau = 5`, Mirostat intenta mantener una información media de 5 bits por token elegido. En esta implementación sigue una rama propia después de aplicar la temperatura. [Cómo funciona Mirostat](#72-mirostat)

---
