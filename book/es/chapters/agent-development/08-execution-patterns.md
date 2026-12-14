# Cómo retomar el trabajo si el agente deja de estar disponible {#agent-execution}

!!! principle "Principio de ingeniería"
    La sesión puede interrumpirse justo después de un hallazgo importante. **Registra sobre la marcha la versión comprobada, el comando, el resultado real y el paso siguiente.** Quien retome la tarea podrá distinguir lo ejecutado de lo pendiente sin consultar el chat.

Para este traspaso de tareas, tome el proyecto como estaba antes de la aceptación. El directorio ya contiene `orders.py` con el error de búsqueda A-17 y `test_orders.py` con el [Las cuatro primeras pruebas](#agent-script-parity). Has reproducido el bug. Le pediste a Claude Code que arreglara la búsqueda. Mientras respondía al soporte, el cliente informó que había alcanzado su límite de uso. El último mensaje del agente fue “Verificaré la condición en `find_status`”. ¿Salvó un cambio? ¿Ha realizado las pruebas? La conversación deja abiertas ambas preguntas.

## Qué guardar mientras el agente está disponible {#agent-handoff}

**Antes de empezar.** Use una copia separada con cuatro pruebas. Mantenga la versión de cinco pruebas para los próximos capítulos. La variante de Git necesita una confirmación de línea base. Para simular dos sesiones, utilice dos terminales y entregue solo los archivos y la entrada del diario.

Para una pequeña solución, tiene sentido permanecer en la misma sesión mientras está disponible y ya tiene la evidencia que necesita. Tan pronto como el agente reproduzca el fallo, pídale que registre el comando y el resultado real en su registro de sesión Markdown en `md_protocols/`. Agregue otra entrada cuando un archivo cambie, cuando termine un control o cuando el agente llegue a una pregunta que solo usted pueda responder. Unas pocas líneas en cada uno de estos puntos le permiten recoger el trabajo después de una interrupción inesperada.

!!! result-check "Cómo verificar el resultado"
    Imagina que la sesión termina ahora. ¿Bastan los archivos y las notas guardados para repetir la última comprobación?

## Un registro en Markdown por sesión {#agent-work-journal}

!!! principle "Principio de ingeniería"
    En un registro se puede confundir una intención con un resultado. **Separa las observaciones de los pasos pendientes.** Así queda claro qué hipótesis falta por comprobar.

Esto es lo que encuentras en `md_protocols/20261210T101500Z-order-status-claude.md` después de la interrupción. Los nombres de archivo, las horas y las revisiones en estos ejemplos son ilustrativos. Busque `order-status` en los nombres de archivo para encontrar todos los registros de esta tarea. [Convenciones de directorios y nombres](#agent-project-records)

```markdown
# Estado del pedido en la tienda seleccionada

Requisitos: [especificación de búsqueda](../md_specs/order-status.md).
Copia de trabajo: rama order-status, commit inicial 7a2c19b.
Datos de ejemplo y comando en orders.py, cuatro pruebas en test_orders.py.

## 10:15 · Claude Code · Fallo reproducido
python3 orders.py --store passage --number A-17 → «Listo para recoger», salida 0.
El registro de Passage indica «Enviado».
python3 orders.py --store depot --number A-17 → «Listo para recoger», salida 0, como se esperaba.
Siguiente paso: comprobar si find_status compara la tienda al seleccionar la fila.
```

!!! result-check "Cómo verificar el resultado"
    Entrega a otra persona la copia de trabajo y solo el registro. ¿Puede identificar el último resultado confirmado y la pregunta que sigue abierta?

## Cómo retomar el trabajo {#agent-resume-journal}

!!! principle "Principio de ingeniería"
    Tras una interrupción puede haber cambios guardados y un proceso que aún escribe archivos. **Antes del relevo, confirma que la escritura ha terminado y contrasta los archivos actuales con el registro.** Así evitas cambios incompatibles y corregir dos veces el mismo defecto.

Si tu asignación se renueva pronto y la corrección puede esperar, puedes volver a la misma sesión. Si la corrección vence hoy, elija un cliente disponible aprobado para el código del proyecto. Durante el mantenimiento del proveedor, verifique qué servicio utiliza la alternativa. Una interfaz diferente puede seguir dependiendo del mismo servicio no disponible o de la misma cuenta con una cuota agotada.

Supongamos que Codex está disponible para usted. Si el agente anterior todavía tiene un comando ejecutándose, déjelo terminar o detenerlo antes de entregar el acceso de escritura. Abra el mismo directorio de trabajo. Si la nueva sesión se ejecuta en otro lugar, también necesita los cambios locales, incluidos los nuevos archivos y el registro en sí. Un nombre de rama solo le da solo lo que está en el repositorio al que puede llegar. Si el directorio original no está disponible, comience desde la última copia a la que pueda acceder y establezca qué funciona allí.

Si el cliente es nuevo en el proyecto, comience con la [Orientación del proyecto prompt](#agent-session-warmup). Luego, dale la asignación para la tarea interrumpida:

> Leer `md_protocols/20261210T101500Z-order-status-claude.md`. Inspeccione `git status --short --branch`, `git rev-parse --short HEAD` y `git diff HEAD -- orders.py`. Deje los archivos como están por ahora. Ejecute ambos comandos de búsqueda desde el registro y responda en el chat con una breve lista Markdown de los estados reales y cualquier cosa que aún necesite reparación.

**Si comenzó en un directorio vacío sin Git**, reemplace los comandos Git con una solicitud para comparar `find_status` con el [Listado original](#agent-order-example). Compruebe si compara tanto la tienda como el número. Ejecutar las mismas dos búsquedas. Registre la ruta de acceso a la copia de trabajo en lugar de la sucursal y confirme.

Supongamos que la diferencia ya contiene la comparación de almacenamiento y ambos comandos devuelven ahora los estados esperados. El primer agente guardó la solución. Pídale al nuevo agente que ejecute las pruebas y registre el resultado en su propio registro de sesión Markdown en `md_protocols/20261210T110000Z-order-status-codex.md`. Si Passage todavía obtiene el estado de la otra tienda, pídele que continúe desde el fallo que acaba de reproducir. En el primer caso, la siguiente entrada sería:

```markdown
# 11:00 UTC · Codex · Verificación del cambio de la sesión interrumpida
[Requisitos](../md_specs/order-status.md) · [Sesión anterior](20261210T101500Z-order-status-claude.md)
Rama order-status, HEAD 7a2c19b. El archivo local orders.py ya compara la tienda.
Repetí ambos comandos de las 10:15. Passage → «Enviado», Depot → «Listo para recoger», ambos con salida 0.
python3 -m unittest -v test_orders — cuatro pruebas superadas. Listo para revisión.
```

!!! result-check "Cómo verificar el resultado"
    Repite la última comprobación que sea seguro ejecutar de nuevo. Si el resultado difiere del registro, compara primero versiones, cambios locales y entradas.


Puede repetir con seguridad una búsqueda de pedidos. Si la sesión se cayó después de enviar una solicitud a **Crear una incidencia**, primero averigua si el servicio la aceptó. [Recuperación después de una respuesta perdida](#agent-recovery) · [Entregar un cambio más grande en varias sesiones](#agent-multi-session)
