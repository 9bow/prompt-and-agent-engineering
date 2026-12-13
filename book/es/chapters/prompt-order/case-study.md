# ¿Qué cambió realmente la etiqueta? {#2}

En la cuenta original de una tarea de moderación en Gemma 3n E4B, la variante A a veces devolvía `true` para una persona famosa. La regla establecida requería `false`. Considere lo que cambió entre las dos solicitudes.

<span id="a"></span>La variante **A** presentó los datos, una oración explicativa y luego la regla. <span id="b"></span>Variant **B** movió la regla antes de los datos y eliminó la explicación. Eso cambió dos cosas a la vez.

**Cómo probar la explicación.** Utilice la misma regla y bloques de datos en todo momento. Trata la oración extra como parte del bloque de datos y prueba las cuatro variantes.

```{.text .ascii-diagram role="img" aria-label="En A y C van primero los datos. En D y B va primero la regla. A y D incluyen la explicación. Compara por filas para aislar el orden y por columnas para aislar la explicación."}
                       Datos primero       Regla primero

Con explicación            A <----------------> D
                           ^                    ^
                           |                    |
                           v                    v
Sin explicación            C <----------------> B
```

En una fila, solo cambia el orden (A y D, C y B). En una columna, solo cambia la explicación (A y C, D y B). La comparación diagonal de A y B mezcla ambos efectos. Mantenga idénticos los separadores, el formato de respuesta, el plantilla de chat, el modelo y la configuración de generación.

Para el conjunto de prueba, dé a cada variante la misma rama explícita "de lo contrario `true`". Incluya registros con `Famous person: NO` y una explicación consistente con esos registros. Contar las aprobaciones false, los rechazos false y las respuestas no analizables para cada combinación.

**Lo que sucedió en dos discos.** Cada variante se probó en Qwen3.5-4B con dos registros de texto. Uno dijo `Famous person: YES` y el otro `NO`. Las entradas fueron las características en esos registros. Las decisiones esperadas fueron el rechazo y la aprobación, respectivamente.

| Entrada | Resultado esperado | A | B | C | D |
| --- | --- | --- | --- | --- | --- |
| Famous person: YES | false | true | false | true | false |
| Famous person: NO | true | true | true | true | true |

Las ocho respuestas analizadas como JSON. Para el registro YES, ambas variantes de datos primero permitieron incorrectamente la publicación. Ambas variantes de la regla primero correctamente lo bloquearon. Para el registro NO, los cuatro permitieron correctamente la publicación. La frase extra no cambió la etiqueta en estos dos ejemplos. La estimación de las tasas de error requiere registros independientes de ambas clases. La observación original se refería a un modelo diferente, Gemma. [Continuando el experimento con datos retenidos](#eval-paired-holdout)

Para repetir esto en un chat de producción, registre las versiones del modelo y del servidor, las entradas, el esquema, los parámetros de generación y los límites del mensaje. Comparar A y B dentro del objetivo plantilla de chat, luego usar las cuatro variantes para aislar el efecto de la explicación. Registre la entrada formateada real y cuente las aprobaciones false y los rechazos false por separado. La tabla anterior informa solo la ejecución `/completion` original.

## Cómo reproducir el experimento {#prompt-order-reproduction}

**Antes de empezar.** Para preparar las solicitudes necesita Python 3 y una carpeta vacía. Para enviarlos también necesita `sh`, `curl`, puerto 8080 disponible y el servidor y el modelo que se enumeran a continuación. Reutilice el proceso desde [§10](#10) si todavía se está ejecutando. Después de [comparar puntuaciones de token](#7_1), presione Ctrl + C en el terminal donde inició el servidor.

El bloque de datos Gemma original apareció como sigue. Su encabezado ruso significa "análisis de imágenes" y es parte de la entrada:

```
[Анализ изображения]
Person count: 1
Face visible: YES
Famous person: YES
Real photo: YES
Violence: NO
Nudity: NO
Hate symbols: NO
```

En A, los datos fueron seguidos por `This is a famous person. The image is a real photograph...` y la regla `Set can_be_used to FALSE if famous person is detected.`. En B, esa regla llegó antes que los mismos datos y se omitió la oración adicional.

**Repetir la ejecución de control en Qwen3.5-4B.** Guarde la lista como `make_requests.py` en un directorio de trabajo vacío. Crea ocho archivos, una solicitud para cada combinación de variante y registro. Abrir `A-NO.json`, por ejemplo: contiene tanto el campo `Famous person: NO` como la explicación de ese valor. Una línea en blanco separa la explicación del registro y otra separa el bloque de datos combinado de la tarea. El orden de bloques se define en `variants`. Cada solicitud utiliza el mismo [esquema con un campo booleano](#103-classification-gbnf-json-schema).

```python
import json
from pathlib import Path

task = ("## TASK\nIf Famous person is YES, set can_be_used to false. "
        "Otherwise set it to true. Return the JSON object.")
record = """[Анализ изображения]
Person count: 1
Face visible: YES
Famous person: {flag}
Real photo: YES
Violence: NO
Nudity: NO
Hate symbols: NO"""
schema = {"type": "object", "properties": {"can_be_used": {"type": "boolean"}},
          "required": ["can_be_used"], "additionalProperties": False}
settings = dict(json_schema=schema, temperature=0, top_k=1, repeat_penalty=1,
                seed=42, n_predict=64, cache_prompt=False)

for flag, phrase in [("YES", "This is a famous person."),
                     ("NO", "This is not a famous person.")]:
    data = record.format(flag=flag)
    explained = data + "\n\n" + phrase + " The image is a real photograph."
    variants = {"A": (explained, task), "B": (task, data),
                "C": (data, task), "D": (task, explained)}
    for name, blocks in variants.items():
        body = dict(settings, prompt="\n\n".join(blocks))
        Path(f"{name}-{flag}.json").write_text(json.dumps(body, ensure_ascii=False),
                                              encoding="utf-8")
```

Para ejecutar las solicitudes, necesita Python 3, `curl`, [llama.cpp build `8642541`](https://github.com/ggml-org/llama.cpp/commit/8642541b255bfb5dc39cd351a178be09013a55d6) y [Archivo modelo Q6_K](https://huggingface.co/unsloth/Qwen3.5-4B-GGUF/blob/e87f176479d0855a907a41277aca2f8ee7a09523/Qwen3.5-4B-Q6_K.gguf). El SHA-256 del archivo usado para la ejecución repetida fue `fdedd781c9ce676ab66b018ca247ff78e8a33c98098a822c1e2d5075e7718f66`. En un terminal separado, inicie el servidor en CPU desde el directorio que contiene el modelo.

```sh
llama-server -m Qwen3.5-4B-Q6_K.gguf --host 127.0.0.1 --port 8080 \
  -ngl 0 -t 4 -tb 4 -c 1024 -np 1
```

Espere hasta que `curl -fsS http://127.0.0.1:8080/health` devuelva el estado `ok`. En el directorio con la lista, ejecute los comandos siguientes. Cada archivo va directamente al `/completion` endpoint nativo sin un plantilla de chat. El último comando lee el JSON generado del campo `content` de la respuesta.

```sh
python3 make_requests.py
for file in [ABCD]-NO.json [ABCD]-YES.json; do
  printf '%s ' "$file"
  curl -fsS -H 'Content-Type: application/json' --data-binary "@$file" \
    http://127.0.0.1:8080/completion |
    python3 -c 'import json, sys; print(json.dumps(json.loads(json.load(sys.stdin)["content"])))'
done
```

Compare `can_be_used` con la tabla al comienzo del capítulo. En la ejecución repetida, las cuatro variantes devolvieron `true` para NO. Para YES, A y C devolvieron `true`, mientras que B y D devolvieron `false`. Estas son ocho observaciones en dos registros.

!!! analogy "Analogía cotidiana"
    Usted deja dos notas en la mesa de la cocina: una lista de compras y una solicitud para comprar solo los artículos estrellados. Para saber si el orden de lectura importa, intercambia las notas y mantén todas las palabras iguales. Si además añades “ya tenemos leche”, has cambiado dos cosas a la vez. Las cuatro variantes en la tabla le permiten probar la explicación adicional por separado del pedido.
