# Cómo automatizar las comprobaciones de un programa de línea de comandos {#agent-script-workshop}

!!! principle "Principio de ingeniería"
    En el ejercicio de búsqueda de pedidos, después de cada cambio hay que ejecutar `orders.py` para dos tiendas y contrastar los estados que muestra con los que figuran en los registros. **Agrupa los pasos repetidos en una función común. Para cada caso, especifica por separado la tienda, el número de pedido, el mensaje esperado y el código de salida.** Así puedes añadir un caso sin copiar la prueba completa.

**Para este ejercicio**, abre una terminal y entra en el directorio que contiene la versión corregida de `orders.py`. Python 3 ya incluye el módulo `unittest`. Solo necesitas un intérprete de comandos como `sh` para [comparar las pruebas con los scripts anteriores](#agent-script-inventory).

Convertiremos el proceso de verificación manual del A-17 en un conjunto de pruebas que pueden realizarse en dos tiendas separadas. Todo el grupo puede ser gestionado por un único equipo, desde el punto de partida del proyecto.

## Cuatro pruebas de búsqueda de pedidos en un archivo {#agent-script-parity}

Guarda el ejemplo a continuación como `test_orders.py` junto a la copia de trabajo de [orders.py](#agent-order-example). Ejecuta `python3 -m unittest -v test_orders` desde ese directorio. Cada prueba ejecuta el mismo comando que usaría un operador. Las cuatro llaman a `check_lookup` con un código de tienda, número de pedido, mensaje esperado y código de salida esperado. Por ejemplo, cuando falta el pedido, esperamos que `orders.py` salga con el código 1. Si lo hace e imprime "Pedido no encontrado", la prueba pasa.

```python
from pathlib import Path
import subprocess
import sys
import unittest

APP = Path(__file__).with_name("orders.py")


class OrderLookupTests(unittest.TestCase):
    def check_lookup(self, store, number, expected_status, expected_code):
        result = subprocess.run(
            [sys.executable, str(APP), "--store", store, "--number", number],
            capture_output=True, text=True,
        )
        self.assertEqual(result.returncode, expected_code, result.stderr)
        self.assertEqual(result.stdout.rstrip("\n"), expected_status)

    def test_depot(self):
        self.check_lookup("depot", " a-17 ", "Listo para recoger", 0)

    def test_same_number_in_passage(self):
        self.check_lookup("passage", "A-17", "Enviado", 0)

    def test_spaces_in_source(self):
        self.check_lookup("depot", "b-04", "En preparación", 0)

    def test_missing_in_selected_store(self):
        self.check_lookup("passage", "B-04", "Pedido no encontrado", 1)
```

!!! analogy "Analogía cotidiana"
    Supongamos que la cerradura del hotel ha sido reemplazada. La llave abre la puerta. Esta prueba seguirá funcionando, incluso con una cerradura que permite el acceso de todos. También se necesita una llave proveniente de la habitación vecina. La puerta debe permanecer cerrada. La misma función se cumple al buscar un pedido en la tienda que no existe allí.

Si la búsqueda solo tiene en cuenta el número de pedido, las dos pruebas de Passage revelarán el mismo fallo de dos maneras distintas. Fíjate en el orden de las dos aserciones de `check_lookup`.

- Para el producto A-17 en Passage, ambas versiones logran obtener un pedido, independientemente de si se realiza la comprobación en la tienda o no. El código de salida 0 satisface la primera afirmación. La segunda versión detecta el error, ya que el programa imprime «Listo para recoger» en lugar de «Enviado».
- Para B-04, el resultado esperado es «Pedido no encontrado» y el código 1. Si la búsqueda encuentra un pedido proveniente de Depot con el código 0, entonces la prueba se detendrá después de solo una comparación. No llegará muy lejos antes de que sea necesario comparar el texto en sí.

**Abre un nuevo diálogo con el agente, sin tener ningún historial de desarrollo de pruebas.** Se requiere Python 3, además de un directorio que contenga los archivos `orders.py` y `test_orders.py` correspondientes a este capítulo. Pídele al agente que encuentre la prueba A-17 en el Passage y que la reproduzca sin utilizar ningún nuevo script. En este proyecto, los nombres de los directorios sirven como identificadores para las pruebas. Ejecuta los comandos uno por uno.

```sh
python3 -c "import unittest, test_orders as t; print(unittest.defaultTestLoader.getTestCaseNames(t.OrderLookupTests))"
python3 -m unittest -q test_orders.OrderLookupTests.test_same_number_in_passage
python3 -m unittest -q test_orders
```

El primer comando muestra cuatro nombres de prueba sin ejecutarlos. El segundo corre una prueba y el tercero corre los cuatro. En una copia de `orders.py`, elimina `order_store == store and ` de la condición de búsqueda. Repite los dos últimos comandos. La única prueba falla porque el programa devuelve "Listo para recoger" en lugar de "Enviado". En la suite completa, dos pruebas fallan porque la búsqueda también devuelve B-04 de la tienda incorrecta. Restaurar la versión de trabajo.

En el próximo capítulo, discutiremos cómo desarrollar un «harness» para un proyecto. [Cómo desarrollar un «harness» para un proyecto](#agent-harness-growth)

!!! result-check "Cómo comprobar el resultado"
    Ejecuta las cuatro pruebas de búsqueda de pedidos de `test_orders.py` con la versión que funciona. En una copia de `orders.py`, elimina `order_store == store and` de la condición sin tocar las pruebas. Los dos casos de `passage` deben fallar y los dos de `depot` deben pasar. Restablece la condición y comprueba que vuelven a pasar las cuatro pruebas.

## Cómo pasar de scripts de un solo uso a una batería de pruebas {#agent-script-inventory}

!!! principle "Principio de ingeniería"
    Cuando se reemplazan los scripts de búsqueda de pedidos por un conjunto compartido de pruebas, es fácil perder alguna aserción de los mismos. **Es necesario relacionar cada escenario antiguo con una nueva prueba y verificar que estas pruebas verifiquen las mismas propiedades, incluyendo el espacio en blanco en el mensaje de estado y el código de salida del comando.** Incluso un pequeño cambio en la forma en que la prueba maneja la salida puede ocultar un problema.

Esta comparación requiere un shell POSIX `sh`. Supongamos que el equipo de soporte ha implementado comprobaciones separadas para Depot y Passage durante el último mes. Compara estas comprobaciones con las dos primeras pruebas mencionadas anteriormente.

Aquí hay dos scripts del directorio de trabajo. Guardelos junto a `orders.py`. El primer script, `check-depot.sh`, verifica si el número de entrada contiene espacios y letras minúsculas.

```sh
#!/bin/sh
status=$(python3 orders.py --store depot --number ' a-17 ') || exit 1
[ "$status" = "Listo para recoger" ]
```

El segundo script, `check-passage.sh`, verifica si el comando utilizado para A-17 imprime la palabra «Enviado» en el texto de la Passage.

```sh
#!/bin/sh
status=$(python3 orders.py --store passage --number 'A-17') || exit 1
[ "$status" = "Enviado" ]
```

Ejecuta el comando `sh check-depot.sh`. Inmediatamente después, ejecuta el comando `echo $?`. Repite este proceso para el archivo `check-passage.sh`. En una versión funcional, ambas comprobaciones devuelven el valor 0, lo que indica que todo está correcto. En la versión que solo compara el número de pedido, el script de Depot sigue devolviendo 0, mientras que el script de Passage devuelve 1.

Ambos scripts ejecutan `orders.py`, uno para cada tienda. En `test_orders.py`, el helper `check_lookup` ejecuta el comando correspondiente. Los métodos `test_depot` y `test_same_number_in_passage` verifican los mismos dos estados para A-17, al igual que los scripts. Los demás pruebas se encargan de verificar que la búsqueda encuentre B-04 en Depot, a pesar de los espacios en el número almacenado, y que B-04 no esté presente en Passage.

**Cómo detectar espacios de más.** En `sh`, la sustitución de comandos `$(...)` elimina los saltos de línea finales y conserva los espacios. Para reproducir este comportamiento en Python, usa `rstrip("\n")`. En una copia de `orders.py`, sustituye `print(status)` por `print("  " + status + "  ")`. El script de Depot devolverá 1. En total fallarán las tres comprobaciones de estado. Si usaran `strip()`, el fallo pasaría inadvertido. Vuelve a la versión corregida antes de continuar.

!!! result-check "Cómo comprobar el resultado"
    Compara los scripts antiguos y las pruebas nuevas con dos versiones de `orders.py`. Para la consulta de A-17 en Passage, ambos deben pasar con la versión correcta y detectar el fallo si se omite la comparación de tiendas. Antes de sustituir los scripts en CI, investiga cualquier discrepancia y recupera las comprobaciones que se hayan perdido. Conserva por separado las pruebas de integración con el servicio real.
