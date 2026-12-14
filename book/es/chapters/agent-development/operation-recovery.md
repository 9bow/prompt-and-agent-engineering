# Cuando la ejecución se interrumpe antes de recibir la respuesta {#agent-recovery}

!!! principle "Principio de ingeniería"
    Si se pierde la respuesta, el resultado queda en duda. **Guarda la clave y los parámetros de la operación antes del envío. Tras un fallo, consulta el resultado con la clave original si el servicio lo permite.** Sin una garantía de idempotencia, un reintento puede duplicar la operación.

En el [registro de la tarea](#agent-work-journal) encontraste el comando y repetiste la consulta de un pedido. Ahora un cliente pide ampliar el plazo de recogida y el operador autoriza crear una incidencia. El agente envía la solicitud y pierde la conexión. El registro confirma el envío, pero falta el número de incidencia. Otro agente podría crear una segunda al intentar terminar la tarea. ¿Cómo averiguar qué ocurrió con la primera?

El contexto del modelo contiene lo que el agente ha visto en el paso actual. El registro Markdown explica por qué se pidió la prórroga. Para verificar el resultado con el servicio, el programa necesita conservar **el estado de la operación** con la clave, los parámetros y la última confirmación. Guarda la clave antes del envío para poder recuperarla tras reiniciar. En el ejemplo se usa un archivo de base de datos. Si el directorio de trabajo puede desaparecer al terminar el proceso, guarda el estado fuera de él. [Cómo funcionan las claves de idempotencia](#tool-idempotency)

En el primer ejercicio, el servicio creó la incidencia `T17`. La `X` indica que la respuesta se perdió. Si el servicio no confirma la creación durante la consulta, el resultado sigue siendo desconocido.

```{.text .ascii-diagram role="img" aria-label="El cliente guarda op-42 antes de enviar la solicitud. El servicio crea T17 y la respuesta se pierde. Tras reiniciarse, el cliente consulta la misma clave y guarda la confirmación."}
Cliente               Servicio
  |                       |
  | guardar op-42         |
  |--- crear (op-42) ---->|
  |                       | T17
  |          X <- resp. --|
  |                       |
  | reiniciar             |
  |--- buscar (op-42) --->|
  |<--------- T17 --------|
  | guardar T17           |
```

## Dos ejecuciones, una sola incidencia {#agent-recovery-exercise}

**Antes de empezar.** En un directorio nuevo, ejecuta `python3 -c "import sqlite3; print(sqlite3.sqlite_version)"`. Si aparece el número de versión, el módulo está disponible. Usa un directorio distinto para cada escenario para que cada uno tenga su propio registro.

Para este ejemplo opcional conviene conocer las tablas y las transacciones de SQLite. Guarda `recover_ticket.py` en un directorio vacío. Una base de datos SQLite representa el registro de la aplicación y otra simula el sistema del punto de recogida. La sesión gestiona la solicitud `request-7` del pedido `passage / A-17` y guarda `op-42` como clave de la operación externa. En un sistema real, cada solicitud distinta tiene su propia clave.

El ejemplo usa identificadores fijos (`request-7`, `op-42` y `T17`). Ninguna de las bases de datos guarda los parámetros del pedido. `INSERT OR IGNORE` evita insertar dos filas con la misma clave única, pero no compara los parámetros. En un servicio real, guárdalos junto a la clave y rechaza su reutilización con parámetros distintos.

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

1. Ejecuta `python3 recover_ticket.py send`. El script confirma las dos transacciones y termina con el código 75 para simular la pérdida de la respuesta. En `session.db` se conserva la clave de la operación y el campo del resultado está vacío. La incidencia ya existe en `service.db`.
2. Ejecuta `python3 recover_ticket.py resume` en el mismo directorio. El nuevo proceso lee la clave y consulta el resultado al servicio. Debe mostrar “El servicio confirmó la incidencia T17”. Repite `resume`. El número debe seguir siendo el mismo y solo debe haber una incidencia.
3. Desde otro directorio vacío, ejecuta directamente `resume` indicando la ruta al mismo script. Debe aparecer “La operación no figura en el registro”. El programa necesita la clave guardada para consultar el resultado. Si la clave existe pero el servicio no puede confirmar lo ocurrido, deja la operación pendiente de verificación.
4. En otro directorio vacío, copia el script e inserta `raise SystemExit(75)` sin sangría justo antes de `service = sqlite3.connect("service.db")`. Ejecuta `send`, quita la línea añadida y ejecuta `resume`. Debe aparecer “La creación aún no se ha confirmado” con código de salida 1. La clave ya está en el registro, pero el servicio aún no ha creado la incidencia. La clave por sí sola no demuestra que la operación se haya completado.

Después de ejecutar `resume`, consulta la tabla de incidencias. Ejecuta este comando en el directorio del paso 2 y luego en el del paso 4.

```sh
python3 -c "import sqlite3; print(list(sqlite3.connect('service.db').execute('SELECT operation, ticket FROM tickets')))"
```

Cuando recibas la confirmación, añade “El servicio devolvió T17 para op-42” al registro Markdown de recuperación en `md_protocols/`. Ya puedes comunicar el número de incidencia al operador. Si más tarde el cliente pregunta por el estado actual del pedido, vuelve a consultarlo con los permisos del operador. Puede haber cambiado desde que se creó la incidencia.

!!! analogy "Analogía cotidiana"
    La caja se queda sin papel justo después de un pago. El cajero conserva el número de la operación y el sistema de pagos guarda el resultado. Quien toma el relevo usa el número para verificar el pago e imprimir el recibo. Una nota que diga “el cliente vino a pagar” explica las circunstancias, pero no confirma el cobro ni justifica cobrar de nuevo.

!!! result-check "Cómo verificar el resultado"
    En el paso 1, el servicio creó la incidencia, pero se perdió la respuesta. En el paso 2, al repetir `resume` debe confirmarse el mismo número. En la tabla debe quedar una sola fila, `[('op-42', 'T17')]`. En el paso 4, la interrupción ocurrió antes de guardar la incidencia. La tabla está vacía (`[]`) y el cliente no puede confirmar la creación.
