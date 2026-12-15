# Cómo organizar el uso de la IA en un equipo {#agent-team-policy data-edition-fallback="agent-action-permissions"}

Consideremos el caso de un equipo que está desarrollando una aplicación de calendario. El lunes, un gerente ve que un agente logra importar los horarios en una hora. El martes, el gerente solicita la misma función para un segundo cliente antes del mediodía. El primer desarrollador utilizó datos de ejemplo y se aseguró únicamente de que el programa pudiera agregar reuniones. El segundo desarrollador tiene un archivo proveniente de un sistema en vivo. Algunas reuniones ya existen en el calendario, y los usuarios han reprogramado manualmente varias de ellas.

La frase «tenemos un agente» no nos dice nada sobre qué datos están permitidos transferir, quién será el responsable de decidir el destino de las ediciones manuales, y cuánto tiempo se necesitará para que el proceso de aceptación se complete. Es más fácil llegar a un acuerdo sobre estos temas antes de que ocurran las primeras modificaciones disputadas.

## Cómo acordar las tareas, los datos y las herramientas que se usarán con la IA {#agent-team-data}

!!! principle "Principio de ingeniería"
    **Describir la resolución a través de tareas específicas, datos, el entorno y las acciones tomadas por el agente.** Los empleados deben entender cómo proceder de acuerdo con las reglas, y con quién deben comunicarse si su situación no cae bajo estas reglas.

Vamos a volver al ejemplo de la importación del horario de reuniones. En el archivo del cliente, el equipo encontró los nombres de los participantes, sus direcciones y los temas de las reuniones que fueron cerradas. Para simular un error, basta crear dos reuniones falsas con la misma hora y diferentes identificadores. El desarrollador puede crear tales archivos manualmente, sin tener que transferir el horario original a un servicio externo.

Este ejemplo muestra acuerdo entre un equipo. La lista de los métodos permitidos y el orden en el que deben utilizarse estos métodos están determinados por la organización.

| Situación | Lo que este proyecto permite | ¿Dónde detenerse? |
| --- | --- | --- |
| Investigando el formato de importación | Utiliza un cliente coordinado, junto con diagramas publicados y archivos ficticios. | Se necesita un fragmento de código de fuente cerrada, para lo cual el cliente no ha consentido en colaborar. |
| Arreglar al importador | Cambia la copia de trabajo en el entorno de desarrollo aprobado, y ejecuta las pruebas con un banco de datos aislado. | Es necesario tener acceso a los calendarios de los usuarios, o enviar invitaciones desde el sistema. |
| Investigando un informe de un cliente | Obtén un ejemplo reproducible del miembro del personal responsable, con los datos reemplazados. | Sin el archivo de origen, el error desaparece. La persona que posee los datos elige una forma aceptable para investigarlo. |
| Preparar una versión lanzable | Crear una lista de los cambios necesarios y un plan para realizar pruebas en el entorno de prueba. | Para aplicar esto a los calendarios de trabajo, se necesita una solución separada para gestionar el proceso de emisión de documentos. |

**¿Qué incluye el contexto del agente?** El desarrollador solo puede especificar «encontrar la causa del fallo» en la solicitud. La herramienta conectada luego devolverá el contenido del archivo de registros, que contiene las direcciones de los participantes. Es necesario ver qué archivos el cliente agrega automáticamente, qué resultados las herramientas envían a los modelos, y dónde se almacenan los informes. En el comando de ejemplo, una carpeta de trabajo separada contiene únicamente los materiales permitidos. El entorno de prueba no es capaz de enviar invitaciones reales.

Junto a las [instrucciones del proyecto](#agent-repo-instructions), deja una guía breve con el ámbito de aplicación, un enlace a las reglas vigentes y los contactos de las personas responsables. Configura los límites técnicos en las herramientas y el entorno de ejecución. Si el equipo necesita excepciones constantemente, averigua qué le falta. Tal vez le resulte útil un generador común de calendarios de prueba.

!!! result-check "Cómo comprobar el resultado"
    Pídele a un colega que reproduzca el error utilizando datos ficticios. En el registro de inicio de sesión, se muestra el nombre original de la reunión cerrada. ¿Es posible transferir el registro al agente bajo las mismas condiciones que el archivo de prueba? Determina de dónde proviene ese nombre y prepara un registro válido. El permiso para un conjunto de datos no se extiende automáticamente al registro de ejecución.

## ¿Quién asume la responsabilidad cuando los agentes escriben y revisan el código? {#agent-team-ownership}

!!! principle "Principio de ingeniería"
    **Nombrar a la persona que toma cada decisión controvertida, e indicar la base sobre la cual toman tales decisiones.** Si dos agentes toman prestada una suposición errónea de la descripción de la tarea, su acuerdo mutuo dejará ese error inadvertido.

Supongamos que, al volver a importar las citas, el agente sugiere restaurar la hora del archivo. El agente-revisor confirma que, después de importar el calendario, este coincidirá con el contenido del archivo. Mientras tanto, el usuario ha movido una cita de las 10 a las 11 horas, y ya ha acordado este cambio con los participantes. ¿Quién puede decidir si está permitido cancelar tal cambio?

| Decisión | ¿Quién toma la decisión sobre este equipo? | Lo que puedes preparar con un agente |
| --- | --- | --- |
| ¿Qué cambio tiene prioridad si dos personas modifican la misma cita? | Quien esté a cargo de la función (por ejemplo, la persona responsable del producto) acuerda la regla con los usuarios. | Lista de conflictos y ejemplos de cómo queda el calendario |
| ¿Dónde aplicar la regla? | Desarrollador responsable del cambio | El camino que sigue los datos desde el momento en que se cargan en el sistema, hasta el momento en que se guardan, junto con una lista de otros métodos para importarlos. |
| Que la regla sea válida o no. | Un revisor que comprueba los resultados en comparación con los requisitos acordados | Un ejemplo independiente de un conflicto, y cómo replicarlo en un entorno de prueba. |
| Si se debe lanzar o no | Ingeniero encargado de la liberación | El protocolo de recuperación, las limitaciones conocidas y un método probado para la recuperación. |

En un equipo pequeño, una persona puede asumir múltiples roles. Es importante que, para cada tarea, se pueda determinar quién y por qué se le permitió a alguien modificar los datos del usuario.

**Cómo detener el intercambio de comentarios entre los agentes.** Supongamos que un equipo decide mantener el proceso manual de transferencia y mostrar el conflicto al usuario. Si la reunión no fue modificada manualmente, su estado se actualiza a partir del archivo. Un agente requiere una coincidencia exacta con el archivo, mientras que otro devuelve el conflicto para su procesamiento. Detén la edición automática. Proporciona un ejemplo coordinado para la tarea: «En el archivo, se transfirió manualmente a 11. Después de la importación, sigue estando en 11, y el conflicto es visible». También verifique la reunión que no fue modificada manualmente. La revisión posterior debe indicar en qué caso y qué requisito se violó.

**Evaluar la contribución de un ingeniero.** Se debe preguntar qué supuso el desarrollador, por qué eligió esa prueba y qué podría salir mal. Se comparan varias tareas de similar dificultad. Alguien que detecte un riesgo grave y escribe pruebas para todo el equipo podría realizar menos cambios esa semana. Guarda un ejemplo útil [junto con la regla](#agent-rule-adoption) y verifica si esto ayuda al siguiente desarrollador.

!!! result-check "Cómo comprobar el resultado"
    Supongamos que dos agentes han aprobado los cambios en el código para la importación de reuniones, y que todas las pruebas han pasado. Según los datos de las pruebas, parece que se crea una reunión nuevamente en cada caso. ¿Quién y qué debería ser verificado antes de volver a importar los datos? La persona responsable de la función confirma el comportamiento esperado en caso de conflictos, mientras que el revisor reproduce el proceso de recarga después de una transferencia manual. Las pruebas para la creación de reuniones dejan esta cuestión sin respuesta.

## Cómo estimar los plazos de entrega con un agente y comprobar la estimación {#agent-team-deadlines}

!!! principle "Principio de ingeniería"
    **Muestra cuál será el resultado en cada fecha límite, qué riesgos quedan y quién puede cambiar el alcance de la tarea.** Esto permite al equipo acordar un equilibrio entre la aceleración y el mantenimiento de los controles y equilibrios necesarios.

En el ejemplo de importación, el equipo tiene dos horas hasta la medianoche. El desarrollador estimó el tiempo necesario para completar el trabajo, después de examinar los archivos de referencia. Las estimaciones que se presentan a continuación asumen que una persona trabaje paso a paso, con una regla acordada para resolver conflictos y un entorno de prueba disponible.

| Etapa | Puntuación | Lo que obtiene el equipo |
| --- | ---: | --- |
| Prepara los datos y reproduce el conflicto. | 30 minutos | Un ejemplo en el que se pierde un aplazamiento manual |
| Implementa una vista previa. | 60 minutos | Informa sobre los cambios propuestos, sin anotarlo en el calendario. |
| Compara el informe con un cronograma de referencia. | 30 minutos | Vista previa verificada |
| Implementa la operación de escritura, verifica si hay repeticiones y restaure el estado al formato original. | 90 minutos | Resultados de la prueba para una copia del horario |
| Revisa los cambios y realiza las pruebas de aceptación en la etapa de preproducción. | 60 minutos | Evidencia para la decisión de lanzamiento |

**Cómo responder a la frase «Con un agente, se puede hacer en una hora».**

> En el tiempo disponible, puedo preparar los datos de prueba y comenzar el proceso de revisión. En dos horas, debería poder presentar una lista verificada de los cambios necesarios, sin tener que anotarla en el calendario. Para la versión con puntuación registrada, el tiempo total desde el inicio del trabajo es de cuatro horas y media, siempre y cuando el entorno de prueba esté disponible y la revisión se complete en el primer intento. Si solo se necesita una lista de conflictos para la hora del almuerzo, sugiero aceptarla por separado. Hasta que se complete la reimportación de los datos de trabajo, mantendremos los datos de trabajo sin cambios.

Cuando llegue el segundo ingeniero, asegúrate de que pueda comenzar a trabajar de forma independiente (por ejemplo, preparando el cronograma de trabajo). Discute con el ingeniero cuándo estará disponible. El número total de horas solo puede dividirse de manera equitativa si el trabajo en sí también se divide de forma equitativa.

**Cómo probar una herramienta antes de adoptarla en el equipo.** Elige un tipo de tarea y reúne a varias personas con distintos niveles de experiencia. Acuerda con ellas de antemano los criterios de aceptación, qué datos se pueden usar, el presupuesto y en qué casos se detendrá la prueba. Compara el [esfuerzo hasta la aceptación](#agent-team-effort), las devoluciones para corregir errores y los defectos detectados después de publicar la versión. Anota por separado quién preparó el entorno y ayudó al resto. Si una persona solo hizo tareas conocidas mientras otra aprendía a trabajar con un módulo nuevo, la diferencia de velocidad dirá poco sobre la utilidad de la herramienta.

Durante la revisión del lanzamiento piloto, decide dónde continuar trabajando, qué cambios realizar en las reglas y qué aspectos abandonar. Por ejemplo, deja la tarea de preparar los datos de prueba y verificar los conflictos al desarrollador. El desarrollador podrá decidir sobre la política de actualización. Asigna tiempo en el plan para revisar uno de los casos disputados. Sugiere que el colega que no participó en el lanzamiento piloto reevalúe la decisión basándose en los materiales del proyecto. Así, el equipo podrá ver si puede acostumbrarse al nuevo proceso sin la constante ayuda del desarrollador.

!!! result-check "Cómo comprobar el resultado"
    Supongamos que, para la hora del mediodía, el gerente solicitó que se preparara solo una revisión preliminar del cronograma. El agente ya ha preparado y registrado la entrada en el calendario. ¿Significa esto que el cronograma puede implementarse de acuerdo con el nuevo acuerdo? Se debe presentar un informe para asegurar que el cronograma permanezca sin cambios. La posibilidad de implementar la entrada ya existía antes de que el equipo tuviera tiempo de considerar las consecuencias y tomar una decisión respecto a su implementación.
