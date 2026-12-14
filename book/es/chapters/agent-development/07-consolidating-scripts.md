# Cómo convertir una comprobación manual en una prueba {#agent-script-workshop}

!!! principle "Principio de ingeniería"
    Con cada cambio vuelves a escribir comandos y comparar respuestas. **Agrupa los pasos repetidos en una función común. Define la entrada y el resultado esperado de cada caso.** Así puedes añadir otro escenario sin copiar toda la prueba.

**Antes de empezar.** En la terminal, cambia al directorio donde guardaste la versión funcional de `orders.py`. Python 3 ya incluye `unittest`. Solo necesitas `sh` para la [comparación con los scripts anteriores](#agent-script-inventory).

Convierte la consulta manual de A-17 en las dos tiendas en una serie de pruebas que puedas ejecutar desde la raíz del proyecto con un solo comando.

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

!!! analogy "Analogía cotidiana"
    Tras cambiar la cerradura de un hotel, la tarjeta del huésped abre la puerta. Hasta una cerradura que deja entrar a cualquiera pasaría esa prueba. Prueba también la tarjeta de la habitación contigua. La puerta debe seguir cerrada. Buscar un pedido en una tienda donde no existe cumple la misma función.

Si la búsqueda solo tiene en cuenta el número, Passage obtiene el estado de otra tienda para A-17 y encuentra B-04 fuera de la tienda seleccionada. En el siguiente capítulo [incorporaremos estas pruebas al harness del proyecto](#agent-harness-growth).

!!! result-check "Cómo verificar el resultado"
    Usa las cuatro pruebas anteriores. En una copia de `orders.py`, quita `order_store == store and` de la condición y deja las pruebas intactas. Las dos de `passage` deben fallar y las dos de `depot` deben pasar. Restaura la condición y comprueba que pasan las cuatro.

## Si el proyecto ya tiene scripts de un solo uso {#agent-script-inventory}

!!! principle "Principio de ingeniería"
    Al reunir scripts en una batería de pruebas puedes perder comprobaciones. **Relaciona cada escenario antiguo con una prueba nueva y detalla qué compara cada uno.** Un cambio pequeño al tratar la salida puede ocultar una regresión.

Para este ejemplo necesitas un intérprete POSIX `sh`. Supón que el equipo de soporte escribió dos scripts, uno para Depot y otro para Passage. Compáralos con las dos primeras pruebas del ejemplo anterior.

Guarda los dos scripts junto a `orders.py`. El primero, `check-depot.sh`, comprueba un número de pedido escrito en minúsculas y con espacios en los extremos.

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

Ambos scripts ejecutan el mismo comando con datos distintos. En `test_orders.py`, `check_lookup` se encarga de ejecutarlo. Dos pruebas conservan los resultados esperados originales. Las otras dos cubren los espacios en los datos almacenados y la ausencia del pedido en la tienda seleccionada.

**Comprobación de espacios adicionales.** En `sh`, la sustitución `$(...)` elimina los saltos de línea finales y conserva los espacios. Para esta salida, `rstrip("\n")` de Python hace lo mismo. En una copia de `orders.py`, sustituye `print(status)` por `print("  " + status + "  ")`. El script de Depot termina con código 1 y fallan tres pruebas de estado. Con `strip()` pasarían por alto el defecto. Vuelve a la versión que funciona para los siguientes pasos.

!!! result-check "Cómo verificar el resultado"
    Compara las pruebas anteriores y las nuevas para cada escenario común, tanto en una versión correcta como en otra con un defecto conocido. Explica las diferencias y recupera la cobertura perdida antes de cambiar el comando de CI. Conserva las pruebas de integración con el servicio real.
