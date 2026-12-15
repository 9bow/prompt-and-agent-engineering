# Cómo mejorar la calidad del código con la cobertura de pruebas {#agent-coverage data-edition-fallback="agent-independent-verification"}

Supón que el informe de integración continua muestra que la cobertura del código ha pasado del 82 % al 90 %. Tu responsable quiere saber qué errores podrá detectar ahora el equipo antes de publicar la versión. El agente te dice cuántas pruebas ha añadido. ¿Cómo averiguas si esas pruebas detectarían una pérdida de datos, un error de cálculo o un fallo justo en el límite del intervalo permitido?

El informe de *cobertura de código* muestra qué partes del programa se ejecutaron durante la medición. Esto ayuda a identificar aquellos fragmentos de código que nunca fueron probados en las pruebas. Para juzgar la calidad de las pruebas, observa **qué era lo que esperaba cada prueba y qué errores podía detectar**.

## Cómo interpretar los informes de cobertura de líneas y ramas {#agent-coverage-report}

!!! principle "Principio de ingeniería"
    **Primero, determinar qué está incluido en el numerador y el denominador de la expresión.** Luego, comparar estos valores con el comportamiento del programa. Dos informes con el mismo porcentaje pueden tener diferentes estructuras de archivos, pruebas realizadas, e incluso unidades de medida diferentes.

| ¿Qué se midió? | Cómo interpretar el resultado | Lo que la métrica omite |
| --- | --- | --- |
| Cobertura de líneas | Las pruebas ejecutan 164 de las 200 líneas ejecutables del módulo. El nivel de cobertura de las líneas ejecutables es del 82 %. | Comprobé si el resultado de la prueba se había calculado en cada línea. |
| Cobertura de ramas | De las dos posibles transiciones que se podían realizar después de que se superaran las pruebas de condiciones, solo una tuvo éxito. La tasa de éxito para estas transiciones fue del 50 %. | ¿Se verificó el límite exacto entre los dos casos? |
| Cobertura de las líneas modificadas (*cobertura de las líneas modificadas*) | De las 20 líneas ejecutables que fueron agregadas o modificadas, 15 han sido ejecutadas con respecto a la versión seleccionada. La tasa de cobertura es del 75 %. | ¿Todavía hay espacios en el código antiguo que activan la nueva función? |

**¿Cómo la cobertura general puede ocultar un riesgo local?** Supongamos que las pruebas ejecutan 9 500 de las 10 000 líneas ejecutables del proyecto. Un agente añade 20 líneas para recuperar un documento después de un corte. Sin embargo, ninguna de las pruebas se ejecuta. La cobertura general sigue siendo alta: 9 500 / 10 020 ≈ 94.8 %. Por lo tanto, el cambio pasa el umbral del 90 %. Pero la cobertura de la nueva lógica de recuperación es del 0 %.

Pídele al agente que le muestre los nombres de los archivos que faltan, los números de línea y las condiciones no verificadas. Asegúrate de que la herramienta también tenga en cuenta los módulos que nunca fueron importados por las pruebas. Si el manejo de datos se realiza en un proceso separado, verifica si los datos provienen exactamente de ese proceso. Un espacio en blanco en el informe puede indicar tanto una falta en las pruebas como una falta en las mediciones.

!!! result-check "Cómo comprobar el resultado"
    Supongamos que el informe de ayer indicaba que se ejecutaron 80 de las 100 líneas. Hoy, el mismo número de líneas ha sido ejecutado: 80 de las 90. Antes de afirmar que la cobertura mejoró del 80 % al 88.9 %, averigua si alguien eliminó código que no se utilizó o si simplemente excluyó diez líneas que no fueron probadas en las pruebas. En ambos casos, las pruebas no han ejercitado ninguna línea adicional.

## Ejercicio. ¿Qué errores pueden pasar por alto unas pruebas con una cobertura del 100 %? {#agent-coverage-lab}

!!! principle "Principio de ingeniería"
    **Comprueba por separado si la prueba ha pasado por la rama correcta y si ha detectado algún resultado incorrecto.** Dos valores pueden conducir a diferentes ramas, y ambos se pueden ubicar lejos del límite donde el desarrollador cometió un error.

**Para la práctica** necesita Python 3.12 con el módulo `venv`, un terminal y un directorio vacío. Estos comandos se aplican a Linux y macOS. La instalación requiere acceso al paquete coverage.py. En Windows, usa `.venv\Scripts\python.exe` en lugar de `.venv/bin/python`. Ejecuta todos los comandos desde el directorio que ha creado.

```sh
python3 -m venv .venv
.venv/bin/python -m pip install coverage==7.6.1
```

El editor debe elegir un tamaño de thumbnail grande para la imagen, con una anchura de **al menos 1920 píxeles**. Guarda esta implementación en el archivo `preview.py`.

```python
def preview_size(width):
    size = "small"
    if width >= 1920:
        size = "large"
    return size
```

En la misma carpeta, guarda tres pruebas en el archivo `test_preview.py`. Comencemos con una prueba, y luego vayamos agregando las demás gradualmente.

```python
import unittest
from preview import preview_size


class PreviewTests(unittest.TestCase):
    def test_wide(self):
        self.assertEqual(preview_size(2560), "large")

    def test_narrow(self):
        self.assertEqual(preview_size(1280), "small")

    def test_boundary(self):
        self.assertEqual(preview_size(1920), "large")
```

**Paso 1. Medir una prueba.** Solo se ejecutará la prueba para imágenes de tamaño amplio.

```sh
.venv/bin/python -m coverage run --branch -m unittest test_preview.PreviewTests.test_wide
.venv/bin/python -m coverage report -m preview.py
```

En el informe de `preview.py`, `Stmts` enumera 5 sentencias ejecutables, mientras que `Miss` indica 0 errores. El conteo incluye la ejecución de la definición de la función en el momento del import. La cobertura de línea es del 100 %. La prueba aún no ha probado la secuencia de acción desde la condición hasta el `return`, omitiendo así la asignación del valor `"large"`.

Con `--branch`, coverage.py cuenta tanto los estados de cuenta como los destinos de sucursal en el porcentaje final de `Cover`. Esta ejecución ejerció cinco declaraciones y uno de los dos destinos de la sucursal. Eso es `(5 + 1) / (5 + 2) ≈ 86%`. La columna `Missing` muestra `3->5`, la transición que falta de la línea 3 a la línea 5. [Cómo mide coverage.py cobertura de ramas](https://coverage.readthedocs.io/en/latest/branch.html)

**Paso 2. Ejercitar ambos resultados de la condición.** Incluye una imagen estrecha en la carrera. En este ejemplo, cada `coverage run` registra los resultados para esa ejecución sola.

```sh
.venv/bin/python -m coverage run --branch -m unittest test_preview.PreviewTests.test_wide test_preview.PreviewTests.test_narrow
.venv/bin/python -m coverage report -m preview.py
```

Ambas pruebas pasan y `Cover` es 100 %. Ahora reemplace `>= 1920` con `> 1920` en la copia de ejercicio de `preview.py` y repite los comandos del paso 2. Ambas pruebas aún pasan. Todavía ejercen ambas ramas y la cobertura permanece en 100 %. Sin embargo, el editor ahora selecciona una pequeña miniatura para imágenes de exactamente 1920 píxeles de ancho.

**Paso 3. Prueba el requisito.** Ejecuta los tres pruebas contra la versión defectuosa.

```sh
.venv/bin/python -m coverage run --branch -m unittest -v test_preview
.venv/bin/python -m coverage report -m preview.py
```

La prueba `test_boundary` detecta la diferencia entre `"small"` y `"large"`. El primer comando termina con un error, aunque el segundo sigue indicando una cobertura del 100 %. En CI, comprueba por separado el código de salida de las pruebas y el informe de cobertura. Que el informe se genere correctamente no debe ocultar que una prueba ha fallado.

!!! result-check "Cómo comprobar el resultado"
    Devuelva la condición `>= 1920` en `preview.py`, y repite el paso 3. Todos los tres pruebas deben pasar. Comparelos con los dos pruebas del paso 2. El porcentaje es la misma, pero ahora se detectan errores en los límites. Esta mejora debe ser registrada en el informe del agente.

## Cómo fijar un objetivo de cobertura y valorar las nuevas pruebas {#agent-coverage-target}

!!! principle "Principio de ingeniería"
    **Conecta el objetivo numérico con los riesgos para el usuario.** Determina de antemano el dominio de medición, los escenarios requeridos y los defectos que las pruebas deben detectar. No existe un porcentaje universal que se aplique a todos los proyectos.

Supongamos que un equipo está mejorando la importación de documentos. El módulo cuenta con 200 líneas ejecutables. En la prueba inicial, se ejercitaron 164 de estas líneas, lo que representa el 82 %. El equipo ha elegido como objetivo lograr un alcance de 90 % en las líneas ejecutables. Con los ajustes del código y las medidas de medición sin cambios, las pruebas deben ejercitar al menos 180 líneas, es decir, 16 líneas más. Este número por sí solo no indica cuántas pruebas deben realizarse.

1. **Corrige la medida original.** Guarda el código, las instrucciones, la configuración, los conjuntos de pruebas, las excepciones y los informes de cada archivo. Para el umbral de filas, utiliza el contador de filas. En el ejercicio práctico, el porcentaje total con `--branch` también incluye las transiciones.
2. **Determinar las prioridades según las consecuencias.** En primer lugar, verificar que, cuando ocurra un error en la última página del documento original, el documento siga siendo accesible. Además, asegurarse de que no aparezcan copias de las páginas cuando el documento se vuelva a cargar. Una prueba adicional para la salida del informe podría abarcar más líneas de texto, pero esto sigue dejando ambos riesgos sin control.
3. **Establece expectativas independientes.** Para dos páginas diferentes, compara el número de elementos, el contenido y el orden de los elementos, de acuerdo con el archivo original. En una copia separada, reproduzca el defecto conocido (por ejemplo, reemplé la segunda página por la primera). Verifica que la prueba involucra la comparación del contenido de las páginas.
4. **Mide el coste.** Compara los tiempos de ejecución, y ejecuta las nuevas pruebas de forma independiente, así como juntas. Si las pruebas solo pasan después de que se realice la prueba adyacente, encuentra una solución común. Los primeros candidatos para su reemplazo son aquellos duplicados lentos que realizan las mismas pruebas una y otra vez.
5. **Incluye estas comprobaciones en la integración continua (CI).** Compara las métricas globales del módulo y la cobertura del código modificado con los umbrales acordados. En un proyecto antiguo, puedes empezar por exigir que las cifras no empeoren y después controlar por separado la cobertura de las ramas nuevas. Mantén las pruebas obligatorias de los escenarios críticos, sea cual sea el porcentaje alcanzado.

**Cuando una brecha en la cobertura indica un problema con la funcionalidad del código.** Por ejemplo, para detectar un fallo, debe ejecutar todo el editor en la última página y esperar a que se produzca un fallo de red real. Discute esto con el agente para determinar dónde recibe el módulo el contenido de la página y dónde decide si guardar el documento o no.

Si la función de lectura se pasa como parámetro al importador, entonces en la prueba, podemos utilizar una función que devuelva dos páginas y reportar un error en la tercera página. Ahora, cada vez que se ejecuta la prueba, podemos asegurarnos de que el documento original permanezca intacto en el almacenamiento. Guarda la prueba de integración con la función de lectura real. Si el agente solo es responsable de las pruebas, entonces discutir cualquier cambio en el importador por separado.

**Un ejemplo de la carpeta de entrenamiento del apartado anterior.** Aquí, solo se mide nuevamente la cobertura de las líneas que se encuentran en un único archivo. Se ha elegido un umbral del 90 % con fines demostrativos.

```sh
.venv/bin/python -m coverage run -m unittest test_preview
.venv/bin/python -m coverage report --fail-under=90 preview.py
```

Si el resultado está por debajo del umbral establecido, el informe terminará con una puntuación de 2. Este umbral se refiere al conjunto de archivos que componen el informe actual. Si necesitas verificar las líneas que han cambiado, compara el informe línea por línea con los cambios realizados en relación con el umbral seleccionado. [Threshold coverage.py](https://coverage.readthedocs.io/en/latest/commands/cmd_reporting.html)

!!! result-check "Cómo comprobar el resultado"
    Supongamos que el agente ha aumentado la cobertura del producto del importador hasta el 91 %. Sin embargo, cuando la segunda página se reemplaza por la primera, todas las pruebas todavía pasan. Se ha alcanzado el umbral establecido; no hay necesidad de verificar el contenido de nuevo. Aclara el trabajo y exija que el agente demuestre los resultados en las versiones funcionales y defectuosas del producto. Para muchos de estas pruebas, es útil utilizar la [tarea para trabajo independiente](#agent-autonomy-coverage).
