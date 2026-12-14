# De los scripts temporales del agente al harness del proyecto {#agent-harness-growth}

!!! principle "Principio de ingeniería"
    En otra sesión el agente vuelve a escribir casi el mismo script. **Extrae las operaciones repetidas en comandos comunes e indica dónde encontrar los escenarios existentes.** El agente podrá combinar acciones conocidas y dedicar menos tiempo a preparar la siguiente prueba.

Un agente escribió un script para comparar dos tiendas con A-17. Una semana después hay que investigar B-04. ¿Qué debería encontrar el siguiente agente para que le baste con indicar las entradas y el resultado esperado?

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

Si a la búsqueda añades acciones para preparar pedidos de prueba, cambiar de tienda y comprobar la tarjeta de un pedido, el agente podrá combinarlas en nuevos escenarios. Juntas forman un **framework específico del proyecto**.

!!! analogy "Analogía cotidiana"
    Un carpintero marca el primer estante con una regla. Para los siguientes prepara una plantilla con agujeros y anota para qué soportes sirve. Otro carpintero puede usarla sin repetir los cálculos. La altura de cada estante se sigue comprobando con su propio plano.

## Qué conservar después de resolver una tarea {#agent-harness-reuse}

1. **Revisa los scripts temporales.** Anota el objetivo de cada uno, los datos iniciales, los comandos y la forma de comprobar el resultado. Mostrar todos los campos sirvió una vez para entender el formato. Comparar dos tiendas será útil cada vez que cambie la búsqueda.
2. **Extrae las operaciones comunes.** En las [cuatro pruebas](#agent-script-parity), `check_lookup` ya ejecuta el programa y comprueba el resultado. Para buscar B-04 en Passage basta con llamar a `self.check_lookup("passage", "B-04", "Pedido no encontrado", 1)`. Quien diseña el escenario fija el resultado esperado a partir de los datos conocidos. Si lo calcula con la propia función `find_status` que se está probando, el mismo error podría aparecer en ambos lados de la comparación.
3. **Compara las comprobaciones antiguas y las nuevas** [en la versión correcta y en la defectuosa](#agent-script-inventory). Guarda el escenario útil junto al código. En `AGENTS.md`, indica dónde encontrar los escenarios, cómo ejecutar uno y cuándo ejecutar el conjunto completo.

**Pruébalo en una sesión nueva.** Necesitas Python 3 y el directorio con las versiones correctas de `orders.py` y `test_orders.py` del capítulo anterior. Pide al agente que localice y repita la prueba de A-17 en Passage sin escribir otro script. Los nombres de las pruebas sirven de catálogo. Ejecuta los comandos en orden.

```sh
python3 -c "import unittest, test_orders as t; print(unittest.defaultTestLoader.getTestCaseNames(t.OrderLookupTests))"
python3 -m unittest -q test_orders.OrderLookupTests.test_same_number_in_passage
python3 -m unittest -q test_orders
```

El primer comando muestra cuatro nombres sin ejecutar las pruebas. El segundo ejecuta una prueba y el tercero, las cuatro. En una copia de `orders.py`, quita `order_store == store and ` de la condición de búsqueda. Repite los dos últimos comandos. La prueba individual obtiene «Listo para recoger» en lugar de «Enviado». En el conjunto completo fallan dos pruebas porque la búsqueda también devuelve el pedido B-04 de la otra tienda. Restaura la versión correcta.

!!! result-check "Cómo verificar el resultado"
    Da otros datos de entrada a un agente en una sesión nueva. Comprueba si encuentra y reutiliza un escenario adecuado sin crear otro mecanismo de ejecución.

## Harness de API, harness de UI y otras formas de probar una aplicación {#agent-harness-interfaces}

!!! principle "Principio de ingeniería"
    El servicio devuelve el dato correcto, pero el usuario ve un valor anterior. **Verifica cada requisito donde se observa su resultado.** La respuesta de la API permite comprobar los datos devueltos para esa petición. Para verificar la pantalla o la entrega de una notificación hay que seguir la misma petición hasta el final.

Imagina que la tienda añade una interfaz web y el envío de notificaciones en segundo plano. Estos escenarios se analizan sobre el papel. El ejemplo ejecutable solo incluye la aplicación de línea de comandos.

| Dónde comprobar | Qué hace el harness y qué verificar para el A-17 |
| --- | --- |
| Línea de comandos (CLI) | Ejecuta el programa con argumentos y lee su salida. Para `passage`, comprueba que muestra «Enviado» y termina con el código 0. |
| Servicio (API harness) | Prepara los datos de prueba y consulta el pedido A-17 de Passage con los permisos del operador. Comprueba que la respuesta contiene `store=passage` y `status=shipped`. Un HTTP 200 por sí solo no basta. |
| Pantalla (UI harness) | Localiza los controles mediante identificadores estables, introduce el número de pedido y pulsa el botón. Tras cambiar de Depot a Passage, espera a que la tarjeta de A-17 muestre «Enviado». Fija un tiempo máximo de espera. |
| Tarea en segundo plano | Envía un evento y usa su ID para localizar la notificación en el buzón de prueba. Comprueba que el destinatario sea el comprador de Passage. |

**Cómo combinar las comprobaciones de API e interfaz.** El agente pudo empezar con dos scripts temporales. Uno creaba pedidos mediante la API y el otro abría la página y repetía las acciones del operador. Extrae del primero la preparación de los datos y del segundo las acciones del formulario y la comprobación de la tarjeta. El escenario de cambio de tienda cabe así en cinco líneas de pseudocódigo.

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

Guarda las peticiones en `checks/api.py`, las acciones del formulario en `checks/ui.py` y el escenario en `checks/cases/switch_store.py`. Si un campo de búsqueda sustituye a la lista de tiendas, actualiza el paso de selección en `ui.lookup`.

**Cómo ampliar el harness.** Busca primero un escenario existente. Si falta, intenta combinar las acciones disponibles. Para B-04 basta con cambiar la entrada y el resultado esperado. Para comprobar la exportación de pedidos, el agente quizá tenga que escribir un script que descargue el archivo. Cuando la exportación de devoluciones necesite el mismo paso, extrae la descarga como acción común. Cada escenario conserva sus propias comprobaciones del contenido.

**Cuando aumente el número de escenarios**, crea un catálogo con el nombre, el objetivo, el rol, los datos y las dependencias de cada uno. Así el agente podrá elegir una prueba sin entrar en la aplicación. Un comando común comprueba el entorno, aísla los datos de cada ejecución y registra los resultados de cada paso. Si falta la cuenta de prueba del operador, marca el escenario como bloqueado. La búsqueda sigue sin verificar. Tras cada ejecución, incluso si falla, usa los identificadores guardados para eliminar solo los registros que esa ejecución haya creado.

!!! result-check "Cómo verificar el resultado"
    Al cambiar de tienda, compara la tienda y el número de pedido de la petición con la selección del operador. Para A-17 en `passage`, el estado `shipped` de la respuesta de la API debe aparecer como «Enviado» en pantalla. Para verificar una notificación, busca el mensaje por el ID del evento y comprueba el destinatario.

## Cómo saber si el harness ahorra tokens {#agent-harness-cost}

!!! principle "Principio de ingeniería"
    Un comando reutilizable puede ahorrar tokens en cada ejecución. **Incluye la preparación y el mantenimiento del harness en el coste de todas las ejecuciones.** La reutilización compensa cuando el ahorro cubre esos costes y se mantiene la calidad de las pruebas.

Usar un comando existente puede ahorrar los tokens que el agente gastaría en escribir un script. Un resultado breve con un enlace a los detalles también puede reducir la entrada del modelo. Si falla el cambio de tienda, el agente podría ver este resumen.

```text
FAIL switch_store   passage / A-17
API=shipped
UI="Listo para recoger"
expected="Enviado"
logs/42/passage/
```

Al depurar, revisa los datos de diagnóstico de Passage y repite solo el escenario de cambio de tienda con datos nuevos. Antes de la aceptación, ejecuta todas las pruebas necesarias. Si el agente carga de todos modos cada registro en el contexto, el resumen ahorrará poco.

Compara [las mismas tareas en sesiones nuevas](#agent-workflow-eval). Suma los tokens de entrada y salida de todas las llamadas hasta que se acepte el resultado o se deje de trabajar en la tarea. Incluye los reintentos y los resultados de las herramientas enviados al modelo.

Supón que crear las acciones comunes costó 2 400 tokens. Cada tarea consume 1 400 tokens con un script de un solo uso y 600 con el escenario reutilizable. Tras tres tareas, los costes se igualan. Para cuatro tareas, los scripts de un solo uso consumen 4 × 1 400 = 5 600 tokens. Con el escenario reutilizable, incluida la preparación, se consumen 2 400 + 4 × 600 = 4 800 tokens. El ahorro es de 800 tokens. Son cifras ilustrativas. En tu proyecto incluye en el [consumo total](#agent-context-cost) el mantenimiento, por ejemplo, la actualización de las acciones cuando cambie el formulario.

!!! result-check "Cómo verificar el resultado"
    Usa las mismas tareas para ambos métodos. Compara la tasa de aceptación y el consumo total de tokens de todos los intentos, incluidos los fallidos. Cuenta una sola vez la preparación y el mantenimiento del harness. Confirma que las pruebas siguen detectando los defectos conocidos.

Ahora [Compruebe si cuatro pruebas son suficientes para la aceptación.](#agent-acceptance).
