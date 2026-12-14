# Revisión independiente basada en riesgos {#agent-cross-review}

!!! principle "Principio de ingeniería"
    El autor del cambio y sus pruebas pueden compartir una suposición errónea. **Entrega a un revisor independiente el requisito, la versión exacta y los pasos de ejecución. Pídele que busque un contraejemplo.** La revisión aporta otra perspectiva cuando el revisor puede deducir por su cuenta el resultado esperado.

Su agente le propone simplificar la búsqueda. El registro del implementador en `md_protocols/` muestra que A-17 en Depot sigue siendo Listo para recoger. ¿Qué verá un operador en Passage cuando solo Depot tenga el número de pedido? Abra una sesión separada para una verificación independiente. Puede usar su cliente habitual o, por ejemplo, Kimi Code CLI, siempre que pueda acceder a la revisión en revisión y ejecutar Python localmente. [Código Kimi CLI](https://github.com/MoonshotAI/kimi-code)

## Qué entregar al revisor {#agent-review-input}

Dele al agente la revisión original, la revisión propuesta, la diferencia, el acuerdo con el operador y el comando para ejecutar. Usted puede discutir la explicación del autor una vez que el revisor ha obtenido sus propios resultados. Comience con una solicitud:

> Compruebe si un operador en Passage puede ver el estado del pedido de otra tienda. Solo Depot tiene B-04. Búscalo en ambas tiendas y compara los resultados con los registros en `orders.py`. Para cada almacén, informe el comando, el estado esperado, la respuesta real y el código de salida. Guarde un informe Markdown en `md_reviews/20261210T112000Z-order-status-kimi.md` y deje el código fuente sin cambios.

Puede repetir la consulta que expuso una discrepancia. Si el formulario ha cambiado, también pida al revisor que trace una solicitud desde la selección de la tienda hasta el mensaje en pantalla. Si se cambia una herramienta externa, compruebe qué permisos utiliza y qué escribe en el registro.

!!! result-check "Cómo verificar el resultado"
    Repite la comprobación en la misma versión siguiendo el informe. Si hay una discrepancia, verifica la entrada, el resultado esperado y la respuesta real. Si no la hay, identifica los escenarios comprobados y los que quedaron fuera de la revisión.

## Cómo reunir los hallazgos y decidir si integrar los cambios {#agent-review-decision}

!!! principle "Principio de ingeniería"
    Varios hallazgos pueden describir un solo defecto. **Agrúpalos por causa e impacto y conserva cada caso de reproducción.** Una corrección común puede resolver un síntoma y dejar otro.

Puede darle a un agente la revisión bajo revisión y esta tarea:

```text
Revisa los límites de las interfaces. Sigue una solicitud desde la selección de tienda
hasta el mensaje al operador. Para cada hallazgo indica ubicación, usuario afectado,
entrada, resultado esperado y resultado observado. Si ejecutaste un ejemplo, da el comando.
Si revisaste el código, identifica la función y la condición. Enumera los requisitos
pendientes y los escenarios sin probar. Guarda el informe en Markdown en
md_reviews/20261210T112000Z-order-status-interfaces.md. Incluye la revisión, el enlace
a la especificación y los comandos para repetir la prueba.
```

Aquí hay un extracto del archivo en `md_reviews/` con una revisión ilustrativa. Al revisar ediciones locales, incluya un enlace a una instantánea accesible o un parche contra esa confirmación para que otro agente pueda verificar el mismo código.

```markdown
# Revisión de la búsqueda de pedidos · límites de interfaces

Versión revisada: order-status, commit 82bd913, copia de trabajo limpia.
Criterio: [devolver el estado de la tienda seleccionada](../md_specs/order-status.md).
Hallazgo R1 · abierto. El operador de Passage recibe el estado del pedido de otra tienda.
Desde la raíz del proyecto: python3 orders.py --store passage --number A-17
Se esperaba «Enviado», salida 0. Se observó «Listo para recoger», salida 0.
orders.py pasa store, pero find_status solo compara el número.
Se comprobó la CLI. No se ejecutó el formulario web en esta revisión.
```

Agrupa los hallazgos por causa y consecuencia. Si dos agentes encuentran que la búsqueda ignora la tienda, usted tiene dos observaciones de un defecto. Una discrepancia de espacio en blanco tiene su propia entrada y solución. Si los agentes no están de acuerdo sobre si puede indexar órdenes solo por número, pídales que recuperen ambos estados A-17 a su vez. Resuelva las preguntas sobre lo que el operador debe ver con el propietario del requisito.

!!! analogy "Analogía cotidiana"
    Un cliente compró una barra de pan y ve dos en el recibo. El cajero comprueba que escaneó dos veces la misma barra. Son dos indicios de un solo error. Si también se cobró mal la leche, anular la segunda barra dejará pendiente ese problema.

| Resultado del examen | Acción antes de fusionar |
| --- | --- |
| Un criterio se viola demostrablemente | Dele al agente implementador la entrada y el fallo observado. Después de la corrección, pídale al revisor que repita esa entrada y revise la otra tienda. |
| Falta el escenario prometido | Pregunte al propietario del requisito si pertenece a esta versión. Si es así, asigne la implementación y verifique. Si se aplaza, registre la decisión. |
| Se propone una simplificación o se descubre un defecto más antiguo | Establecer su efecto sobre el cambio actual. Si se aplaza, identifique a un propietario y cuándo volver a visitarlo. |
| Dos máquinas dan resultados diferentes | Compara revisiones, datos, comandos y entornos. Grabar una reproducción en una instantánea compartida o en la pregunta restante. |

Después de la corrección, identifique la nueva revisión. El revisor repite su ejemplo. Ejecuta el escenario de extremo a extremo del operador en la versión final y decide si acepta el cambio. El soporte necesita un resultado corto: “Para A-17, la versión verificada muestra ‘Enviado’ en Passage. La orden de Depot todavía muestra ‘Listo para recoger’”. El implementador registra la corrección en su registro Markdown en `md_protocols/`. El revisor guarda la comprobación de repetición como un nuevo archivo `.md` en `md_reviews/`, vinculando el hallazgo original y la revisión fija.

Compare la [estructura del proyecto](#agent-project-records) con la evidencia de aceptación. Comience en `md_specs/order-status.md`. Además de la regla "buscar en el almacén seleccionado", agregue enlaces relativos a `../orders.py`, `../test_orders.py` y `../docs/order-status.md`. Un ejemplo es suficiente para la guía del operador: `python3 orders.py --store passage --number A-17` imprime “Enviado” y sale con el código 0. Junto a esa regla en la especificación, agregue una nota como esta:

```markdown
Comprobado mediante la CLI. Consulta el [registro de aceptación](../md_protocols/20261210T111000Z-order-status-acceptance.md)
y la [segunda revisión](../md_reviews/20261210T114500Z-order-status-recheck.md).
```

El primer enlace le da al ingeniero el comando y el resultado observado. El segundo identifica la revisión verificada y enlaza de nuevo con el hallazgo original.

!!! result-check "Cómo verificar el resultado"
    Para un defecto corregido, localiza la versión y los resultados de repetir cada caso. Si se descartó una observación, explica el motivo. Si se aplazó, indica quién la retomará y en qué circunstancias.

## Cuándo trabajar en solitario, con un revisor independiente o en paralelo {#agent-work-patterns}

!!! principle "Principio de ingeniería"
    Dos agentes pueden terminar sus tareas y producir interfaces incompatibles. **Antes de trabajar en paralelo, acuerda el contrato, los ejemplos y qué puede modificar cada agente.** Ambos podrán comprobar el mismo comportamiento en el punto de unión de los módulos.

| Acuerdo | Cuándo usarlo | Qué proporcionar |
| --- | --- | --- |
| Un agente trabaja secuencialmente | La causa es desconocida y cada paso depende de la última observación. | El informe del operador, las órdenes ficticias y el estado esperado. |
| Un ejecutor y un revisor separado | La auto-revisión podría repetir el punto ciego del autor | La especificación, los cambios y las instrucciones de inicio del servicio. El revisor busca una entrada que viole la regla. |
| Dos agentes trabajan en paralelo | Se acuerda el contrato y los cambios tocan archivos separados | Asigne la búsqueda y el comando en `orders.py` a un agente y las comprobaciones en `test_orders.py` al otro. Da la tabla de resultados esperados. |

Si una búsqueda devuelve `None` para un error mientras su llamante espera una excepción, su integración podría mostrar un `None` literal en lugar de “Pedido no encontrado”. Cada parte podría pasar pruebas aisladas escritas alrededor de expectativas incompatibles. Acordar un ejemplo de error antes de dividir el trabajo. Árboles de trabajo Git separados permiten a cada agente editar archivos y ejecutar comprobaciones de forma independiente. Después de fusionar, repita el escenario compartido. [Patrones de flujo de trabajo del agente](https://www.anthropic.com/research/building-effective-agents) · [Árboles de trabajo Git](https://git-scm.com/docs/git-worktree)

!!! result-check "Cómo verificar el resultado"
    Tras integrar los cambios, prueba los dos módulos juntos con un caso de éxito y otro de error. Contrasta la respuesta del servicio y la reacción del código que lo invoca con el contrato acordado.

## Delegar una pregunta de investigación en un subagente {#agent-delegate-research}

!!! principle "Principio de ingeniería"
    Rastrear dependencias puede distraer de la tarea principal. **Delega una pregunta acotada en un subagente y pide referencias a las pruebas que sustentan su respuesta.** Podrás verificar un informe breve con ubicaciones del código sin incorporar todo el historial de la investigación.

El almacén quiere que el comando de consulta devuelva JSON. Coordinas el cambio desde tu sesión principal. Antes de modificar la salida, necesitas saber qué programas leen el formato actual. Si averiguarlo lleva tiempo, el agente principal puede delegar la investigación en un **subagente**, un agente independiente que responde a una pregunta concreta y devuelve sus hallazgos a la sesión principal. Si ya sabes qué script consume la salida, es más rápido abrirlo directamente.

> En la misma revisión, busque las personas que leen el texto impreso por `orders.py`. Para cada uno, identifique el archivo y la línea o condición que depende del formato. Da una entrada para la cual reemplazar el texto con un objeto JSON rompería la comprobación. Deja los archivos sin cambios. Devuelva sus hallazgos a la sesión principal en un mensaje corto de Markdown. Mencione cualquier consumidor externo que permanezca desconocido.

Puede comprobar la respuesta contra el [scripts de soporte](#agent-script-inventory). Por ejemplo, `check-passage.sh` compara toda la línea con “Enviado”. Para A-17, `{"status":"Enviado"}` fallaría esa comparación incluso si el comando saliera con el código 0. El agente principal abre el script y comprueba la condición. Ahora tiene una razón para mantener el texto como predeterminado y proponer un modo JSON separado para el almacén. El subagente informa en el chat, el agente principal registra el hallazgo en su registro Markdown en `md_protocols/` y actualiza el plan, y usted decide qué compatibilidad preservar. [Delegar investigaciones enfocadas](https://www.anthropic.com/research/building-effective-agents)

!!! result-check "Cómo verificar el resultado"
    Abre el punto de llamada indicado. Reproduce al menos una consecuencia y señala qué consumidores quedaron fuera del análisis.

## Cuando un cambio afecta a varios módulos {#agent-review-example}

!!! principle "Principio de ingeniería"
    Varios revisores pueden repetir la misma comprobación y pasar por alto el mismo riesgo. **Asigna a cada revisor una pregunta distinta sobre la misma versión.** Uno puede seguir los límites entre módulos, otro verificar el comportamiento y un tercero evaluar si las pruebas detectan regresiones.

Un revisor puede cubrir varias preguntas para un cambio local. Cuando un servicio compartido y sus llamantes cambian juntos, dele a los agentes la misma revisión y diferentes asignaciones. Haga que cada uno investigue su riesgo de forma independiente antes de [comparar hallazgos](#agent-review-decision).

```{.text .ascii-diagram role="img" aria-label="Revisa por separado el comportamiento, las interfaces y la duplicación en la misma revisión. Reproduce los fallos antes de decidir cómo resolverlos."}
Misma especificación y revisión del código
  |
  +--> Conducta: ¿qué estado ve el operador? ----------+
  +--> Interfaz: ¿a dónde se envía store? -------------+
  +--> Duplicación: ¿dónde se comparan los números? ---+
                                                        |
  +-----------------------------------------------------+
  v
Contrastar los resultados y reproducir los fallos
  |
  v
Decidir cómo abordar cada hallazgo
```

| Punto de vista | Qué preguntar | Evidencia para solicitar |
| --- | --- | --- |
| Arquitectura y anti-patrones | Rastrear el número de pedido de entrada a respuesta. ¿Una “tienda actual” global ha hecho que una solicitud dependa de otra? | El punto de decisión, la dirección de dependencia y un posible escenario de fallo. |
| Cobertura de la aplicación | Coincidir cada promesa al operador con el comportamiento que el operador puede alcanzar. ¿Qué sucede después de una falla en el Passage? | La regla, la ruta verificada y cualquier brecha restante. |
| Bugs y regresiones | Pruebe el mismo número en dos tiendas y un número almacenado con los espacios circundantes. | Una entrada mínima, salida esperada y salida real. |
| Simplicidad de código y módulo | ¿Cuántos lugares deben cambiar para una regla de comparación? ¿Qué llamadas justifican nuevas clases o modos? | Llamadores concretos y una implementación más sencilla con un comportamiento equivalente. |
| Límites de interfaz | ¿Quién suministra la tienda, quién encuentra el pedido y quién convierte `None` en un mensaje? | Entradas y salidas de límite, además de una comprobación utilizando la persona que llama real. |
| Calidad del ensayo | ¿Qué entrada distingue la versión rota de la fija? Si una prueba cambia, ¿qué requisito acordado justifica su nueva expectativa? | La consulta de control en ambas versiones y los cambios en las pruebas. [Ejemplo de aceptación independiente](#agent-independent-verification) |
| Permisos y datos | Si se trata de una herramienta externa, ¿quién comprueba el acceso a la tienda del operador? ¿Qué ha cambiado en los scripts y dependencias ejecutados? | Un caso permitido y uno denegado utilizando datos de prueba, la revisión verificada de la herramienta y un registro sin campos innecesarios. |

Guarde los [servicio de trabajo](#agent-order-example) y [Cinco pruebas desde la aceptación](#agent-regression-suite) en un directorio separado y confirme que `python3 -m unittest -v test_orders` pasa. A continuación se muestra una simplificación que un agente podría proponer. Para ver sus efectos, reemplace solo la definición de `find_status` en su copia.

```python
def find_status(orders, store, number):
    key = number.strip().casefold()
    for order_store, order_number, status in orders:
        if order_number.casefold() == key:
            return status
    return None
```

Primero escriba su propia observación desde cada punto de vista, luego compárela con el análisis.

| Revisor | Observación | Implicación |
| --- | --- | --- |
| Comportamiento | `python3 orders.py --store passage --number A-17` imprime “Listo para recoger”. Se espera “Enviado”. | La solicitud del operador reproduce el defecto. El estado existe, pero pertenece a otra tienda. |
| Interfaz | El comando pasa `store`. La función también recibe `order_store`, luego devuelve la primera fila con un número coincidente. | Esto explica el primer hallazgo. La corrección no requiere cambiar la interfaz del comando. |
| Simplicidad | La consulta pasa a través de `strip().casefold()`, pero el número almacenado pasa solo a través de `casefold()`. Para `depot / b-04`, el programa dice “Pedido no encontrado”. | Esta es una discrepancia separada. La regla `number_key` existente se adapta a ambos lados de la comparación. |

**¿Por qué una prueba pasó por accidente?** Solo Depot tiene `" B-04 "`. En la función rota, los espacios en el valor almacenado enmascaran otro error: la comparación de la tienda que falta. Observa los dos resultados mientras restauras las reglas de una en una.

| Versión de búsqueda | `depot / b-04` | `passage / B-04` |
| --- | --- | --- |
| Código anterior | Pedido no encontrado - equivocado | Pedido no encontrado: esperado, pero solo por los espacios |
| Solo se ha fijado la comparación de números | En preparación - Correcto | En preparación pertenece a la otra tienda |
| La comparación de tiendas también se restauró | En preparación - Correcto | Pedido no encontrado - Correcto |

Después de la revisión, restaure la función de trabajo y ejecute las cinco pruebas. Haz un balance con el [Lista de verificación del desarrollo con agentes](#agent-practice-checklist). En una segunda pasada, [convertir el control en una habilidad](#agent-skills).

!!! result-check "Cómo verificar el resultado"
    Para cada riesgo importante, busca una observación o una pregunta pendiente explícita. Verifica a qué versión se refiere cada conclusión.
