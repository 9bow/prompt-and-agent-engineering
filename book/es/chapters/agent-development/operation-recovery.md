# Cuando la ejecución se interrumpe antes de recibir la respuesta {#agent-recovery}

En la [registro de tareas](#agent-work-journal) se encontró el comando y se repitió la búsqueda de pedidos. Ahora considere una petición diferente. Un cliente quiere que su paquete se mantenga por más tiempo, y el operador autoriza la creación de una incidencia. Su agente envía la solicitud y pierde la conexión. El registro muestra que fue enviado pero no contiene ningún número incidencia. Pedir a otro agente que “termine el trabajo” podría crear un segundo incidencia. ¿Cómo saber qué le pasó a la primera?

El contexto del modelo contiene lo que el agente vio en el paso actual. El registro Markdown le dice a usted y a un nuevo agente por qué el operador solicitó una extensión. Para comprobar el resultado con el servicio, el programa necesita **estado de operación duradero**: la clave, los parámetros y la última confirmación. Guarde la clave antes de enviarla y manténgala accesible en algún lugar después de reiniciarla. El ejemplo utiliza un archivo de base de datos. Si el directorio de trabajo puede desaparecer junto con el proceso, mantenga el estado fuera de él. [Cómo funcionan las claves de idempotencia](#tool-idempotency)

En el primer ejercicio, el servicio creó incidencia `T17`. El `X` marca la respuesta perdida. Si el servicio no puede confirmar la creación durante la búsqueda, el resultado sigue siendo desconocido.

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

**Antes de empezar.** En un directorio nuevo, ejecute `python3 -c "import sqlite3; print(sqlite3.sqlite_version)"`. Un número de versión confirma que el módulo está disponible. Use un directorio separado para cada escenario para que comience con su propio diario.

La familiaridad con las tablas y transacciones SQLite ayuda con este ejemplo opcional. Guardar `recover_ticket.py` en un directorio nuevo y vacío. Una base de datos SQLite representa el registro de la aplicación, la otra el servicio del contador de recogida. La sesión maneja la solicitud `request-7` para la orden `passage / A-17`, guardando `op-42` como la clave de operación externa. En un sistema real, las solicitudes distintas obtienen claves distintas.

Este ejemplo corrige los IDs, `request-7`, `op-42` y `T17`. Ninguna de las bases de datos almacena los parámetros del pedido. `INSERT OR IGNORE` evita un inserto duplicado para una clave única, pero no comprueba si los parámetros coinciden. En un servicio, guárdelos con la clave y rechace la reutilización con diferentes parámetros.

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

1. Ejecutar `python3 recover_ticket.py send`. El script confirma tanto las transacciones como las salidas con el código ilustrativo 75 donde se pierde la respuesta. Para esta solicitud, `session.db` contiene una clave de operación y un campo de resultado vacío. El incidencia ya existe en el `service.db`.
2. Ejecute `python3 recover_ticket.py resume` en el mismo directorio. El nuevo proceso lee la clave, pide el resultado al servicio e informa “El servicio confirmó la incidencia T17”. Repita `resume`. El número incidencia sigue siendo el mismo y solo queda una incidencia.
3. Desde un directorio nuevo y vacío, comience directamente con `resume`, apuntando al mismo script. Esperar “La operación no figura en el registro”. El programa reporta solo una solicitud para la cual tiene una clave guardada. Si la clave existe pero el servicio no puede confirmar el resultado, deje la operación pendiente de reconciliación.
4. En otro directorio vacío, copie el script e inserte `raise SystemExit(75)` inmediatamente antes de `service = sqlite3.connect("service.db")` en el nivel superior. Ejecutar `send`, quitar la línea insertada, y ejecutar `resume`. Espere “La creación aún no se ha confirmado”, salida 1. El registro ya tiene la clave, pero el servicio no tiene incidencia. La clave por sí sola no puede establecer el éxito.

Una vez que tenga la confirmación, agregue “El sistema de registro devolvió T17 para op-42” al registro de recuperación Markdown en `md_protocols/`. Ahora puede darle al operador el número incidencia. Si el cliente también pide más tarde el estado actual del pedido, vuelva a buscarlo utilizando los permisos del operador. Puede haber cambiado desde que se creó la incidencia.

!!! analogy "Analogía cotidiana"
    Un registro se queda sin papel inmediatamente después del pago. El cajero todavía tiene el número de transacción, y el sistema de pago tiene el resultado. El siguiente cajero utiliza el número para verificar el pago e imprimir la confirmación. Una nota que dice "el cliente vino a pagar" explica las circunstancias, pero no establece que el pago haya tenido éxito ni que sea seguro volver a cobrar.
