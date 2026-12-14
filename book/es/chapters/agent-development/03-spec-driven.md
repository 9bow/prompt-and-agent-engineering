# Desarrollo guiado por especificaciones {#agent-spec}

!!! principle "Principio de ingeniería"
    Dos personas interpretan la misma petición de forma distinta. **Anota para cada requisito una entrada, una acción y un resultado observable.** El ejemplo permite evaluar distintas implementaciones y detectar lagunas antes de programar.

“Encontrar el orden por número” es suficiente para alguien que está detrás del mostrador. Ya saben en qué tienda se encuentran. Un agente que cambia el servicio de búsqueda necesita esa condición detallada. En *desarrollo guiado por especificaciones* (SDD), anote el acuerdo con el operador antes de la implementación y mantenga un ejemplo que pueda verificar junto con él. Si mañana abres el proyecto en otro cliente, dale el mismo archivo. [A workflow from GitHub Spec Kit](https://github.com/github/spec-kit)

## Una especificación de una página {#agent-spec-example}

Pídale al agente que escriba la especificación de esta característica en Markdown en `md_specs/order-status.md`. El siguiente extracto da al implementador y al revisor independiente el mismo punto de partida.

**Gol.** Un operador selecciona una tienda a la que puede acceder, ingresa el número del mensaje de un cliente y ve el estado del pedido en esa tienda. El equipo ha acordado que un número de pedido es único dentro de una tienda después de recortar los espacios en blanco circundantes y normalizar el caso.

| Artículo 5 | Ejemplo de aceptación |
| --- | --- |
| La tienda es parte de la búsqueda | Para A-17, Depot devuelve “Listo para recoger” y Passage devuelve “Enviado”. |
| El caso y los espacios circundantes no afectan el resultado | En Depot, `" a-17 "` encuentra A-17, y `b-04` encuentra el número almacenado `" B-04 "`. |
| Una falta termina la búsqueda en la tienda seleccionada | Si solo Depot tiene B-04, un operador en Passage ve "Pedido no encontrado". |
| Ver el estado deja los pedidos sin cambios | Copie los registros, realice una búsqueda y compare toda la lista con la copia. Prueba tanto un hit como una falta. |

!!! analogy "Analogía cotidiana"
    Encargas un armario. Tu abrigo largo debe quedar colgado sin tocar el fondo. Al recibir el armario puedes comprobarlo colgando el abrigo. El carpintero tiene libertad para elegir cómo fijar la barra mientras cumpla ese requisito.

Una vez que esté de acuerdo con la especificación, el agente la usa para cambiar `orders.py`, agregar controles a `test_orders.py` y actualizar la guía de búsqueda en `docs/order-status.md`. Un cambio en los límites o el formato de respuesta también requiere actualizaciones de las páginas de referencia y ejemplos de API afectados. Vincule la implementación, las guías, el registro de verificación y la revisión independiente de la especificación. [Dónde conservar los resultados](#agent-project-records)

Distinguir la regla de la decisión de implementación. “La tienda es parte de la búsqueda” se aplica a una lista en memoria y a una consulta SQL. Tres órdenes en una lista son suficientes para el primer ejercicio. En producción, decidir qué tiendas puede seleccionar un operador es una pregunta de control de acceso. El [ejemplo local](#agent-order-example) asume el acceso a ambas tiendas. [Comprobación de que los registros sobreviven sin cambios](#agent-acceptance-evidence)

!!! result-check "Cómo verificar el resultado"
    Entrega a un compañero la especificación y un caso límite nuevo. Si caben dos respuestas incompatibles, consulta a quien define la regla.

## De la especificación al cambio {#agent-spec-to-change}

!!! principle "Principio de ingeniería"
    La prueba espera un comportamiento y la especificación promete otro. **Averigua si cambió la regla acordada antes de hacer ajustes.** De lo contrario, podrías consolidar un fallo en la prueba o recuperar un comportamiento obsoleto.

1. Elija un incremento funcional, un pequeño resultado que el usuario ya puede verificar. Siga una solicitud desde el comando del operador hasta el estado. Añade el mismo número en la otra tienda. Este segundo ejemplo expone un defecto que el primer ejemplo no detecta.
2. Escriba quién proporciona el código de la tienda, qué función busca el pedido y cómo la persona que llama maneja un error. Estas tres preguntas le ayudan a ver si todos entienden la interfaz.
3. Ata cada regla a algo que puedas observar. Lea el estado en la respuesta. Para comprobar una falta, use un número que se sepa que solo existe en la tienda vecina. Anote los resultados esperados antes de ejecutar los controles.
4. Si una prueba espera una búsqueda automática en la tienda vecina, vuelva a consultar el acuerdo con soporte. Si el propietario ha cambiado la regla, actualice la especificación, el ejemplo y compruébelos juntos. Si la regla sigue en pie, corrija cualquier prueba o línea de código que la contradiga.

Cuando una regla permite dos resultados, mantenga el ejemplo bajo preguntas abiertas en `md_specs/order-status.md` y pídale al propietario de los datos que decida. Por ejemplo, `a-17` y `A-17` en el mismo almacén producen la misma clave normalizada. Hasta que el propietario decida cómo manejar duplicados, ninguna de las filas es una referencia confiable.

!!! result-check "Cómo verificar el resultado"
    Sigue un caso en disputa desde el requisito hasta el resultado de la prueba. Si aún no hay acuerdo, anótalo como pregunta abierta.

## Cuándo pedir un plan antes de modificar el código {#agent-research-plan}

!!! principle "Principio de ingeniería"
    Otra interfaz podría ofrecer ya la función que necesitas. **Antes de un cambio amplio, pide al agente que siga los datos y localice las llamadas existentes.** Reutilizar una operación puede evitar cambios en un módulo entero.

Después de [Orientación del proyecto](#agent-session-warmup), tienes una tarea específica. Un cliente da un número de seguimiento, pero el operador solo puede buscar por número de pedido. Usted acepta que el operador debe poder encontrar el pedido por su número de seguimiento en la tienda seleccionada. Los pedidos antiguos sin envíos aún deben poder buscarse por número de pedido. ¿Qué código hay que cambiar?

Pídale al agente que investigue antes de editar.

> Rastrear dónde se almacena el número de seguimiento y cómo llama el formulario a la búsqueda. Muestre las interfaces existentes, proponga el cambio más pequeño y dígame cómo verificaría ambas búsquedas. Devuelve el plan como Markdown en el chat y deja los archivos de trabajo como están.

Supongamos que el primer plan propone agregar un campo a la importación. Cuando revisas el cliente de envío juntos, encuentras una llamada existente que toma un número de tienda y seguimiento y devuelve el número de pedido. Puede eliminar el cambio de importación del plan.

Revisa el plan revisado. El formulario envía el tipo de número introducido. Para un número de seguimiento, el servicio obtiene el número de pedido y ejecuta la búsqueda existente en la misma tienda. Una vez acordado, guarde el plan y los criterios de aceptación para esta función en `md_specs/tracking-lookup.md`. Incluya controles para ambas formas de encontrar una orden. Busque un envío conocido, luego use un número de pedido para encontrar un pedido anterior. Si no está claro si el servicio de envío abarca su respuesta a la tienda seleccionada, registre esa pregunta y verifique el contrato antes de la implementación. Para una solución local cuya causa ya ha reproducido, el [bucle más corto](#agent-first-run) es suficiente. [An example execution plan in the OpenAI Cookbook](https://developers.openai.com/cookbook/articles/codex_exec_plans)

!!! result-check "Cómo verificar el resultado"
    Para cada cambio propuesto, pregunta qué escenario fallaría sin él. Identifica también uno anterior que deba seguir funcionando.

A continuación, [Preparar el ambiente de trabajo del agente](#agent-harness).
