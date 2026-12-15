# Cómo averiguar el resultado de una operación tras perder la conexión {#agent-recovery}

!!! principle "Principio de ingeniería"
    Un agente puede perder la respuesta a una solicitud de creación, después de que el servicio ya haya guardado el objeto. **Antes de enviar la solicitud, anota la clave de operación y los parámetros utilizados. En caso de fallo, busca el resultado utilizando la clave original, si el servicio lo permite.** Repetir la solicitud con una nueva clave puede causar la creación de un duplicado.

Imagina que la versión nocturna falla. Un ingeniero pide a un agente que abra una incidencia de soporte. El cliente envía la solicitud, pero la solicitud no se procesa a tiempo. El [registro de trabajo del agente](#agent-work-journal) describe el error y indica que la solicitud fue enviada, pero no hay número de incidencia asociado. Es posible que el servicio ya haya creado una incidencia, que todavía esté procesando la solicitud, o que nunca haya recibido esa solicitud.

**Lo que se debe conservar entre las diferentes ejecuciones.** Utiliza el registro de trabajo en formato Markdown para describir las operaciones y cómo verificarlas. La aplicación también necesita un registro de operaciones que permanezca intacto después de un reinicio. Registra el ID de la tarea, la clave de la operación, los parámetros acordados (proyecto, número de construcción y descripción del error), así como la confirmación más reciente proveniente del servicio. Si el directorio de trabajo del agente desaparece al final de la sesión, guárdese el registro de operaciones en otro lugar.

**Qué pedirle al siguiente agente.** Averigua cómo reconoce el servicio las solicitudes repetidas, dónde se consulta el resultado y cuánto tiempo conserva la asociación entre la clave y la incidencia. Una [clave de idempotencia](#tool-idempotency) solo sirve si el servicio trata las solicitudes repetidas con la misma clave como una sola operación.

**Qué hacer si se agota el tiempo de espera.** Busca el resultado con la clave de la operación. Aplica la primera fila de la tabla que corresponda a lo que sabes. Cada vez que recibas información nueva, vuelve a leer la tabla desde el principio.

| Lo que sabes después del fracaso | Acción siguiente |
| --- | --- |
| El servicio confirma que creó la incidencia, y que los parámetros coinciden con los requisitos necesarios. | Guarda el número de incidencia asignado en el registro de la aplicación. La recuperación está completada. |
| Los parámetros son diferentes, la garantía ha expirado, se prohíben los intentos de reintento, o no se puede determinar si un reintento es seguro. | Deja de reiniciar automáticamente. Si es posible, lee el historial de servicio sin modificarlo. Indica al ingeniero qué puede verificar. |
| El servicio todavía está procesando la solicitud, o bien, la verificación del estado está temporalmente indisponible. | Deja el resultado sin resolver. Repite únicamente la verificación del estado, dentro de los límites de tiempo y de esfuerzo establecidos. Lleva el asunto a un ingeniero cuando alcance cualquiera de esos límites. |
| La conciliación está completada; no se encontró ninguna incidencia. El contrato permite un reintento en este estado. La garantía sigue en vigor y los intentos continúan. | Por favor, reenvíe la solicitud original, utilizando los mismos datos y clave. Verifica el resultado. |
| Ninguna de las condiciones anteriores aplica, o bien, has alcanzado el límite en los envíos no confirmados. | Registra lo que sabes sobre esa solicitud. Si el resultado es desconocido, indícalo. Deja de enviar solicitudes hasta que un ingeniero decida cómo proceder. |

Supongamos que el servicio de estado no está disponible y que la clave ya ha expirado. Incluso después de que la conectividad vuelva a estar disponible, enviar nuevamente la solicitud con esa clave podría generar un segundo incidencia. Se puede inspeccionar el historial sin tener que escribir en él. Si el servicio ya ha confirmado el número de la incidencia y los parámetros, no hay razón para esperar a que la clave expire.

Al buscar por el título de la incidencia, es posible encontrar errores similares de versiones anteriores. Un resultado vacío no demuestra que la incidencia no existe, especialmente si la indexación de búsquedas está retrasada. Informa exactamente lo que puede confirmar.

En este ejemplo, el servicio creó incidencia `T17`. El `X` marca la respuesta perdida.

```{.text .ascii-diagram role="img" aria-label="El cliente guarda la op-42 antes de enviar la solicitud. El servicio crea un T17, pero la respuesta se pierde. Después de reiniciar, el cliente consulta el resultado utilizando el mismo parámetro y guarda la confirmación obtenida."}
Cliente                Servicio
  |                       |
  | guardar op-42         |
  |--- crear (op-42) ---->|
  |                       | T17
  |          X <-- respuesta -|
  |                       |
  | reiniciar             |
  |--- buscar (op-42) --->|
  |<--------- T17 --------|
  | guardar T17           |
```

## Cómo localizar una incidencia tras reiniciar sin crear un duplicado {#agent-recovery-exercise}

En este ejercicio, un script crea una incidencia relacionada con una construcción fallida. La conexión se interrumpe antes de que la respuesta llegue al cliente. En la próxima ejecución, podrás recuperar el número de la incidencia existente, sin tener que enviar otra solicitud de creación.

**Para practicar.** En un directorio vacío, ejecuta `python3 -c "import sqlite3; print(sqlite3.sqlite_version)"`. Un número de versión confirma que el módulo está disponible. Utiliza un directorio separado para cada escenario, de modo que el script no pueda recuperar un registro de `session.db` proveniente de una tentativa anterior.

Para esta actividad opcional, es útil tener conocimientos sobre las tablas y transacciones de SQLite. Guarda el archivo `recover_ticket.py` en un directorio vacío. Uno de los bases de datos de SQLite representa el registro de las acciones de la aplicación, mientras que el otro sirve como sistema de seguimiento de problemas.

**¿Cómo se relacionan los tres identificadores entre sí?** Supongamos que la aplicación se reinicia después de enviar una solicitud para presentar una incidencia por un fallo en la construcción nocturna.

1. La aplicación conoce el ID de la solicitud, `request-7`. Utiliza ese ID para recuperar la clave de operación `op-42` desde `session.db`. La aplicación guardó esta clave antes de enviar la solicitud.
2. Con esta clave, la aplicación solicita un resultado del servicio. En nuestro ejemplo, el servicio busca la cadena `op-42` en su base de datos, que se llama `service.db`.
3. Si la incidencia existe, el servicio devuelve el número asignado: `T17`. La aplicación lo registra junto con la solicitud en `session.db`.

El script usa tres identificadores fijos para mostrar cómo recuperarse tras perder una respuesta. Omite los parámetros de compilación. En producción, asigna una clave distinta a cada tarea nueva. `INSERT OR IGNORE` evita una segunda inserción con la misma clave única, pero no compara los parámetros. Guarda los parámetros junto a la clave en el servidor y rechaza las solicitudes que reutilicen esa clave con parámetros distintos.

```python
import argparse
import sqlite3

parser = argparse.ArgumentParser()
parser.add_argument("step", choices=["send", "resume"])
step = parser.parse_args().step

request_id = "request-7"
session = sqlite3.connect("session.db")
with session:
    session.execute(
        "CREATE TABLE IF NOT EXISTS operations "
        "(request TEXT PRIMARY KEY, operation TEXT UNIQUE, ticket TEXT)"
    )
    if step == "send":
        session.execute(
            "INSERT OR IGNORE INTO operations (request, operation) VALUES (?, ?)",
            (request_id, "op-42"),
        )

row = session.execute("SELECT operation FROM operations WHERE request = ?", (request_id,)).fetchone()
if row is None:
    raise SystemExit("La operación no figura en el registro.")
operation = row[0]

service = sqlite3.connect("service.db")
with service:
    service.execute("CREATE TABLE IF NOT EXISTS tickets (operation TEXT PRIMARY KEY, ticket TEXT)")
    if step == "send":
        service.execute("INSERT OR IGNORE INTO tickets VALUES (?, ?)", (operation, "T17"))

if step == "send":
    print("Se perdió la respuesta del servicio. Operación", operation, "pendiente de verificación.")
    raise SystemExit(75)

receipt = service.execute("SELECT ticket FROM tickets WHERE operation = ?", (operation,)).fetchone()
if receipt is None:
    raise SystemExit("La creación aún no se ha confirmado.")
with session:
    session.execute("UPDATE operations SET ticket = ? WHERE request = ?", (receipt[0], request_id))
print("El servicio confirmó la incidencia", receipt[0])
```

1. Ejecuta `python3 recover_ticket.py send`. El script guarda la clave de operación `op-42` en el registro de la aplicación, `session.db`, y crea la incidencia `T17` en la base de datos del servicio, `service.db`. Después termina con el código 75 para simular que se ha perdido la respuesta. El campo del número de incidencia sigue vacío en el registro de la aplicación.
2. En el mismo directorio, ejecuta `python3 recover_ticket.py resume`. El nuevo proceso lee la clave, consulta el resultado al servicio e imprime «El servicio confirmó la incidencia T17». Vuelve a ejecutar `resume`. Recibirás el mismo número y en el servicio seguirá habiendo una sola incidencia.
3. El script abre `session.db` y `service.db` con rutas relativas al directorio de trabajo. Entra en otro directorio vacío y ejecuta el mismo script por su ruta absoluta con el argumento `resume`. El programa crea un registro vacío en este directorio y muestra «La operación no figura en el registro». El registro del paso 2 sigue en el directorio anterior. Si la clave existe pero el servicio no puede confirmar el resultado, deja constancia de que la creación de la incidencia sigue sin confirmarse.
4. Copia el script a otro directorio vacío. Inserta `raise SystemExit(75)` justo antes de `service = sqlite3.connect("service.db")`, sin sangría. Ejecuta `send`, quita la línea que añadiste y ejecuta `resume`. El programa debe mostrar «La creación aún no se ha confirmado.» y devolver el código de salida 1. La clave de operación está en el registro, pero el servicio no ha creado la incidencia. Disponer de la clave no demuestra que la operación haya tenido éxito.

Tras ejecutar `resume`, comprueba la tabla de incidencias en los dos directorios. Ejecuta el siguiente comando primero en la carpeta del paso 2 y después en la del paso 4.

```sh
python3 -c "import sqlite3; print(list(sqlite3.connect('service.db').execute('SELECT operation, ticket FROM tickets')))"
```

Después de la reconciliación exitosa, registra en el registro de recuperación en `md_protocols/` que el servicio confirmó la incidencia `T17` para la operación `op-42`. Si un ingeniero posteriormente pregunta si la versión ahora pasa las pruebas, obtenga el resultado actual del proceso de prueba con los permisos necesarios. El número de la incidencia solo confirma que se creó la incidencia. Es posible que el estado de la versión haya cambiado desde entonces.

!!! analogy "Analogía cotidiana"
    Supongamos que pierdes la conexión mientras te registras para un curso, y que no llega ningún correo de confirmación. Antes de ocupar un segundo lugar en el curso, pides al organizador que busque tu primer registro por su número.

!!! result-check "Cómo comprobar el resultado"
    En el paso 1, el servicio creó una incidencia, pero su respuesta se perdió. En el paso 2, repetir la operación `resume` debería confirmar el mismo número de incidencias. La tabla `tickets` en `service.db` debería contener una fila: `[('op-42', 'T17')]`. En el paso 4, el script se detuvo antes de crear una incidencia en la base de datos del servicio. La tabla sigue vacía (`[]`), por lo que el cliente no puede confirmar la creación de la incidencia.
