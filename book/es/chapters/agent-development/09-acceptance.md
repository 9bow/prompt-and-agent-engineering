# Cómo verificar un cambio desde el punto de vista del usuario {#agent-acceptance}

!!! principle "Principio de ingeniería"
    Las pruebas pasan. ¿Puede el usuario completar la tarea? **Recorre el flujo real del usuario con sus permisos y un resultado conocido de antemano.** Una llamada interna puede pasar por alto errores en la entrada, la selección de datos o la presentación.

**Antes de empezar.** Copie `orders.py` y [test_orders.py](#agent-script-parity) en una carpeta separada. Empieza con `python3 -m unittest -v test_orders`. Las cuatro pruebas deben pasar. En el diff, reemplace la línea marcada `-` por la marcada `+`. Terminar con la implementación de trabajo y mantener las cinco pruebas.

Su agente informa que pasan cuatro pruebas automatizadas. El soporte quiere saber si la solución puede enviarse. Vuelva a la incidencia. El cliente dio el número A-17 y el operador seleccionó Passage. ¿Qué estado verá el operador en la versión que está a punto de lanzar?

## Lo que ve el operador {#agent-order-criteria}

Utilice la [servicio de orden](#agent-order-example) corregida. El operador ha seleccionado una tienda a la que puede acceder. Antes de ejecutar las comprobaciones, anote las respuestas esperadas de los registros del pedido. Ahora ejecute los comandos en el directorio que contiene `orders.py` y compare cada resultado con la tabla.

| Comando | Mensaje mostrado al operador | Código de salida |
| --- | --- | ---: |
| `python3 orders.py --store depot --number ' a-17 '` | Listo para recoger | 0 |
| `python3 orders.py --store passage --number A-17` | Enviado | 0 |
| `python3 orders.py --store depot --number b-04` | En preparación | 0 |
| `python3 orders.py --store passage --number B-04` | Pedido no encontrado | 1 |

Lee las últimas dos filas juntas. El primero confirma que B-04 existe en Depot y que los espacios en el número almacenado no impidieron una coincidencia. “Pedido no encontrado” en Passage ahora prueba el límite entre las tiendas. Si B-04 estuviera ausente de los datos por completo, la misma respuesta le diría muy poco sobre ese límite.

!!! result-check "Cómo verificar el resultado"
    Prueba un caso habitual y otro que deba quedar sin resultado. Contrasta la respuesta visible y la señal de éxito o fallo con los requisitos.

## Evidencias para la aceptación {#agent-acceptance-evidence}

!!! principle "Principio de ingeniería"
    Una lectura puede devolver la respuesta correcta y alterar los datos. **Guarda una copia independiente del estado antes de la llamada y compárala con el estado posterior.** La respuesta y el número de registros pueden ocultar un cambio en un solo campo.

Guardar un registro de aceptación Markdown, por ejemplo `md_protocols/20261210T111000Z-order-status-acceptance.md`. Para cada comando, registre la revisión del programa, la entrada, la salida esperada y real, y el código de salida. También puede presentar los cuatro escenarios como un [funcionamiento automatizado](#agent-script-parity). El [especificación](#agent-spec-example) hace otra promesa: ver un estado conserva los datos del pedido. Un programa podría imprimir la respuesta correcta mientras cambia un registro diferente. Además, cada invocación CLI en nuestro prototipo comienza con una nueva lista.

Guarde este fragmento como `check_readonly.py` junto a `orders.py` y ejecute `python3 check_readonly.py`. La búsqueda y la comparación de datos ahora se ejecutan en el mismo proceso. Una instantánea tomada antes de la llamada le permite detectar un cambio incluso cuando la respuesta es correcta.

```python
from copy import deepcopy
from orders import ORDERS, find_status

before = deepcopy(ORDERS)
for store, number, expected in [
    ("passage", "A-17", "Enviado"),
    ("passage", "B-04", None),
]:
    actual = find_status(ORDERS, store, number)
    if actual != expected:
        raise AssertionError((store, number, expected, actual))
    if ORDERS != before:
        raise AssertionError("Order records changed during lookup")
print("Order records were preserved after both a hit and a miss")
```

Repita con `python3 -O check_readonly.py`. Bajo optimización [Python elimina las declaraciones `assert`](https://docs.python.org/3/using/cmdline.html#cmdoption-O), incluyendo llamadas dentro de ellos. Aquí la búsqueda se ejecuta en su propia línea, y las condiciones `if` comprueban tanto el resultado como los registros en cualquier modo.

Ha revisado cuatro solicitudes a través de la CLI y ha verificado que dos llamadas a la función conservan los registros. Si la versión también incluye un formulario web, ábralo en un entorno de prueba utilizando una cuenta de operador. Seleccione Passage, escriba A-17, inspeccione el código de la tienda que se envió y lea el estado **en la pantalla**. El prototipo local cubre la búsqueda y la línea de comandos. El formulario y los permisos de usuario necesitan su propio escenario.

!!! result-check "Cómo verificar el resultado"
    En una copia de prueba, modifica un campo entre la captura y la comparación sin alterar el número de registros. Comprueba que se detecta la diferencia.

## Cómo poner a prueba las propias comprobaciones de aceptación {#agent-independent-verification}

!!! principle "Principio de ingeniería"
    La prueba y el programa pueden cometer el mismo error. **Obtén el resultado esperado del requisito y de los datos originales sin usar el código que se comprueba.** Así un fallo de implementación deja intacta la referencia.

Un operador en Passage copia un número de pedido de un recibo. El campo de búsqueda contiene `' a-17 '` (las comillas marcan los límites). El orden existe. El [Especificación de búsqueda](#agent-spec-example) exige las mismas reglas de comparación en ambas tiendas. ¿Podrían nuestros controles atrapar un error en esta combinación en particular?

En un directorio separado, coloque los [orders.py](#agent-order-example), [test_orders.py con cuatro pruebas](#agent-script-parity) y [check_readonly.py](#agent-acceptance-evidence) en funcionamiento. Encuentra `key = number_key(number)` **dentro de `find_status`**. Para este experimento, reemplace solo esa línea:

```diff
-    key = number_key(number)
+    key = number_key(number) if store == "depot" else number.casefold()
```

En Passage, la búsqueda alterada ahora mantiene los espacios circundantes que el operador ingresó. Predecir el resultado de cada comando antes de ejecutarlo.

| Comando | Versión de trabajo | Versión con la línea alterada |
| --- | --- | --- |
| `python3 -m unittest -v test_orders` | Cuatro pruebas pasan | Las mismas cuatro pruebas pasan |
| `python3 check_readonly.py` | Registros preservados | Registros preservados |
| `python3 orders.py --store passage --number ' a-17 '` | “Enviado”, salida 0 | “Pedido no encontrado”, salida 1 |

Las pruebas existentes ingresan un número con espacios solo en Depot. En Passage usan un número sin espacios. La comprobación de solo lectura pregunta si los registros han cambiado. Registre ambas versiones, la entrada y los resultados en el registro de aceptación Markdown en `md_protocols/`.

**¿De dónde debería obtener el resultado esperado la quinta prueba?** Supongamos que la prueba deriva el código de salida esperado del mismo `find_status` roto. La función devuelve `None`, por lo que la prueba espera el código de salida 1. Compare dos comprobaciones para `passage / " a-17 "`.

```{.text .ascii-diagram role="img" aria-label="La consulta con espacios falla. Una prueba que calcula el resultado esperado con la misma función pasa. La especificación y el registro exigen Enviado y código 0, por lo que la prueba independiente detecta el fallo."}
passage / " a-17 "  -->  Pedido no encontrado, salida 1
  |
  +--> Resultado esperado obtenido del mismo find_status
  |    Pedido no encontrado, salida 1 --> la prueba no detecta el fallo
  |
  +--> Resultado esperado según la especificación y la ficha de A-17
       Enviado, salida 0        --> la prueba detecta el fallo
```

La especificación dice ignorar los espacios circundantes. El registro Passage para A-17 dice “Enviado”. Compruebe tanto el texto como el código de salida 0.

### Una quinta prueba para Passage {#agent-regression-suite}

Agregue este método al final de la clase `OrderLookupTests` en el [Archivo original de cuatro pruebas](#agent-script-parity). Mantenga la línea alterada en `orders.py` para la primera ejecución.

```python
    def test_spaces_in_passage_input(self):
        self.check_lookup("passage", " a-17 ", "Enviado", 0)
```

Ejecutar `python3 -m unittest -v test_orders`. Solo falla la nueva prueba: el comando de búsqueda salió con el código 1 en lugar de 0. Restaurar `key = number_key(number)` y ejecutar la suite de nuevo. Los cinco ya pasaron. Copie el `test_orders.py` actualizado del experimento en su proyecto junto con el `orders.py` en funcionamiento y vuelva a ejecutar las pruebas allí. Utilice esta suite para comprobar los cambios posteriores.

!!! result-check "Cómo verificar el resultado"
    Comprueba que la prueba falla por la infracción de la regla y pasa tras la corrección. Un fallo de preparación del entorno no demuestra que la prueba detecte el defecto.

### ¿Quién verifica al verificador? {#agent-verifier-audit}

!!! principle "Principio de ingeniería"
    Una prueba demasiado estricta puede rechazar una solución válida. **Verifica el comportamiento acordado y deja margen para distintas implementaciones válidas.** Así el algoritmo interno puede cambiar sin alterar los criterios de aceptación.

Dale al implementador la especificación y las pruebas regulares. Antes de la aceptación, seleccione una entrada adicional y elabore la respuesta esperada de los registros de origen. Puede delegar esto a un agente en una sesión separada. Verifique la expectativa contra el acuerdo del operador.

Utilice una copia de trabajo limpia para probar **la versión que pretendes lanzar**. El verificador suministra entradas y lee el código de salida y salida. Mantenga las referencias y el informe bajo su control. El programa que se está probando puede escribir en su propio directorio de trabajo.

Si un agente propone una respuesta esperada diferente, verifique con el propietario del requisito si la regla ha cambiado.

| Cómo puede fallar el control | Cómo atraparlo antes de su lanzamiento |
| --- | --- |
| Acepta un programa con un defecto conocido | Ejecutar ambas versiones del experimento. La consulta de control debe distinguirlos. |
| Rechaza un programa correcto | Suponga que la búsqueda construye un índice por tienda y número por adelantado. Si la especificación promete el estado correcto, tanto un índice como una exploración de fila deben pasar. Requerir un recuento de llamadas interno particular necesita una justificación separada. |

Un caso adicional válido se deriva de un acuerdo con el usuario. Si la especificación no dice nada sobre scripts internos, una prueba oculta con una nueva regla de script impone un requisito después del hecho. Un caso perdido tampoco te dice nada sobre la intención del desarrollador. *Hacking de recompensas* significa obtener una puntuación alta aprovechando el mecanismo de evaluación mientras que el objetivo subyacente permanece insatisfecho. Una brecha entre los resultados públicos y los resultados retenidos es una razón para investigar.

!!! analogy "Analogía cotidiana"
    Después de una reparación de maleta, alguien levanta la caja vacía por su mango, luego rueda la caja cargada sobre sus ruedas. Ambos controles pasan, sin embargo, el mango se desprende cuando levantan la caja cargada. Un cliente espera razonablemente levantarlo con sus pertenencias dentro. Esa combinación pertenece al control. El color de los tornillos no influye en la resistencia del mango.

Anexar la revisión y el resultado real al registro de aceptación en `md_protocols/` y dar soporte a un breve resumen. La misma nota corta te ayudará si necesitas abrir una sesión nueva. [Qué mantener en contexto](#agent-context) · [Cómo registrar resultados verificados](#agent-work-journal)

!!! result-check "Cómo verificar el resultado"
    Considera otra implementación con el mismo comportamiento. Si la prueba la rechaza, identifica el requisito incumplido o elimina la restricción innecesaria.
