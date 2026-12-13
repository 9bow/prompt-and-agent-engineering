# 10. Configuraciones iniciales recomendadas {#10}

**Para ejecutar +10.3 y +10.4**, utilice dos terminales, `curl` y [servidor local con un modelo GGUF](#prompt-order-reproduction). Solo use las instrucciones de inicio del servidor y comprobación de estado. Déjalo funcionando en la primera terminal. En el segundo, guarde una solicitud completa como `request.json` en una nueva carpeta y ejecute el [Comando en 10.4](#104-json-gbnf). Reemplace el contenido del archivo para la siguiente ejecución. Los otros bloques en este capítulo son configuraciones para combinar con su propio `prompt`.

Secciones 10.3 y 10.4 utilizar el nativo `POST /completion` endpoint. Pruebe la calidad en su propio modelo.

## 10.1 Chat y uso general {#101-chat-general}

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

Pruebe tanto las conversaciones ordinarias como las solicitudes que deben preservar nombres o números literalmente.

---

## 10.2 Clasificación y extracción sin gramática {#102-classification-extraction-grammar}

```json
{
  "temperature": 0.0,
  "top_k": 1
}
```

Este modo elige al candidato sobreviviente con la puntuación más alta. Si una aplicación consume la etiqueta, compruebe su validez y corrección por separado.

---

## 10.3 Clasificación con GBNF o JSON Schema {#103-classification-gbnf-json-schema}

`POST /completion` nativo acepta un esquema en `json_schema`. Envíe este cuerpo como `application/json`. El servidor devuelve el texto generado en `content`.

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

Esperar `false`. Cambie YES a NO solo en el registro de entrada y compruebe que el valor se convierte en `true`. El esquema permite ambos y verifica solo la forma.

---

## 10.4 JSON estricto con GBNF {#104-json-gbnf}

Esta gramática define un único campo, `code`, y dos valores permitidos. Al incrustar una cadena gramatical en JSON, escápese de las barras invertidas por segunda vez.

```json
{
  "prompt": "Return a JSON object with code equal to blue.",
  "temperature": 0,
  "top_k": 1,
  "n_predict": 32,
  "grammar": "root ::= \"{\\\"code\\\":\\\"\" (\"red\" | \"blue\") \"\\\"}\""
}
```

Guarde el cuerpo de la solicitud en `request.json` y ejecute `curl -sS -H 'Content-Type: application/json' --data-binary @request.json http://127.0.0.1:8080/completion`. Espere el objeto `{"code":"blue"}` dentro de `content`. Si la generación alcanza su límite, compruebe si el objeto está completo. [Nativo llama-server API](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/tools/server/README.md)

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

> Con `top_k = 0` desactivado, [top_p](#23-top-p-nucleus-sampling){.term-link} y [min_p](#24-min-p){.term-link} manejan el filtrado adaptativo.
>
> Esta configuración de escritura creativa permite una amplia selección de palabras. Una penalización de repetición leve mira hacia atrás en los últimos 256 tokens. La configuración `repeat_last_n` controla el historial de penaltis. La ventana de contexto sigue siendo del mismo tamaño.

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

Cuando necesite varias soluciones posibles, genere varias y ejecute las pruebas en cada una.

---

## 10.7 Mirostat como alternativa {#107-mirostat}

```json
{
  "mirostat": 2,
  "temperature": 0.8,
  "mirostat_tau": 5,
  "mirostat_eta": 0.1
}
```

Con `tau = 5`, la media de sorpresa objetivo es de aproximadamente cinco bits por token seleccionado. Esta implementación utiliza una rama Mirostat separada después de la temperatura. [Cómo funciona Mirostat](#72-mirostat)

---
