# Cómo entregar un cambio en varias sesiones {#agent-multi-session}

Un operador en Passage puede ver el estado actual de un pedido, pero un cliente quiere saber cuándo se entregó al transportista. Usted acepta agregar un historial de eventos a la pantalla de pedidos. Tienes una hora hoy y mañana recogerás el trabajo en un cliente diferente. ¿Cómo sabrá qué parte ya puede mostrar apoyo?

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

Pídale al agente que escriba los escenarios y los criterios de aceptación en la especificación Markdown `md_specs/order-history.md`. Siga el estado de cada escenario junto a él. Así es como podría verse esa nota después de la primera sesión.

| Escenario | Cómo lo comprobarás | Dónde se encuentra |
| --- | --- | --- |
| Los eventos pertenecen al orden seleccionado | El A-17 de Depot tiene un evento “Listo para recoger”. El A-17 de Passage tiene un evento “Enviado”. Abra ambas pantallas de pedido. Cada uno debe mostrar solo su propio evento. | Verificado en la compilación de prueba |
| Los eventos aparecen desde el más temprano hasta el más reciente | Suministre dos eventos para el pedido de Passage en orden inverso en el mismo día. La pantalla debe mostrar “Recibido” a las 09:00 antes de “Enviado” a las 11:00. | Siguiente control |
| Un pedido existente aún no tiene eventos | Abre ese orden. Su número y estado actual son visibles, con "Aún no hay eventos" debajo. | Todavía por implementar |

En la primera sesión, pídale al agente que lleve **un escenario** hasta la pantalla del operador. Pida ver el resultado de ambas tiendas. Si solo la respuesta API está lista, grabe eso y deje abierta la pantalla. Ponga la revisión, los datos de prueba y los pasos para repetir la comprobación en el registro de sesión Markdown `md_protocols/20261211T090000Z-order-history-claude.md`. Enlace a ese registro de la fila verificada en la especificación. La tabla te ayuda a elegir el siguiente escenario. El registro le indica qué evidencia le valió a la fila anterior su estado.

## Inicio de la siguiente sesión {#agent-next-milestone}

Supongamos que usaste Claude Code ayer y abres la misma copia de trabajo en Codex hoy. Incluya la tabla y la última entrada de registro con su solicitud.

> Compruebe la revisión y repita la comprobación de dos tiendas. Si cada pedido sigue mostrando solo su propio evento, trabaje en el pedido de eventos en Passage. Registra lo que sucede cuando el evento posterior llega primero en `md_protocols/20261212T090000Z-order-history-codex.md`. Devuelve la ruta a este archivo Markdown.

Si la primera comprobación ya no está de acuerdo con el registro, averig. qué revisión y datos está viendo. Una vez que pase la comprobación de pedido, actualice la segunda fila y deje el caso de historial vacío para la siguiente sesión. Antes de la entrega, ejecute los tres escenarios en la misma revisión final y actualice la guía Markdown del operador en `docs/order-history.md`. Eso atrapará una regresión, como la pantalla de orden que no se abre una vez que intenta ordenar un historial vacío. [Trabajar de forma incremental en las sesiones de agente](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)

Hasta ahora has trabajado en la pantalla de soporte. Supón que el almacén también necesita consultar pedidos. [Cómo compartir una regla de búsqueda entre varios componentes](#agent-code-entropy)
