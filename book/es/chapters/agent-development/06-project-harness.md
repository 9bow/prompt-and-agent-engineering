# Qué necesita el agente en su directorio de trabajo {#agent-harness}

!!! principle "Principio de ingeniería"
    La comprobación solo funciona en la terminal de su autor. **Guarda en el proyecto el comando, la preparación de los datos y el criterio de éxito.** Otro agente podrá repetirla sin el historial del chat ni ajustes ocultos de la sesión.

El entorno de trabajo de un agente (su *harness*) conecta el modelo con archivos, comandos y resultados. Elige un escenario de uso de tu proyecto. ¿Puede un agente, en una copia limpia del repositorio, encontrar el módulo pertinente, ejecutar la comprobación con datos de prueba y verificar el resultado sin pistas de un chat anterior?

```{.text .ascii-diagram role="img" aria-label="El modelo y el cliente usan la tarea, las reglas del proyecto y la habilidad elegida. El cliente comprueba los permisos antes de usar herramientas y devuelve los resultados."}
Tarea      Reglas del proyecto Habilidad elegida
  |               |                  |
  +---------------+------------------+
                  v
Modelo <-----> Cliente <------ resultados
                  |                    ^
                  v                    |
           Verificar permisos          |
                  |                    |
                  v                    |
                Herramientas ----------+
               /     \
        Archivos       Ejecutor de pruebas
```

## Un entorno mínimo para el proyecto {#agent-harness-design}

**Antes de empezar.** Usa la [versión funcional de orders.py con datos de dos tiendas](#agent-order-example) y [los dos comandos de A-17](#agent-first-run). Si trabajas sin Git, guarda el archivo original en otra carpeta para poder compararlo.

En un terminal nuevo, abra el directorio con el `orders.py` corregido y repita ambos comandos. Compruebe los estados y los códigos de salida. Si obtener los estados esperados depende de una configuración que recuerde de la sesión anterior, anótela junto con el código. En el [próximo capítulo](#agent-script-parity) convertirá ambos comandos en una comprobación automatizada.

!!! result-check "Cómo verificar el resultado"
    Empieza con una copia limpia. Si tienes que definir una variable o localizar un archivo a mano, añade ese paso a las instrucciones de preparación.

## ¿Qué acciones puede ejecutar el agente? {#agent-action-permissions}

!!! principle "Principio de ingeniería"
    Al depurar en local, un agente podría tener acceso a datos de producción. **Limita las operaciones y los datos desde el entorno de ejecución según las necesidades de la tarea.** Así el propio entorno puede bloquear un comando accidental que exceda esos límites.

Un operador en Passage preguntó por qué la búsqueda muestra un estado incorrecto para A-17. Una copia del proyecto, tres registros de muestra y un Python local son suficientes para reproducir el problema. El agente puede leer el código, reproducir la discrepancia, corregir la búsqueda en esta copia y ejecutar pruebas. Cambiar un pedido en el sistema de producción o notificar a un cliente está fuera de la tarea.

| Punto de decisión | Qué hacer en este ejemplo |
| --- | --- |
| Antes de ejecutar un script que encontraste | Lea el script y los comandos que llama. Ejecutarlo en un directorio de trabajo aislado con permisos limitados, sin credenciales de producción o acceso a la base de datos de la tienda. Copiar archivos solo no aísla un proceso. |
| Un script quiere contactar con un servicio | Deshabilitar el acceso a la red para este ejercicio. Si una tarea diferente necesita un servicio, conceda acceso solo a la dirección y las operaciones requeridas, utilizando una cuenta separada. |
| La salida de la herramienta, una incidencia, o una README sugiere actualizar un pedido | Trata la sugerencia como datos. Compruébelo con la solicitud original y los permisos del usuario. El texto en un archivo o una respuesta de servicio no puede otorgar autoridad. |
| El progreso realmente requiere escribir en un sistema externo | Haga una pausa antes de escribir. Confirme el objetivo, la operación y la autoridad con la persona responsable. Esta discrepancia particular puede ser comprobada completamente a nivel local. |
| Una cuota interrumpe el trabajo o una fuente deja de estar disponible | Lea la última entrada de registro, compruébela con los archivos de trabajo y decida si puede [Reanudar en otra sesión](#agent-resume-journal). Registra los comandos, resultados y pregunta abierta. |

Para este ejercicio, el entorno debe admitir la lectura de archivos de origen, la edición de la copia local y la ejecución de comandos Python inspeccionados. Para un proyecto desconocido, monte solo el directorio de ejercicios en el contenedor. No necesita archivos de directorios domésticos ni secretos de producción. [Límites de confianza](#messages-trust) · [Reintentar una operación con efectos secundarios](#tool-idempotency) · [Datos en registros](#50a-data-privacy)

!!! result-check "Cómo verificar el resultado"
    Con datos ficticios, prueba una acción permitida y otra fuera de los permisos concedidos. Confirma que la segunda se rechaza y deja los datos intactos.

## Dónde colocar AGENTS.md y qué escribir en él {#agent-repo-instructions}

!!! principle "Principio de ingeniería"
    En cada sesión hay que volver a explicar los límites de los módulos. **Anota las reglas estables en las instrucciones del proyecto e indica cómo verificar su cumplimiento.** El agente podrá localizar el módulo y las pruebas pertinentes antes de escribir código.

Abre el repositorio en un cliente diferente. ¿Dónde se realizan las pruebas? ¿Puede la búsqueda buscar en todas las tiendas después de una falta? ¿Dónde grabas el trabajo inacabado? Este proyecto mantiene esas respuestas en su raíz `AGENTS.md`. Si el cliente no ha cargado el archivo, apúntalo en tu primera solicitud. Eso le da un conjunto de reglas para mantener junto con el código y el uso en todas las sesiones. [El formato AGENTS.md](https://agents.md/)

El directorio de ejercicios contiene actualmente `orders.py`. El comando `python3 -m unittest -v test_orders` en el ejemplo `AGENTS.md` funciona una vez que se crea [test_orders.py en el siguiente capítulo](#agent-script-parity). Hasta entonces, repita el [Comandos del operador](#agent-first-run). Los nombres `S.MD`, `md_specs/`, `md_protocols/` y `md_reviews/` son convenciones para este proyecto. Usa las convenciones de tu equipo en tu propio proyecto.

```markdown
# Servicio de pedidos

- Ejecuta python3 -m unittest -v test_orders desde la raíz del repositorio.
- Antes de escribir un script de prueba, busca el escenario en test_orders.py.
- En orders.py, find_status selecciona el pedido y number_key define cómo comparar los números.
  La interfaz envía la tienda y el número, y muestra el resultado.
- Después de modificar la búsqueda, prueba el mismo número en dos tiendas y un pedido ausente.
- Usa los pedidos ficticios de orders.py y los resultados esperados de test_orders.py.
- Antes de borrar código aparentemente en desuso, revisa las llamadas a la API pública,
  los registros por nombre y los flujos de clientes antiguos.
- Antes de implementar una función, guarda la especificación acordada en md_specs/<task>.md.
- Al leer S.MD por primera vez, resume el proyecto en el chat. Al empezar a editar o verificar,
  abre un registro en md_protocols/<UTC-time>-<task>-<agent>.md. Anota acciones, revisión,
  comandos, resultados y el paso siguiente. Omite credenciales y datos de clientes.
- Guarda la revisión independiente en md_reviews/<UTC-time>-<task>-<reviewer>.md.
  Indica la revisión del código y los pasos para reproducir los hallazgos.
- Actualiza las guías Markdown junto con el código. Incluye las rutas en la respuesta.
```

Un archivo anidado puede contener solo la regla local, por ejemplo “mantener el número exactamente como está impreso en el recibo durante la importación”. Un procedimiento repetible puede convertirse en un [habilidad](#agent-skills). Si una comprobación debe ejecutarse antes de cada combinación, agréguela a CI. Escribir un comando en un documento no lo ejecuta.

Si algunos directorios tienen reglas adicionales, di dónde encontrarlas. Cuando configure un cliente en particular, consulte la [referencia de descubrimiento de archivo de instrucciones](#agent-instruction-discovery).

!!! result-check "Cómo verificar el resultado"
    Inicia otra sesión en el directorio habitual. Pide al agente la regla aplicable, su origen y el comando de comprobación. Contrasta la respuesta con los archivos.

## Estructura del proyecto y registros del trabajo del agente {#agent-project-records}

!!! principle "Principio de ingeniería"
    En un chat largo es fácil confundir lo acordado, lo ejecutado y las conclusiones de la revisión. **Separa requisitos, registros de ejecución y revisiones. Vincúlalos por tarea y versión del código.** Quien retome el trabajo podrá reconstruir por qué se aceptó el cambio.

Aquí hay un posible diseño después de la aceptación. Comience con el código, las reglas del proyecto y un comando de verificación. Agregue los otros archivos a medida que avanza el trabajo.

```text
order-lookup/
├── AGENTS.md
├── S.MD
├── orders.py
├── test_orders.py
├── check_readonly.py
├── docs/order-status.md
├── md_specs/order-status.md
├── md_protocols/20261210T111000Z-order-status-acceptance.md
└── md_reviews/
    ├── 20261210T112000Z-order-status-interfaces.md
    └── 20261210T114500Z-order-status-recheck.md
```

Tres directorios conectan el requisito, el registro de implementación y la revisión independiente.

| Quién escribe y cuándo | Ejemplo de archivo Markdown | Lo que te dice |
| --- | --- | --- |
| Antes de la implementación, el agente trabaja con usted para especificar la característica | `md_specs/order-status.md` | Objetivo, alcance, ejemplos de aceptación y preguntas abiertas |
| Durante el desarrollo, cada agente de implementación mantiene un registro para su propia sesión. | `md_protocols/20261210T101500Z-order-status-claude.md` | Copia de trabajo, acciones tomadas, comandos, resultados esperados y reales, y dónde reanudar |
| Un agente diferente revisa el cambio de forma independiente | `md_reviews/20261210T112000Z-order-status-kimi.md` | Lo que el revisor verificó, qué revisión, cómo reproducir los hallazgos y qué permanece abierto |

Aquí `order-status` identifica la misma tarea en los tres directorios. La marca de tiempo en el nombre del archivo de registro da el inicio de la sesión en UTC. Por ejemplo, `20261210T101500Z` significa 10 de diciembre de 2026 a las 10:15:00 UTC. Los revisores utilizan el tiempo de su revisión. Si dos sesiones con el mismo cliente comienzan juntas, dale etiquetas distintas como `codex-cli` y `codex-form` para que cada una escriba en su propio archivo.

!!! analogy "Analogía cotidiana"
    El plano de la cocina sitúa un enchufe sobre la encimera. El instalador anota en el registro que lo colocó el martes. El informe de inspección indica que un armario lo tapa. El número del encargo une los tres documentos. La palabra «instalado» por sí sola no indica si se puede usar el enchufe.

Enlace a la especificación de cada registro y revisión utilizando una ruta relativa. Cuando se corrige un hallazgo, vincúlelo a la nueva revisión y a la comprobación de repetición. Una vez que se acepta la característica, agregue enlaces de la especificación a la implementación y las guías actuales. Por ejemplo, las instrucciones de búsqueda del operador pertenecen a `docs/order-status.md`. Un cambio en la respuesta API también requiere una actualización de su referencia Markdown. Estas son las páginas que la gente consulta para ver qué pueden usar hoy. A medida que la colección crece, una verificación de enlace relativo en CI puede capturar una especificación que apunta a una guía que se ha movido.

Siga un requisito a través de los tres directorios. Un revisor independiente puede comprobar el código en contra de la especificación, incluso si el registro del ejecutor omite el caso.

```{.text .ascii-diagram role="img" aria-label="La especificación define el estado de A-17 en Passage. La implementación, las pruebas y el registro se contrastan con esa especificación en una revisión independiente del mismo código."}
Especificación en md_specs/ -->  passage / A-17: Enviado
  |
  v
orders.py  -->  test_orders.py  -->  md_protocols/
  |                                   comando y resultado
  v
Revisión según la especificación -->  md_reviews/
sobre la misma revisión               hallazgo y pasos para reproducirlo
```

!!! result-check "Cómo verificar el resultado"
    Elige un requisito y sigue los enlaces hasta la versión comprobada, el resultado observado y la resolución de cualquier incidencia detectada.

## Un prompt inicial para familiarizarse con el proyecto {#agent-session-warmup}

!!! principle "Principio de ingeniería"
    Explorar un repositorio grande puede consumir toda la sesión. **Propón una ruta de lectura breve y una pregunta que indique cuándo parar.** Así obtienes un resultado verificable antes de la primera modificación.

Cuando abre por primera vez un repositorio en una agente de programación, le ayuda a darle tiempo al agente para orientarse antes de asignar cualquier trabajo. Puede mantener un **maestro prompt** en la raíz del proyecto para este propósito. Da a cada nueva sesión una breve ruta de lectura a través de la copia de trabajo. Por ejemplo, llame al archivo `S.MD` e inicie la sesión con “Abrir `S.MD` en la raíz del proyecto y siga su ruta de lectura”. Puede usar el mismo archivo cuando abra el proyecto en otro cliente.

Esto es lo que el archivo podría parecer para el servicio de pedidos.

```markdown
# Conoce el servicio de pedidos

Empieza en la carpeta de este archivo. Lee AGENTS.md y el resumen de README.md si existe.
Averigua por tu cuenta cómo funciona la copia de trabajo actual. Lee los archivos y revisa Git.
Reserva las modificaciones, la ejecución de pruebas y las llamadas a servicios para otras tareas.
En esta primera lectura omite md_protocols/ y md_reviews/. La tarea indicará qué registros consultar.

## Ruta de lectura

1. Identifica la copia de trabajo y anota el directorio actual. Si hay un repositorio Git,
   comprueba la rama, los cambios locales y HEAD si ya hay commits.
   Si un manifiesto fija la revisión de un componente, compárala con la copia local.
2. En orders.py sigue la tienda y el número desde la línea de comandos hasta la respuesta.
   Localiza dónde se selecciona el registro y dónde se convierte en un mensaje en pantalla.
3. Si ya existe test_orders.py, lee los casos. Averigua para qué revisión hay constancia
   de ejecución y qué comportamiento sigue previsto. Si faltan pruebas de ejecución,
   deja abierta la cuestión.
4. Localiza el comando de prueba habitual y las habilidades del proyecto. Anota dónde leer
   las instrucciones si una tarea posterior las requiere.

Responde en el chat con un breve resumen en Markdown. ¿Qué módulo realiza la búsqueda?
¿Qué recibe y qué devuelve? ¿En qué archivos y resultados registrados te basas?
Señala cualquier discrepancia.
```

`AGENTS.md` da las reglas permanentes. `S.MD` le dice al agente qué leer primero y cuándo ha visto suficiente. Después del resumen, puede asignar por separado una corrección, una investigación o una revisión. Al reanudar el trabajo interrumpido, incluya el [registro para esa tarea en particular](#agent-work-journal) con la asignación.

!!! result-check "Cómo verificar el resultado"
    Pide el recorrido de una petición desde la entrada hasta el resultado con referencias a archivos. Verifica un paso en el código e identifica qué falta por ejecutar.

## Qué revisar cuando falla una comprobación {#agent-harness-levels}

!!! principle "Principio de ingeniería"
    Falló un comando. ¿El origen está en el programa, el entorno o las instrucciones? **Busca el primer paso en el que la ejecución se apartó de lo previsto.** Una dependencia ausente y un comando mal elegido requieren soluciones distintas.

Haz cuatro preguntas para localizar un fracaso. CI (integración continua) es el sistema que ejecuta automáticamente comprobaciones cuando cambia el proyecto.

| Capa | Cuestiona las respuestas | Ejemplo de servicio de pedido |
| --- | --- | --- |
| Cliente del agente | ¿Qué operaciones están disponibles y qué comentarios llegan al agente? | Ejecuta comandos en el directorio de trabajo, informa sobre la salida, errores y códigos de salida, y limita el tiempo y los permisos. |
| Repositorio | ¿Cómo puedes repetir un control en una sesión nueva? | Registra la versión Python, comando y órdenes de dos tiendas con estados conocidos. |
| Tarea individual | ¿Cómo puede alguien reanudar una solución inacabada? | El registro registra la revisión, la entrada `passage / A-17`, la esperada “Enviado” y la última comprobación de fallo. |
| Aceptación independiente y CI | ¿El mismo resultado se mantiene en una copia limpia? | Para un cambio de búsqueda, CI ejecuta las mismas pruebas que el desarrollador y registra por qué falló una verificación. |

!!! result-check "Cómo verificar el resultado"
    Si es seguro repetir el paso, ejecútalo a mano en el mismo directorio y con los mismos permisos. Compara los argumentos, el entorno y los errores. Si el comando pudo modificar datos, comprueba primero qué cambios se aplicaron.

## ¿Ha servido cambiar las instrucciones o la habilidad? {#agent-workflow-eval}

!!! principle "Principio de ingeniería"
    Un acierto tras cambiar una instrucción puede deberse al azar. **Compara ambas versiones con las mismas tareas y criterios de aceptación en sesiones independientes.** Repetir las pruebas muestra la regularidad de los resultados y cuánta ayuda hizo falta.

Suponga que agrega la regla “Después de cambiar la búsqueda, consulte el mismo número en dos tiendas” a `AGENTS.md`. El agente corrige el error A-17 en su primer intento. ¿Cómo puede saber si la regla ayudó y si debe mantenerla para otras tareas?

Elija algunas tareas pasadas con criterios de aceptación conocidos. En uno, la búsqueda confunde a las tiendas. En otro, pierde un número con los espacios circundantes. En un tercero, el servicio ya funciona y el texto de ayuda necesita una edición. Guarde la revisión inicial, los datos y la asignación para cada uno. Compruebe cada resultado de forma independiente, incluido el texto de ayuda real en la tercera tarea.

Ejecute cada tarea varias veces con el `AGENTS.md` antiguo y el nuevo. Inicie cada intento en una nueva sesión con su propia copia de la revisión inicial. Mantenga el modelo, los permisos, las herramientas y los límites iguales. También puedes comparar dos versiones de una habilidad de esta manera. Si cambia el cliente y el modelo junto con la regla, el resultado se aplica a toda la configuración. Para aislar la regla, repita la comparación con el mismo cliente y modelo.

Guarde la comparación como un registro de ejecución Markdown, por ejemplo, `md_protocols/20261210T140000Z-harness-eval-codex.md`. Para cada tarea, registre cuántos intentos pasaron la aceptación del total, con qué frecuencia tuvo que intervenir y el costo de todos los intentos, incluidos los fracasos. Si las correcciones de búsqueda se vuelven más confiables, pero una edición de ayuda ahora desencadena ejecuciones innecesarias, reduzca la redacción de la regla. Repita la comparación en una tarea que no utilizó para ajustarla. [Evaluación de flujos de trabajo de agentes](https://www.anthropic.com/research/demystifying-evals-for-ai-agents)

!!! result-check "Cómo verificar el resultado"
    Por tarea, compara la tasa de aceptación, las intervenciones humanas y el coste de todos los intentos. Analiza los casos que empeoraron.

Continúe hasta el [Comprobación de búsqueda automatizada](#agent-script-parity), luego [Convierte los scripts del agente en controles reutilizables](#agent-harness-growth). Si su agente necesita un servicio externo, consulte [Los permisos del operador](#agent-tool-identity).
