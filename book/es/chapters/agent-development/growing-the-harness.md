# De los scripts temporales del agente al harness del proyecto {#agent-harness-growth}

Al investigar A-17, un agente escribió un script para comparar las dos tiendas y volvió a ejecutarlo después de la corrección. Una semana después, otro agente investiga B-04 y escribe casi el mismo código. ¿Cómo conseguir que al siguiente agente le baste con indicar los nuevos datos de entrada y el resultado esperado?

El [entorno de trabajo del agente (harness)](#agent-harness) incluye reglas, herramientas y permisos. Empieza por las comprobaciones. Extrae una operación común para ejecutar la consulta y comparar los resultados. Mantén las entradas y las expectativas en cada escenario.

```{.text .ascii-diagram role="img" aria-label="Dos scripts comparten la ejecución y verificación de consultas. En Passage, A-17 debe dar Enviado y código 0. B-04 debe dar Pedido no encontrado y código 1."}
Script de A-17                  Script de B-04
      |                                |
      +---------------+----------------+
                      v
              check_lookup(...)
          ejecutar y comprobar el resultado
                      |
            Escenarios de Passage
             /               \
  A-17: Enviado          B-04: Pedido no encontrado
  salida 0               salida 1
```

Al agregar operaciones a las órdenes iniciales, cambiar de almacén y verificar la tarjeta de pedido, el agente puede combinarlas en nuevos escenarios. Juntos forman un **Marco específico de la aplicación**.

## Qué conservar después de resolver una tarea {#agent-harness-reuse}

1. **Revisa los scripts temporales.** Para cada uno, identifique la pregunta que el agente estaba tratando de responder, los datos que preparó, el comando que ejecutó y cómo verificó el resultado. El volcado de cada campo ayudó al agente a entender un formato una vez. La comparación de dos tiendas será útil cada vez que cambie la búsqueda.
2. **Extraer operaciones compartidas.** En el [cuatro pruebas](#agent-script-parity), `check_lookup` ya ejecuta el programa y comprueba el resultado. El caso B-04 en Passage toma sólo una llamada a `self.check_lookup("passage", "B-04", "Pedido no encontrado", 1)`. El autor del escenario establece la expectativa de los registros conocidos. Usando la función bajo prueba, `find_status`, para calcularla podría poner el mismo error en ambos lados de la comparación.
3. **Compara los controles antiguos y los nuevos** [en versiones de trabajo y rotas](#agent-script-inventory). Mantenga el escenario útil con el código. En `AGENTS.md`, documente dónde encontrar escenarios, cómo ejecutar uno y cuándo ejecutar la suite.

**Pruébalo en una sesión nueva.** Necesitas Python 3 y el directorio con copias de trabajo de `orders.py` y `test_orders.py` del capítulo anterior. Pídale al agente que encuentre y reproduzca el control Passage A-17 sin escribir otro script. Aquí, los nombres de las pruebas sirven como el catálogo. Ejecute los comandos en orden.

```sh
python3 -c "import unittest, test_orders as t; print(unittest.defaultTestLoader.getTestCaseNames(t.OrderLookupTests))"
python3 -m unittest -q test_orders.OrderLookupTests.test_same_number_in_passage
python3 -m unittest -q test_orders
```

El primer comando muestra cuatro nombres sin ejecutar las pruebas. El segundo corre una prueba y el tercero corre los cuatro. En una copia de `orders.py`, elimine `order_store == store and ` de la condición de búsqueda. Repita los dos últimos comandos. La única prueba obtiene "Listo para recoger" en lugar de "Enviado". La suite tiene dos fallas porque la búsqueda también encuentra B-04 en la tienda equivocada. Restaurar la versión de trabajo.

## Harness de API, harness de UI y otras formas de probar una aplicación {#agent-harness-interfaces}

Imagine que la tienda agrega una interfaz web y un trabajo de notificación en segundo plano. Este es un ejercicio de diseño. El directorio exercise contiene solo la aplicación de línea de comandos.

| Dónde comprobar | Qué hace el harness y qué verificar para el A-17 |
| --- | --- |
| Línea de comandos (CLI) | Ejecuta el programa con argumentos y lee su resultado. Para `passage`, espere “Enviado” y salga con el código 0. |
| Servicio (API harness) | Configura los registros de prueba y solicita el pedido como operador. Compruebe la respuesta para `store=passage` y `status=shipped`. HTTP 200 solo es insuficiente. |
| Pantalla (UI harness) | Encuentra los controles por identificadores estables, escribe el número y hace clic en el botón. Después de cambiar de Depot a Passage, espere a que la tarjeta A-17 muestre “Enviado”. Establezca un tiempo de espera. |
| Trabajo de fondo | Envía un evento y utiliza su ID para encontrar la notificación en una bandeja de entrada de prueba. Verifique que el destinatario sea el cliente de Passage. |

**Combinando controles API y UI.** Un agente puede comenzar con dos scripts temporales. Uno crea las órdenes a través de la API. El otro abre la página y repite las acciones del operador. Extraiga la configuración del primer script y las acciones del formulario y las comprobaciones de la tarjeta del segundo. El escenario del conmutador de tienda ahora cabe en cinco líneas de pseudocódigo.

```text
api.seed_orders(two_stores)
ui.lookup("depot", "A-17")
ui.expect_card("depot", "A-17", "Listo para recoger")
ui.lookup("passage", "A-17")
ui.expect_card("passage", "A-17", "Enviado")
```

Supongamos que el estado anterior permanece en la pantalla después del interruptor. Guarde una captura de pantalla, la solicitud del navegador y la respuesta del servidor para ese paso, omitiendo secretos. Encuentra el primer desajuste en la ruta desde el formulario a la tarjeta.

```{.text .ascii-diagram role="img" aria-label="El harness de API prepara los datos. El de UI cambia de tienda y consulta A-17. Comprueba en orden la solicitud, la respuesta de la API y la ficha visible."}
Harness de API: cargar los dos pedidos A-17
  |
  v
Harness de UI: cambiar de Depot a Passage y buscar A-17
  |
  v
¿Se envía store=passage?      -- no --> revisar el formulario
  | sí
  v
¿API con status=shipped?      -- no --> revisar los datos y la API
  | sí
  v
¿La ficha indica Enviado?     -- no --> revisar la actualización de la UI
```

Si el navegador envió `depot`, es posible que el servidor haya respondido correctamente a la solicitud incorrecta. Una llamada API directa en lugar del clic perdería tanto ese error como la falta de actualización de la tarjeta.

En este ejemplo, mantenga las solicitudes en `checks/api.py`, forme acciones en `checks/ui.py` y el escenario en `checks/cases/switch_store.py`. Si un cuadro de búsqueda reemplaza la lista de almacenamiento, actualice el paso de selección en `ui.lookup`.

**Extendiendo el harness.** Primero busque un escenario existente. Si falta, intente combinar las operaciones disponibles. Para B-04, simplemente cambie las entradas y las expectativas. Para comprobar una exportación de pedidos, el agente puede tener que escribir un script para descargar el archivo. Cuando la exportación de retornos necesite el mismo paso, extraiga una acción de descarga compartida. Cada escenario mantiene sus propias comprobaciones sobre el contenido del archivo.

**A medida que la suite crece**, dan a cada escenario una entrada de catálogo con su nombre, propósito, rol, datos y dependencias. El agente puede navegar sin iniciar sesión. Un corredor compartido verifica los requisitos previos, aísla los datos de cada carrera y registra los resultados de los pasos. Si falta la cuenta del operador de prueba, marque el escenario como bloqueado. La búsqueda aún no está verificada. Después de cada ejecución, incluso una fallida, use el IDs grabado para limpiar solo los registros que se ejecutan creados.

## Cómo saber si el harness ahorra tokens {#agent-harness-cost}

Llamar a un comando existente puede guardar los tokens que el agente gastaría escribiendo un script. Un resultado conciso con un enlace a los detalles también puede reducir la entrada del modelo. Por ejemplo, un interruptor de tienda fallido podría producir este resumen.

```text
FAIL switch_store   passage / A-17
API=shipped
UI="Listo para recoger"
expected="Enviado"
logs/42/passage/
```

Al depurar, abra la evidencia de Passage y vuelva a ejecutar solo el interruptor de tienda en datos frescos. Ejecute la suite completa requerida antes de la aceptación. Un breve resumen ahorra poco si el agente todavía carga cada registro en contexto.

Comparar [las mismas tareas en sesiones nuevas](#agent-workflow-eval). Sume los tokens de entrada y salida en todas las llamadas a través de la aceptación, incluidos los reintentos y los resultados de la herramienta enviados al modelo. Compruebe que la suite aún detecta defectos conocidos.

Supongamos que la construcción de las operaciones compartidas tomó tokens 2,400. Cada tarea tomó tokens 1,400 con un script único y toma 600 con el escenario reutilizable. Los totales se igualan después de tres tareas. Para cuatro tareas, los scripts únicos usan 4 × 1,400 = 5,600 tokens. El escenario reutilizable toma 2,400 + 4 × 600 = 4,800 incluyendo la configuración, un ahorro de 800 tokens. Son cifras ilustrativas. Para su proyecto, incluya mantenimiento en el [total](#agent-context-cost), como actualizar las acciones cuando cambia un formulario.

Ahora [Compruebe si cuatro pruebas son suficientes para la aceptación.](#agent-acceptance).
