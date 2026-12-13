# Cómo convertir una comprobación manual en una prueba {#agent-script-workshop}

**Antes de empezar.** En la terminal, cambia al directorio donde guardaste la versión funcional de `orders.py`. Python 3 ya incluye `unittest`. Solo necesitas `sh` para la [comparación con los scripts anteriores](#agent-script-inventory).

Ya has consultado el pedido A-17 en las dos tiendas. Tras el próximo cambio, necesitarás, al igual que un agente que inicie una sesión nueva, los mismos comandos y los estados esperados. Crea una prueba que se pueda ejecutar desde la raíz del proyecto.

## Cuatro casos en un archivo {#agent-script-parity}

Guarda el siguiente archivo `test_orders.py` junto a la versión funcional de [orders.py](#agent-order-example) y ejecuta `python3 -m unittest -v test_orders` en ese directorio. Cada prueba ejecuta el mismo comando que usa el operador. Las cuatro usan `check_lookup` para verificar el resultado y cada una indica la tienda, el número de pedido y el resultado esperado. Si el pedido no existe, `orders.py` debe terminar con el código 1. La prueba pasa si el programa devuelve ese código y muestra “Pedido no encontrado”.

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

Las cuatro pruebas pasan la versión de trabajo. Dos fallan con el error original: Passage obtiene el estado de la otra tienda para A-17, y B-04 se encuentra fuera de la tienda seleccionada. En el siguiente capítulo, [hacer que estas comprobaciones formen parte del proyecto harness](#agent-harness-growth).

!!! analogy "Analogía cotidiana"
    Después de reemplazar la cerradura de un hotel, pruebe dos tarjetas con llave. La tarjeta del huésped debe abrir la puerta, y la tarjeta del huésped vecino debe dejarla cerrada. Intentar solo la primera carta perdería un bloqueo que se abre para todos. En las pruebas de búsqueda, B-04 debe encontrarse en Depot y producir “Pedido no encontrado” en Passage.

## Si el proyecto ya tiene scripts de un solo uso {#agent-script-inventory}

En este ejemplo se utiliza un shell POSIX `sh`. Supongamos que el soporte escribió controles separados para Depot y Passage durante el mes pasado. Compárelos con las dos primeras pruebas anteriores.

Aquí están los dos scripts del directorio de trabajo. Guardarlos al lado de `orders.py`. El primero, `check-depot.sh`, comprueba un número introducido en minúsculas con espacios a su alrededor.

```sh
#!/bin/sh
status=$(python3 orders.py --store depot --number ' a-17 ') || exit 1
[ "$status" = "Listo para recoger" ]
```

El segundo, `check-passage.sh`, comprueba la otra tienda.

```sh
#!/bin/sh
status=$(python3 orders.py --store passage --number 'A-17') || exit 1
[ "$status" = "Enviado" ]
```

Ejecutar `sh check-depot.sh` e inmediatamente comprobar `echo $?`. Repetir para `check-passage.sh`. En la versión de trabajo, ambas comprobaciones son silenciosas y salen con el código 0. Si la búsqueda compara solo el número de pedido, el control Depot aún pasa y el control Passage devuelve 1.

Los scripts antiguos ejecutan el mismo comando con datos diferentes. En `test_orders.py`, `check_lookup` maneja la invocación compartida. Dos pruebas separadas mantienen las expectativas originales. Dos espacios en blanco de cubierta más en los datos almacenados y una falta en el almacén seleccionado.

**Comprobación de espacios adicionales.** La sustitución `$(...)` en `sh` elimina las nuevas líneas y conserva los espacios. Para esta salida, el `rstrip("\n")` de Python hace lo mismo. En una copia de `orders.py`, sustituya `print(status)` por `print("  " + status + "  ")`. El script Depot sale con 1 y tres comprobaciones de estado fallan en la suite combinada. El uso de `strip()` ocultaría el defecto. Vuelva a la versión de trabajo para los siguientes pasos.

Antes de reemplazar los scripts, ejecute las comprobaciones antiguas y nuevas contra los mismos datos, incluida una versión con un defecto conocido. Si un script antiguo ejerció un servicio real, también mantenga esa verificación de integración. Cambie CI y otras llamadas al comando común después de comparar los resultados.
