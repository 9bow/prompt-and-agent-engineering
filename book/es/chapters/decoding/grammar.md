# 4. Gramática (GBNF) {#4-grammar-gbnf}

## 4.1 Para qué sirve una gramática {#41-grammar}

GBNF describe cadenas válidas. El descodificador rastrea el estado de análisis sintáctico del prefijo generado, incluyendo estructuras anidadas. Admite un token solo si su texto es compatible con ese estado. Una salida completada según la gramática sigue su sintaxis. Un stop externo puede dejar al cliente con solo un prefijo.

!!! analogy "Analogía cotidiana"
    El campo «Número de vuelo» admite dos letras seguidas de tres cifras. Después de `AB` puedes pegar `12`, pero `1X` incumpliría el formato. El número completo `AB123` cumple el formato. Para saber si ese vuelo opera hoy, hay que consultar el horario.

## 4.2 JSON Schema y salida estructurada {#42-json-schema}

Elija el formato de solicitud para la endpoint que utilice.

- Para `/completion`, proporcione `json_schema` o `grammar`. Ver el [dos solicitudes completas](#103-classification-gbnf-json-schema) en el número 10.
- Para `/v1/chat/completions`, coloque el campo `response_format` que se muestra a continuación al mismo nivel que `messages` en el cuerpo de la solicitud.

llama.cpp convierte el subconjunto soportado de Esquema JSON en una gramática. Se pueden omitir algunas restricciones. Valide el objeto completado con un validador completo para su esquema. [JSON Schema support in llama.cpp](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/grammars/README.md#json-schemas--gbnf)

```json
{
  "response_format": {
    "type": "json_schema",
    "json_schema": {
      "name": "classification",
      "strict": true,
      "schema": {
        "type": "object",
        "properties": {
          "label": { "type": "string", "enum": ["positive", "negative", "neutral"] },
          "confidence": { "type": "number" }
        },
        "required": ["label", "confidence"],
        "additionalProperties": false
      }
    }
  }
}
```

## 4.3 Compatibilidad con la decodificación voraz {#43-greedy}

Tanto decodificación voraz como el muestreo aleatorio funcionan con una gramática activa. Greedy selecciona un líder entre los candidatos válidos restantes. El muestreo puede elegir diferentes continuaciones si los filtros dejan varias.

### ¿Qué pasa si el token con mayor puntuación no es válido? {#_8}

Supongamos que `maybe` tiene la puntuación más alta después de `{"answer":`, pero el campo debe ser booleano. Una máscara de gramática elimina `maybe`. Si llama.cpp probó primero un candidato sin la máscara, vuelve a intentarlo con la máscara después del rechazo. Ninguna de las dos trayectorias requiere una temperatura positiva. [Orden de validación del candidato](#11)

### Qué comprobar después de la generación {#_9}

Analiza el texto como JSON y comprueba los tipos y las restricciones del esquema. Por último, compara los valores con la fuente. Un `true` incorrecto en lugar de `false` puede pasar ambas comprobaciones formales.

## 4.4 Cómo diagnosticar problemas de gramática {#44-grammar}

1. Para JSON truncado, inspeccione la razón de parada, `n_predict`, contexto disponible y cadenas `stop`. Confirme que la aplicación recopiló cada fragmento de una respuesta transmitida.
2. Si la respuesta se completa pero los campos no son esperados, verifique el nombre del parámetro endpoint y el soporte para las palabras clave del esquema JSON que utilizó.
3. Si los tipos son correctos pero un valor es erróneo, prueba el prompt y los datos con ejemplos de respuesta conocida. Aumentar top-K por sí solo no corrige un error de clasificación.

---
