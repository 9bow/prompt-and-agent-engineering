# Cómo controlar la entropía del código {#agent-code-entropy}

!!! principle "Principio de ingeniería"
    Una misma regla de negocio exige cambios en varios sitios. **Localiza cada punto donde se toma la decisión y compara los requisitos de quienes lo usan.** Las copias parciales pueden discrepar en casos límite aunque coincidan en los habituales.

Un mes después de la reparación, el almacén pide una pantalla de estado de pedido como la que usa el soporte. Usted le da la tarea a un agente en una sesión nueva. Encuentra el módulo de almacén y agrega una función de búsqueda allí. Ambas pantallas se ven bien para `A-17`. Pero para `a-17` en Passage, el soporte ve “Enviado” mientras que el almacén ve “Pedido no encontrado”. El proyecto ahora tiene dos funciones de búsqueda, y solo una maneja las diferencias de caso. ¿A dónde mirarías en el cambio para atrapar eso antes de su lanzamiento?

## Cómo un pequeño atajo encarece el siguiente cambio {#agent-entropy-signals}

**Entropía de base de código** es un nombre informal para las inconsistencias y dependencias innecesarias que se acumulan hasta que las consecuencias de un cambio se vuelven difíciles de predecir. Haga dos preguntas concretas aquí: ¿Cuántas implementaciones debe encontrar para cambiar una regla, y qué usuario obtiene la respuesta incorrecta si pierde una?

| Lo que nota durante la revisión | Por qué importa | Cómo investigar |
| --- | --- | --- |
| El almacén y el soporte comparan los números de manera diferente | Un cliente recibe respuestas contradictorias | Ingrese `passage / a-17` en ambas pantallas y verifique ambos resultados contra el mismo registro de origen. |
| La regla de selección de tienda se repite en la forma, servicio y exportación. | Una persona que llama que omite la condición puede devolver el estado de otra tienda | Rastrear una solicitud e identificar dónde se determina realmente el almacenamiento del registro devuelto. |
| Una función compartida ha acumulado switches `for_support` y `for_receipt` | Incluso el cambio de una etiqueta de recibo requiere entender múltiples combinaciones de modos. | Compara lo que necesita cada llamante. La impresión y la búsqueda pueden cambiar por diferentes razones. |
| Tres scripts de verificación similares han aparecido | Sus nombres no te dicen si solo verifican el código de salida 0 o el estado real. | Pruebe el mismo número en dos tiendas que se sabe que tienen respuestas diferentes. |

En el [ejemplo a continuación](#agent-entropy-refactor), el soporte ignora el caso, pero el almacén no. Vea cómo los resultados divergen para `passage / a-17`. Después de la corrección, ambos usan la misma clave de comparación. El almacén todavía imprime el número original en la etiqueta.

```{.text .ascii-diagram role="img" aria-label="Antes del cambio solo soporte encontraba a-17. Después ambos módulos comparan mediante number_key. La etiqueta conserva el número original."}
Antes: se guarda A-17 y se escribe a-17
  Soporte   -> a-17 = a-17
  Almacén   -> A-17 != a-17

Después:
  Soporte ----+
              +-> number_key
  Almacén   --+   a-17 = a-17
    |
    +-> Etiqueta: A-17
```

!!! result-check "Cómo verificar el resultado"
    Prueba la misma entrada límite por dos rutas. Para cada diferencia, identifica el requisito que la explica o registra un posible defecto.

## Cuándo empezar el siguiente incremento y cuándo detenerse {#agent-entropy-routine}

!!! principle "Principio de ingeniería"
    La función nueva cumple su objetivo, pero hay lógica duplicada o las pruebas dejan pasar un fallo conocido. **Pausa el desarrollo, reproduce el problema y pide una revisión independiente de los límites afectados.** Otra función podría depender del atajo y encarecer la corrección.

**Seguir adelante** cuando el nuevo [incremento funcional](#agent-spec-to-change) ha pasado una comprobación de extremo a extremo, los escenarios anteriores aún pasan, y la regla permanece en el módulo acordado. Por ejemplo, ambas tarjetas A-17 ahora muestran solo los eventos de su propia tienda. Puede iniciar [eventos de clasificación](#agent-feature-milestones).

**Pausa característica de trabajo** si la pantalla omite el servicio para buscar un pedido, un nuevo módulo duplica parte de una regla o pasa una prueba con un defecto conocido. Registrar la revisión y dar a los agentes [Diferentes preguntas para una revisión independiente](#agent-review-example).

| Qué comprobar | Cómo obtener evidencia |
| --- | --- |
| Arquitectura | Rastrear la solicitud contra el [reglas del proyecto](#agent-repo-instructions). Identifica dónde se selecciona el pedido y quién muestra el resultado. |
| Duplicación | Búsqueda por campos de pedido y entrada de muestra. Compare los resultados de soporte y almacén para `passage / " a-17 "`. Las funciones con nombres diferentes solo pueden compartir parte de su lógica. |
| Ensayos | [Reintroducir un defecto conocido](#agent-independent-verification) en una copia. Si la prueba obtiene el estado esperado de la misma función de búsqueda, ambos lados de la comparación pueden estar equivocados de la misma manera. Utilice el registro del pedido como referencia y verifique que la prueba detecte el defecto. |

**Reanudar el trabajo de la función** Una vez confirmadas las violaciones se fijan. En la nueva revisión, repita el escenario de error, compruebe la otra tienda y ejecute la suite compartida. [Registrar el resultado de la revisión](#agent-review-decision).

```{.text .ascii-diagram role="img" aria-label="Avanza cuando estén verificados el nuevo comportamiento, las regresiones, la capacidad de detectar fallos y los límites de los módulos. Investiga las dudas y repite las pruebas tras cada corrección."}
  +--> ¿Funciona todo el escenario nuevo?
  |    ¿Siguen pasando los escenarios anteriores?
  |    ¿La prueba detecta el defecto en la copia con el fallo?
  |    ¿Sigue la regla en el módulo acordado?
  |          |
  |          +-- todo sí --> siguiente incremento
  |          |
  |          v no or uncertain
  |    Pausar el desarrollo de funciones
  |    Anotar la revisión y revisar el cambio
  |    Verificar los hallazgos y corregir los fallos confirmados
  |          |
  +----------+ repetir las comprobaciones
```

**Amplía periódicamente el alcance de la revisión.** Por ejemplo, después de tres cambios relacionados con los pedidos, identifica qué archivos cambiaron juntos, dónde hubo que corregir el mismo error dos veces y qué script de soporte, escrito para una sola ocasión, se ejecuta ahora en cada turno. Compara las métricas de versiones equivalentes y del mismo conjunto de módulos. Al contar las implementaciones propias, excluye el código generado y el de terceros. Las líneas parecidas ayudan a localizar posibles duplicados. Para saber si dos fragmentos cumplen la misma función, revisa el código que los llama y observa su comportamiento. [Qué scripts incluir en el harness](#agent-harness-reuse) · [Cómo investigar el código aparentemente muerto](#agent-dead-code)

Si otro agente revisa el cambio, pídele que guarde un informe Markdown como `md_reviews/20261211T120000Z-order-lookup-entropy.md`. Un hallazgo después de la verificación repetida podría decir: “Antes de la corrección, el soporte y el almacén tenían una regla de comparación. Para `passage / " a-17 "`, solo el soporte mostró el estado. Después de la corrección, ambas pantallas usan una regla y devuelven ‘Enviado.’ El recibo aún imprime el número original.” Un revisor dentro de un mes tiene una entrada y resultados esperados con los que verificar esa conclusión.

!!! result-check "Cómo verificar el resultado"
    Ejecuta el escenario nuevo y las pruebas anteriores en la versión final. Identifica el módulo responsable de la regla común. En una copia aparte, vuelve a introducir un defecto conocido y comprueba que la prueba falla por ese motivo.

## Simplificar el código sin cambiar el comportamiento {#agent-entropy-refactor}

!!! principle "Principio de ingeniería"
    Dos funciones pueden compartir un cálculo y presentar los resultados de forma distinta. **Extrae solo la regla común y conserva los requisitos de cada consumidor.** Así un cambio en un sitio puede respetar el formato que necesita otro cliente.

**Antes de empezar.** Copiar los [orders.py](#agent-order-example) y [cinco pruebas](#agent-regression-suite) de trabajo. Necesitas Python 3 y la utilidad `patch`. Trabajar en el directorio que contiene los archivos. Aplicar `case.patch` primero y `warehouse.patch` segundo para que pueda comparar los resultados después de cada cambio.

¿Qué operaciones deberían cambiar juntas? El soporte y el almacén pueden usar la misma clave de comparación de `number_key(text)`. La etiqueta necesita el número almacenado en el registro, incluidos sus espacios originales y la caja. Una búsqueda de `b-04` debería imprimir `' B-04 '`. Escriba la cadena esperada literalmente en la prueba. Computarlo con la misma función puede poner el mismo error en ambos lados de la comparación. [Sandi Metz sobre la abstracción prematura](https://sandimetz.com/blog/2016/1/20/the-wrong-abstraction)

!!! analogy "Analogía cotidiana"
    Un catálogo de biblioteca puede tratar «McDonald» y «mcdonald» como la misma búsqueda. El cartel de una exposición debe conservar las mayúsculas de la portada. Si el catálogo guarda solo la clave de búsqueda, puede perderse la grafía original.

Guardar `warehouse.py` junto a `orders.py`. El almacén busca un registro para imprimir una etiqueta, por lo que necesita el número original y el estado. El soporte solo necesita el estado.

```python
from orders import ORDERS


def warehouse_label(store, number):
    for order_store, raw_number, status in ORDERS:
        if order_store == store and raw_number.strip() == number.strip():
            return f"{raw_number}: {status}"
    return None
```

Ejecutar `python3 -c "from warehouse import warehouse_label; print(repr(warehouse_label('passage', ' a-17 ')))"`. El almacén devuelve `None`, mientras que el soporte encuentra el pedido en las mismas condiciones. El almacén introdujo una segunda regla de comparación con una sutil diferencia.

**En primer lugar corregir el comportamiento.** Guarde este cambio como `case.patch` y aplíquelo con `patch -p0 < case.patch`. Ambos lados de la comparación ahora manejan el espacio en blanco y la caja de manera consistente.

```diff
--- warehouse.py
+++ warehouse.py
@@ -4,5 +4,5 @@
 def warehouse_label(store, number):
     for order_store, raw_number, status in ORDERS:
-        if order_store == store and raw_number.strip() == number.strip():
+        if order_store == store and raw_number.strip().casefold() == number.strip().casefold():
             return f"{raw_number}: {status}"
     return None
```

Repita la llamada. Esperar `'A-17: Enviado'`. También ejecute las dos búsquedas `b-04` al final de este ejemplo y registre los resultados.

**Ahora comparta la regla de comparación de números.** Guarde el segundo cambio como `warehouse.patch` y ejecute `patch -p0 < warehouse.patch` encima del primer cambio. Utilice el `number_key` existente para las comparaciones y siga imprimiendo el número del registro.

```diff
--- warehouse.py
+++ warehouse.py
@@ -1 +1 @@
-from orders import ORDERS
+from orders import ORDERS, number_key
@@ -4,5 +4,6 @@
 def warehouse_label(store, number):
+    key = number_key(number)
     for order_store, raw_number, status in ORDERS:
-        if order_store == store and raw_number.strip().casefold() == number.strip().casefold():
+        if order_store == store and number_key(raw_number) == key:
             return f"{raw_number}: {status}"
     return None
```

Compara los resultados antes y después del segundo cambio. Passage y `' a-17 '` deberían seguir produciendo `'A-17: Enviado'`. Utilice `repr` para verificar que `warehouse_label('depot', 'b-04')` le da `' B-04 : En preparación'` con los espacios originales y `warehouse_label('passage', 'b-04')` le da `None`. La refactorización debe preservar los tres resultados. Solo se comparte la regla de comparación. Ambos módulos aún escanean los pedidos. Si la selección de registros también pertenece a un solo lugar, extraiga una búsqueda de registros compartida y deje que cada llamante formatee el estado o la etiqueta.

1. En su registro de sesión Markdown en `md_protocols/`, registre el comportamiento original de cada persona que llama en los mismos datos. Pruebe un número ordinario, uno con espacios circundantes y un pedido de otra tienda. Registre por separado lo que aparece en el recibo.
2. Si el comportamiento existente es incorrecto, captura el defecto y arréglalo. A continuación, mueva la regla acordada a una ubicación compartida en un paso separado y vuelva a ejecutar las comprobaciones. Esto distingue un cambio de comportamiento deliberado de una consecuencia accidental de mover código. [Definición de refactoring](https://martinfowler.com/bliki/DefinitionOfRefactoring.html)
3. Repita el escenario original de cada llamante. Registre el ejemplo, los resultados y la decisión en su [Registro de sesión Markdown](#agent-work-journal) en `md_protocols/`. Si compartir el código requiere muchas excepciones específicas del cliente, reconsidere si los clientes realmente tienen la misma responsabilidad.

!!! result-check "Cómo verificar el resultado"
    Registra las respuestas de cada consumidor antes de refactorizar y repite las mismas consultas después. Verifica los datos seleccionados y su representación original.

## Cómo verificar que el código está en desuso antes de borrarlo {#agent-dead-code}

!!! principle "Principio de ingeniería"
    La búsqueda por nombre no encuentra llamadas a una función. **Antes de eliminarla, revisa los registros por nombre, la detección automática y los consumidores externos.** Un framework, un planificador u otro proyecto podrían invocarla.

*Código muerto* a menudo significa una rama inalcanzable, o un cálculo libre de efectos secundarios cuyo resultado nadie usa. No encontrar ninguna llamada directa en una búsqueda de texto es un punto de partida para la investigación. Por ejemplo, el [archivo de prueba](#agent-script-parity) no contiene ninguna línea que llame a `test_same_number_in_passage()`. Sin embargo, `unittest` descubre métodos con el prefijo `test` por su cuenta. [¿Cómo unittest cargas métodos de prueba](https://docs.python.org/3/library/unittest.html#unittest.TestLoader.testMethodPrefix)

!!! analogy "Analogía cotidiana"
    Nadie en casa recuerda haber usado la llave del recibidor. Resulta que una vez al año el técnico la necesita para abrir el armario de los contadores. Antes de tirar la llave, conviene preguntar también a quienes vienen en fechas concretas.

Prueba esto en una copia separada de los dos archivos. Ejecutar `python3 -m unittest -v test_orders`. Las cinco pruebas en el [suite después de la aceptación](#agent-regression-suite) deberían pasar. Cambia el nombre de `test_spaces_in_passage_input` a `example_spaces_in_passage_input` y repite el comando. Las cuatro pruebas restantes pasan. Busque `test_same_number_in_passage` en la salida: A-17 sin espacios todavía está cubierto, mientras que la entrada acolchada en Passage ahora no está marcada. Restaurar el prefijo `test_` y confirmar que las cinco pruebas se ejecutan.

Para el código de la aplicación, compruebe los registros del controlador, los complementos, las importaciones públicas, los trabajos programados y los formatos más antiguos que aún admite. Busque una entrada que distinga el comportamiento antes y después de la eliminación. Si existe un cliente externo, registre quién conoce su contrato. Una vez que establezca lo que hace el código y por qué es redundante, retírelo en un pequeño cambio y vuelva a ejecutar las comprobaciones a través de los puntos de entrada habituales.

!!! result-check "Cómo verificar el resultado"
    En una copia aparte, compara las pruebas que realmente se ejecutaron y el comportamiento de los consumidores antes y después de eliminarla. Si puede haber un consumidor externo, averigua su contrato.


[Cómo revisar un cambio de forma independiente](#agent-cross-review)
