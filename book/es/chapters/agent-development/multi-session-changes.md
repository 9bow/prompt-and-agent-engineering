# Cómo entregar un cambio en varias sesiones {#agent-multi-session}

!!! principle "Principio de ingeniería"
    Tras varias sesiones hay cambios en todos los módulos, pero aún no se puede mostrar nada al usuario. **Divide la función en escenarios pequeños que vayan desde la entrada hasta un resultado visible.** Al terminar cada etapa, el usuario podrá comprobar el comportamiento y precisar el paso siguiente.

El operador de Passage puede ver el estado actual del pedido, pero el cliente pregunta cuándo se entregó al transportista. El equipo acuerda añadir un historial de eventos a la ficha del pedido. Hoy tienes una hora y mañana continuarás con otro cliente de agentes. ¿Qué parte podrás mostrar al equipo de soporte al terminar la primera sesión?

```{.text .ascii-diagram role="img" aria-label="La primera sesión verifica ambas fichas y registra la revisión, los datos y el resultado. La siguiente repite la prueba. Investiga las diferencias antes de abordar la ordenación."}
Sesión 1: comprobar ambas fichas de A-17
  |
  v
Especificación --> registro con la revisión, los datos y el resultado
  |
  v
Sesión 2: repetir la prueba con las dos tiendas
  |
  +--> Discrepancia: verificar la revisión y los datos
  |
  +--> Resultado confirmado: revisar el orden de los eventos
```

## Definir hitos que el operador pueda observar {#agent-feature-milestones}

Pide al agente que anote los escenarios, los criterios de aceptación y el estado de cada prueba en `md_specs/order-history.md`. Prepara datos independientes para cada fila. En el primer escenario cada pedido tiene un evento. En el segundo, el pedido de Passage tiene dos. Así queda la especificación tras la primera sesión.

| Escenario | Cómo comprobarlo | Estado |
| --- | --- | --- |
| Los eventos pertenecen al pedido seleccionado | El pedido A-17 de Depot tiene un evento “Listo para recoger” y el de Passage, uno “Enviado”. Abre las dos fichas. Cada una debe mostrar solo su propio evento. | Verificado en la versión de prueba |
| Los eventos aparecen en orden cronológico | Envía en orden inverso dos eventos del mismo día para el pedido de Passage. La pantalla debe mostrar primero “Recibido” (09:00) y después “Enviado” (11:00). | Siguiente comprobación |
| Un pedido existente aún no tiene eventos | Abre la ficha del pedido. Deben verse su número y estado actual y, debajo, “Aún no hay eventos”. | Pendiente de implementación |

En la primera sesión pide al agente que complete **un escenario** hasta la pantalla del operador. Comprueba el resultado de ambas tiendas. Si solo se verificó la respuesta de la API, anótalo y deja pendiente la comprobación en pantalla. Guarda la versión, los datos de prueba y los pasos para repetir la comprobación en `md_protocols/20261211T090000Z-order-history-claude.md`. Enlaza este registro Markdown desde la fila correspondiente de la especificación. La tabla indica qué escenario abordar a continuación y el registro explica por qué se aceptó el anterior.

!!! result-check "Cómo verificar el resultado"
    Muestra un escenario completo con su entrada y el resultado observado. Si solo has comprobado una parte, indica hasta dónde llegaste y qué falta.

## Inicio de la siguiente sesión {#agent-next-milestone}

!!! principle "Principio de ingeniería"
    Al cambiar de sesión, una tarea marcada como terminada puede corresponder a otra versión. **Antes de editar, repite el último escenario aceptado con los mismos datos.** Así detectarás cualquier discrepancia antes de que los cambios nuevos dificulten localizar su origen.

Supón que ayer trabajaste en Claude Code y hoy abres la misma copia de trabajo en Codex. Adjunta la tabla y la última entrada del registro a tu petición.

> Comprueba la versión y repite la prueba con las dos tiendas. Si cada ficha sigue mostrando solo su propio evento, verifica el orden de los eventos en Passage. Anota qué ocurre cuando llega primero el evento más reciente en `md_protocols/20261212T090000Z-order-history-codex.md`. Devuelve la ruta de ese archivo Markdown.

Si el primer resultado difiere del registro, averigua qué versión y qué datos estás usando. Tras verificar el orden cronológico, actualiza la segunda fila y deja para la sesión siguiente el caso del historial vacío. Antes de entregar el cambio, ejecuta los tres escenarios en la misma versión final y actualiza la guía del operador en `docs/order-history.md`. Así detectarás, por ejemplo, si la ficha de un pedido sin eventos deja de abrirse al añadir la ordenación. [Cómo avanzar por etapas entre sesiones del agente](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)

!!! result-check "Cómo verificar el resultado"
    Compara el primer resultado de la nueva sesión con el registro anterior. Antes de entregar el cambio, ejecuta los tres escenarios en la misma versión del código, cada uno con sus propios datos iniciales.

Hasta ahora has trabajado en la pantalla de soporte. Supón que el almacén también necesita consultar pedidos. [Cómo compartir una regla de búsqueda entre varios componentes](#agent-code-entropy)
