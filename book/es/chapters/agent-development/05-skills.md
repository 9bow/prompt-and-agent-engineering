# Cuándo convertir una comprobación en una habilidad {#agent-skills}

Para una comprobación de una sola vez, un comando es suficiente. Cuando se repite el mismo procedimiento en todas las tareas, empaquételo como **habilidad**: describa cuándo usarlo y qué resultados proporcionar. Ya tenemos [Cinco pruebas de búsqueda automatizadas](#agent-regression-suite).

## Qué incluir en SKILL.md {#agent-skill-authoring}

**Antes de empezar.** Ejecutar el [cinco pruebas](#agent-regression-suite) primero con `python3 -m unittest -v test_orders`. Puede seguir el procedimiento manualmente. Para comprobar el descubrimiento automático, utilice un cliente que admita habilidades.

Considere una habilidad llamada `check-orders`. En el formato Agent Skills, tiene un directorio, un archivo `SKILL.md` y un pequeño conjunto de metadatos. El valor `name` coincide con el nombre del directorio. El cliente agente utiliza el `description` para decidir qué tareas se ajustan a la habilidad. Ejemplos, referencias o scripts pueden estar a su lado. Pruebe el siguiente archivo con `orders.py` y `test_orders.py` del ejercicio principal.

```markdown
---
name: check-orders
description: Comprueba la búsqueda de pedidos tras cambios en el filtro de tienda, la comparación de números o los pedidos ausentes.
---

1. Desde el directorio de orders.py y test_orders.py, ejecuta python3 -m unittest -v test_orders.
2. Ejecuta estos tres comandos aunque todas las pruebas hayan pasado.
   python3 orders.py --store depot --number A-17
   python3 orders.py --store passage --number A-17
   python3 orders.py --store passage --number B-04
3. Anota el número de pruebas y el resultado en el registro Markdown de la sesión en md_protocols/.
   Registra la salida y el código de salida de cada comando. Contrástalos, en orden, con
   «Listo para recoger» (0), «Enviado» (0) y «Pedido no encontrado» (1).
   Si difiere cualquier salida o código, marca la comprobación como fallida.
   Si falló otra prueba, repite el comando también con las entradas de esa prueba.
```

La regla “comprobar ambas tiendas después de un cambio” se aplica en todo el proyecto. La habilidad `check-orders` especifica cuándo ejecutar los comandos, en qué orden y cómo verificar el resultado. Una herramienta ejecuta los comandos. El Python es suficiente. Si necesita una herramienta externa, puede conectarla al cliente a través de MCP. [Cómo funciona MCP](#60-mcp) · [Especificación de habilidades del agente](https://agentskills.io/specification)

```{.text .ascii-diagram role="img" aria-label="En el harness, las reglas del proyecto y la habilidad orientan la elección entre un comando local y una herramienta externa conectada por MCP."}
                  Harness del agente

   AGENTS.md                       SKILL.md
   reglas del proyecto             pasos para
   para cada tarea                 verificar la consulta
         |                              |
         +--------------+---------------+
                        v
                  Elegir una herramienta
                 /             \
  Comando local                 Herramienta externa
  python3 -m unittest           por MCP si hace falta
```

## Cómo usar una habilidad en Claude Code {#agent-skill-discovery}

Para probar `check-orders` en una sesión local de **Claude Code**, coloque el archivo en `.claude/skills/check-orders/SKILL.md` y abra el proyecto en el cliente. Después de cambiar la búsqueda, invoca la habilidad con `/check-orders`. Su descripción importa cuando el agente selecciona una habilidad por sí mismo. Suponga que usted recoge el trabajo mañana en un cliente diferente y `/check-orders` falta. Para esta tarea, dale al agente la ruta a `SKILL.md` y pídele que siga los pasos. Si espera usarlo regularmente, verifique dónde descubre ese cliente las habilidades del proyecto. [Habilidades en Claude Code](https://code.claude.com/docs/en/skills)

Con la carga progresiva, el cliente expone inicialmente un catálogo de nombres y descripciones cortas. Cuando se selecciona una habilidad, proporciona las instrucciones principales. El agente lee los archivos de soporte según sea necesario, por lo que docenas de procedimientos largos no llenan la ventana de contexto en cada tarea. La ejecución depende de las herramientas disponibles, los permisos y el entorno instalado. Si los datos de la prueba no están disponibles, indique qué caso queda por verificar. [Pruebas para el ejercicio](#agent-regression-suite) · [Agregar soporte de habilidades a un cliente](https://agentskills.io/client-implementation/adding-skills-support)

```text
habilidades disponibles → ¿coincide la tarea con la descripción?
                              ├─ sí  → abrir SKILL.md → leer el recurso → verificar el resultado
                              └─ no  → seguir el proceso habitual
```

| Solicitud utilizada para comprobar la habilidad | Comportamiento esperado |
| --- | --- |
| “Después de cambiar la búsqueda, verifique el mismo número en dos tiendas”. | Siga el procedimiento e informe los estados y el resultado de una orden faltante. |
| “He arreglado una coma. Muéstrame lo que cambió”. | Mostrar el cambio. Ejecute las comprobaciones de pedido completo si así lo solicitan o requieren las reglas del proyecto. |
| “¿Qué significa ‘Listo para recoger’?” | Explique el estado. La solicitud no pide ni un cambio de búsqueda ni una prueba. |

## Qué verificar antes de actualizar una habilidad {#agent-skill-provenance}

Supongamos que el autor de `check-orders` mueve sus comandos de `SKILL.md` a `scripts/check_orders.py`. El nombre del menú permanece igual. El nuevo código se ejecuta solo si el cliente permite y ejecuta el comando que invoca el script.

1. Identifique el repositorio del que proviene la copia instalada y la revisión que se revisó. Compare todo el directorio de habilidades con la revisión propuesta, incluyendo el script y las dependencias. Fijar una revisión hace que la elección sea reproducible. Compara cualquier hash con un valor de una fuente confiable.
2. Lea el comando cambiado. Si una simple búsqueda de repente necesita una biblioteca de redes, una credencial de producción o un permiso para editar pedidos, determine qué tarea acordada requiere ese acceso. Compruebe el origen de un nuevo paquete y lo que instala. Un nombre que coincida con una sugerencia de modelo es insuficiente.
3. Pruebe la actualización de órdenes ficticias en el directorio de ejercicios sin credenciales de producción. Registre la revisión y las respuestas de las dos tiendas en un registro Markdown para la actualización de habilidades en `md_protocols/`. En el caso de un servidor MCP, compruebe también la fuente, la versión y el comando de inicio real. [Dónde se comprueban los permisos](#agent-tool-identity) · [Contenidos de un directorio de habilidades del agente](https://agentskills.io/specification)

## Guía de archivos de instrucciones de Codex {#agent-instruction-discovery}

**Observe el S.** Codex busca `AGENTS.md` por defecto. Para admitir un nombre `AGENT.md` existente, configure `project_doc_fallback_filenames = ["AGENT.md"]`. En el mismo directorio, el nombre estándar tiene prioridad sobre un fallback. Compruebe las reglas de descubrimiento por separado para otros clientes. [Instrucciones de proyecto en Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

En un proyecto Git, Codex comienza con instrucciones personales desde el directorio Codex (generalmente `~/.codex`), luego lee archivos desde la raíz del proyecto hasta el directorio de trabajo. Los archivos más cercanos refinan las instrucciones generales. Se necesita como máximo un archivo por directorio, con `AGENTS.override.md` teniendo prioridad sobre `AGENTS.md`. En un proyecto más grande, las reglas específicas de importación pueden vivir en `services/import/AGENTS.md`. Comenzar desde la raíz no incluye automáticamente ese archivo anidado en la cadena de inicio. Inicie una nueva sesión en `services/import` y pídale que enumere las instrucciones que leyó y los comandos de prueba. [Orden de descubrimiento de instrucciones](https://learn.chatgpt.com/docs/agent-configuration/agents-md)
