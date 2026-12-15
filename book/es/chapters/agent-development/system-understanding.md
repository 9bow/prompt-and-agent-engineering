# Cómo seguir entendiendo el sistema cuando los agentes lo modifican a gran velocidad {#agent-system-understanding data-edition-fallback="agent-entropy-routine"}

Imagina que llevas varios meses desarrollando una aplicación de calendario con ayuda de agentes. Has aceptado cada función, visto las demostraciones y leído los informes de las pruebas. Hoy, quien organiza una reunión la cambia de las 10:00 a las 14:00. El calendario ya muestra las 14:00, pero a las 09:00 un participante recibe un correo que dice «Tu reunión empieza dentro de una hora». ¿De dónde sacó la aplicación la hora anterior?

Quizá recuerdes bien el código que cambia la hora de una reunión. Lo difícil es recordar qué partes de la aplicación han empezado a usar el calendario por su cuenta en los últimos meses. Una lee la hora al abrir la pantalla, otra prepara el correo con antelación y una tercera reintenta el envío si algo falla. **Entender el sistema en su conjunto es saber dónde se toman las decisiones clave, quién usa los resultados y en qué momento dejan de ser válidos.** Los nombres de las funciones y los detalles de implementación puedes consultarlos en el código.

## Cómo unos pocos cambios pueden dificultar la comprensión de la arquitectura {#agent-system-drift}

!!! principle "Principio de ingeniería"
    Al aceptar una función nueva, sueles comprobar si hace lo que pediste. **Pregúntate también qué ha dejado de ser cierto de lo que sabías sobre el sistema.** Si pasas por alto ese cambio, puedes acabar planteando la siguiente tarea pensando en la arquitectura de la versión anterior.

En la primera versión del calendario bastaba con cambiar la hora en la agenda para reprogramar una reunión. ¿En qué momento dejó de bastar? Imagina que cada fila de la tabla corresponde a un encargo distinto que le hiciste al agente.

| Nueva función del calendario | Lo que determinó la comprobación de aceptación | Lo que ahora necesitas saber sobre el sistema: |
| --- | --- | --- |
| Editar la hora de una reunión | Al actualizar la página aparece la nueva hora. | La pantalla lee la hora del registro de la reunión. |
| Enviar un recordatorio una hora antes | Para una reunión a las 10:00, el correo llega a las 09:00. | El planificador decide cuándo ejecutar cada tarea. Guarda la hora de envío y el texto del correo en una tarea aparte. |
| Cambiar la hora desde el móvil | El navegador y el móvil muestran las 14:00. | Los dos clientes actualizan la agenda, pero la tarea que se creó antes del cambio sigue en la cola. |
| Reintentar el envío tras un fallo temporal | El correo llega al restablecerse la conexión. | Después del primer intento, el servicio puede conservar una copia del correo para volver a enviarlo. |

**¿Cuándo dejó de corresponderse tu idea del sistema con su funcionamiento real?** En cuanto se añadió el planificador. La hora de la reunión pasó a determinar el contenido y el momento de envío de un correo que se prepara con antelación. La aplicación móvil solo añadió otra forma de reproducir el problema. Si empiezas por el último cambio del cliente móvil, puedes pasar horas buscando un fallo en código que funciona bien.

Todas las pruebas de la tabla pueden pasar y aun así dejar una pregunta sin respuesta. ¿Qué ocurre con el recordatorio ya preparado si alguien cambia la hora de la reunión antes de que salga el correo? Para responder hay que relacionar las decisiones que se tomaron al implementar varias funciones.

!!! result-check "Cómo comprobar el resultado"
    Supón que a las 08:00 la persona que organizó una reunión la cambia de las 10:00 a las 14:00 de ese mismo día. El recordatorio debe enviarse una hora antes. ¿Qué pasará si solo se actualiza la agenda y el proceso de envío ejecuta la tarea original sin consultar la nueva hora? A las 09:00 saldrá el correo desactualizado. Si nadie crea otra tarea, a las 13:00 no saldrá ningún recordatorio. Comprueba qué sucede a ambas horas.

## Por qué varios agentes pueden cambiar el sistema más rápido de lo que tardas en entenderlo {#agent-review-capacity}

!!! principle "Principio de ingeniería"
    Varios agentes pueden preparar cambios en paralelo. A menudo, una sola persona tiene que averiguar cómo interactuarán. **Limita el número de cambios simultáneos en un mismo subsistema a los que el equipo pueda probar en conjunto antes de fusionarlos.**

Un agente puede encargarse de los cambios de hora y otro de los reintentos de envío sin tocar un solo archivo en común. Sin embargo, ambos tienen que decidir qué hacer con un recordatorio ya preparado. Git puede fusionar las ramas sin conflictos aunque, después del cambio de hora, un reintento envíe a los asistentes un correo con la hora anterior.

**¿Cómo surge la cola de cambios que requieren revisión?** Supongamos que, en un solo día laboral, los agentes hayan preparado seis cambios. El equipo ha logrado revisar las consecuencias de cuatro de esos cambios. Si no hubiera cambios esperando ser revisados al comienzo del día, al final del mismo habría dos cambios así. Con este mismo ritmo, después de cinco días laborales, habrá diez cambios que requerirán revisión. Este es un cálculo hipotético, asumiendo que el nivel de trabajo es igual en todos los casos. Cuando un cambio afecta las reglas generales, la cantidad de trabajo que debe ser revisado también depende del número de escenarios afectados.

**Distribuir el trabajo entre los agentes**

1. Antes de comenzar la implementación, pídele a cada agente que especifique qué datos va a leer y modificar, y qué tareas en segundo plano puede realizar. Compara los planes y soluciones en cuanto a los aspectos generales de los datos y su procesamiento.
2. Si los agentes dependen de una sola regla, entonces deben acordar esa regla para una secuencia específica de eventos. Además, es necesario determinar quién es responsable de verificar la coordinación entre los componentes en la versión común del código.
3. Dado que el proceso de coordinación aún no está completado, asigna tareas independientes a los agentes. Por ejemplo, un agente puede ser responsable de determinar cuánto tiempo se conservan los mensajes con fines de reutilización, mientras que otro agente puede ser responsable de recopilar ejemplos de reuniones transferidas de diferentes clientes.
4. Si la cola de cambios no revisados sigue creciendo, es necesario completar las revisiones de aquellos cambios en los que otros agentes ya están planeando trabajar. La creación de nuevas tareas dependientes aumentará la cantidad de trabajo que debe ser procesado.

!!! result-check "Cómo comprobar el resultado"
    Imagina que un agente cambia el color de los títulos del calendario, otro cambia la hora de recordatorio, y otro más cambia las reglas para reenviar los mensajes. ¿Qué dos tareas requieren verificación conjunta? El cambio de la hora de recordatorio y el reenvío del mensaje deben ser verificados juntos. ¿Está permitido reenviar un correo electrónico que se preparó según el horario antiguo? El cambio del color de los títulos puede realizarse por separado, siempre y cuando no afecte el funcionamiento del calendario.

## Señales de que estás perdiendo la visión de conjunto del proyecto {#agent-understanding-signals}

!!! principle "Principio de ingeniería"
    El nombre de una clase que ha sido olvidado puede encontrarse fácilmente utilizando un editor. **Presta atención a los errores repetitivos en sus predicciones respecto a las consecuencias de los cambios.** Estos errores ayudan a determinar qué partes de la arquitectura necesitan ser estudiadas nuevamente.

Antes de discutir la próxima tarea con el agente, escribe una breve predicción. ¿Qué componentes, en su opinión, necesitan cambiar? ¿Qué datos se mantendrán después del reinicio? ¿Qué escenarios anteriores podrían dejar de funcionar? Revisen el plan del agente y identifiquen las diferencias más significativas en el código original.

| Lo que notas | ¿Qué preguntarte a ti mismo? | ¿Por dónde empezar a comprobar? |
| --- | --- | --- |
| Has pedido una vez más al agente que cree una función que ya existe en otra sección de la aplicación. | ¿En qué otro lugar el usuario obtiene los mismos resultados? | Asigna las acciones del usuario a comandos, llamadas a API y tareas en segundo plano. |
| Al ajustar una configuración, a menudo se requieren cambios inesperados en varias otras áreas. | ¿Qué componentes almacenan sus propios valores de configuración? | Averigua quién lee el valor cuando se inicia el proceso, y quién lo lee cada vez que se realiza una solicitud. |
| No se puede explicar por qué eliminar el módulo antiguo es peligroso. | ¿Quién más depende de él, además de la aplicación principal? | Verifica los clientes lanzados, los horarios y los métodos para leer los archivos. |
| Al estimar el esfuerzo que requiere una tarea, sueles pasar por alto los mismos pasos. | ¿Qué obligaciones has omitido tener en cuenta hacia otras componentes? | Compara el plan inicial con los cambios reales y las razones de dichos ajustes. |

**Cómo distinguir entre la falta de comprensión y la complejidad excesiva en términos de la funcionalidad del agente.** Pide un caso mínimo que requiera modificaciones inesperadas. Por ejemplo, el agente sugiere agregar una tabla para los relojes. Si el reloj ya está almacenado en el perfil del participante, pregunta qué diferencia al reloj de la reunión del reloj del participante. La respuesta puede revelar nuevos requisitos para el producto, o puede conducir a la reimplementación de los mecanismos existentes.

!!! result-check "Cómo comprobar el resultado"
    Elige una de las discrepancias entre la previsión y el plan. Termina el análisis con una conclusión que pueda ser verificada. Por ejemplo: «Pensé que cambiar los ajustes afectaría inmediatamente todas las tareas. Las tareas en la cola todavía tienen los ajustes anteriores. Compararé la tarea creada antes del cambio con la nueva tarea». Solo la diferencia en el número de archivos que fueron modificados no explica la razón de esta discrepancia.

## Cómo mantener un mapa de componentes y decisiones de arquitectura {#agent-architecture-map}

!!! principle "Principio de ingeniería"
    La lista de catálogos se vuelve obsoleta rápidamente cuando los archivos se mueven de un lugar a otro. **En el mapa del sistema, marca las responsabilidades de cada componente, la dirección de la transferencia de datos y los lugares donde se almacenan los datos para su uso futuro.** Con tal mapa, puede evaluar las consecuencias de una nueva tarea antes siquiera de leer los detalles de implementación.

Es especialmente útil marcar el **momento en que se leen los datos**. Las dos componentes pueden recibir sus horarios de inicio desde el mismo cronograma. Si la pantalla muestra la hora en que la tarea comienza al abrirla, y el planificador copia los datos al crear la tarea, entonces, después de transferir la tarea a otro dispositivo, es posible que aparezcan horarios diferentes.

```{.text .ascii-diagram role="img" aria-label="La pantalla lee el horario actual al abrirla. Al crear un trabajo, el planificador guarda la hora de envío y el mensaje. Más tarde, el controlador recibe esa información de la cola de procesamiento."}
                          +--> Pantalla al abrirla
Agenda de reuniones ------+
                          +--> Planificador al crear la tarea
                                           |
                                  Hora de envío y texto
                                           v
                                       Cola de tareas
                                           |
                                           v
                                    Proceso de envío
```

**¿Qué se debe actualizar junto con el código?** En proyectos pequeños, es suficiente tener una página en el repositorio (por ejemplo, `docs/architecture.md`). En proyectos más grandes, es importante mantener un resumen de las interconexiones entre los subsistemas. Los detalles pueden incluirse en los documentos de los módulos correspondientes.

- **Handler.** ¿Qué decisión toma el componente, y dónde se encuentra en el código? Por ejemplo, el scheduler calcula el tiempo de entrega, mientras que el handler envía el correo electrónico al servicio de correo.
- **Conexión.** ¿Quién es responsable de la transmisión de datos, quién recibe los datos y qué queda después de que la solicitud se completa? Indica si se trata de la cola de espera, el archivo guardado o una copia local de los datos.
- **Razón de la decisión.** ¿Por qué el equipo eligió esta opción? ¿Qué alternativas se rechazaron? En qué condiciones se debe reevaluar esta decisión? Por ejemplo, el texto existente puede mantenerse, de modo que el remitente pueda seguir trabajando sin tener acceso al cronograma. Al programar reuniones, es necesario decidir cómo manejar las tareas obsoletas.
- **Confirmación.** ¿Qué tipo de pruebas u observaciones se pueden utilizar para verificar el comportamiento descrito? Marca el comportamiento deseado por separado, si actualmente solo existe en las especificaciones.

**Ejemplo de una regla para el archivo `AGENTS.md`.** Cuando aparece una nueva fuente de datos, una operación de fondo o un consumidor, se debe pedir al agente que muestre qué ha cambiado en las relaciones entre los componentes. En el caso de cambios simples en el nombre de las variables, es suficiente verificar que las referencias al código se hayan conservado.

> Si cambias las interacciones entre los componentes, muestra cómo los datos se transmitían en el pasado y cómo se transmitirán en el futuro. Indica qué componentes toman decisiones de forma independiente ahora, dónde se almacenan las copias de esos datos, y qué factores determinan su relevancia. Actualiza las secciones relevantes del diagrama del sistema. Proporciona una referencia al código y las formas de verificar cada nueva conexión.

!!! result-check "Cómo comprobar el resultado"
    Según el esquema del calendario, busca el camino por el cual el controlador recibe información sobre la reprogramación de una reunión que ya está programada. No existe tal camino en el esquema. Esta es una buena oportunidad para verificar si la tarea en la cola se ha actualizado, o si el controlador lee el calendario por sí mismo. La ausencia de una flecha en la documentación no significa necesariamente que no exista un mecanismo para esta funcionalidad en el programa.

## Cómo hacer inventario de un proyecto con agentes {#agent-system-inventory}

!!! principle "Principio de ingeniería"
    A lo largo de varias versiones, el equipo logró cambiar la forma en que se ejecutaba una función específica en diferentes partes del proyecto. **Compara la versión más reciente, cuya implementación es fácil de entender, con la versión actual. Asigna a los agentes la tarea de investigar de manera independiente diferentes aspectos del mismo escenario.** Los resultados de sus investigaciones pueden compararse basándose en datos específicos y las acciones realizadas por los usuarios.

Realiza una verificación antes de agregar un nuevo cliente, transferir un subsistema a otro equipo, o después de una serie de cambios cuyas consecuencias ya no puedes predecir con precisión. Empieza por la función en la que podría haber un error que tenga consecuencias graves para el usuario. En el caso de un calendario, esto podría implicar el envío de recordatorios después de que las reuniones se muevan o se cancelen. Si no hay mapas del sistema disponibles, empieza por [restaurar uno de los escenarios](#agent-rebuild-understanding).

**Prepara las condiciones generales.** Especifica dos versiones del código original, las configuraciones bajo las cuales la función está activada, y un ejemplo para todos los participantes. En un sistema con múltiples servicios, registra las versiones de cada servicio. Asigna agentes para llevar a cabo la investigación, sin ningún tipo de modificación. De lo contrario, un agente podría cambiar el comportamiento que otro agente todavía está estudiando.

| Área que debe ser investigada | Tarea para el agente | ¿Qué debería contener el informe? |
| --- | --- | --- |
| Funcionalidad | Encuentra todas las formas de modificar la reunión, incluyendo la importación y las operaciones de fondo. | Acciones realizadas por el usuario y operaciones automáticas, con indicaciones de dónde comienzan. |
| Dependencias | Indica quién está leyendo el contenido de la reunión, y dónde se almacenan las copias de esa información. | Lista de usuarios, con la hora en que leyeron y el método utilizado para actualizarse. |
| Duplicación parcial | Compara cómo los controladores deciden cuándo enviar un correo electrónico. | Un ejemplo en el que dos soluciones difieren entre sí, junto con información sobre si tales diferencias son permitidas. |
| Complejidad innecesaria | Para cada nueva capa, encuentra una tarea que no puede resolverse sin esa capa. | Una obligación confirmada o una pregunta abierta en relación con la simplificación |
| Cambios arquitectónicos | Compara las rutas de datos en las dos versiones, y explica qué nuevas relaciones han surgido. | ¿Qué ha cambiado en las responsabilidades de los componentes, y en qué etapa? |
| Intención de diseño y documentación | Verifica los requisitos originales, el diagrama del sistema y el comportamiento actual del sistema. | Separa las discrepancias con los requisitos y la información obsoleta en la documentación. |

Para un proyecto pequeño, estas preguntas pueden abordarse de forma secuencial, con solo un agente involucrado. En un enfoque paralelo a la investigación, se pide a cada agente que primero escriba sus hallazgos. Luego, se le pide que verifique las áreas en cuestión en una versión de la aplicación. La conclusión general debe explicar por qué los hallazgos coinciden o no coinciden entre sí.

**Cómo resolver esta discrepancia.** Un agente informa que, al mover una cita, se actualiza el recordatorio. Otro agente encuentra el texto antiguo en la cola de procesamiento. Ambos resultados pueden ser correctos. Por ejemplo, el planificador ya ha creado una nueva tarea, mientras que la tarea antigua sigue en la cola hasta que se verifique su validez. Para determinar si ambas mensajes serán procesados, es necesario saber qué tareas es responsable el manejador de procesarlas.

!!! result-check "Cómo comprobar el resultado"
    Para cada hallazgo importante, indica la observación, las consecuencias y la solución propuesta por el equipo. Si ve dos entradas en la lista, pero aún no ha comprobado cuál de ellas está realmente en ejecución, deja abierta la cuestión de las entregas duplicadas. La presencia de dos entradas no significa necesariamente que el código relacionado con las entregas duplicadas deba eliminarse.

## Cómo volver a entender un sistema que ha crecido {#agent-rebuild-understanding}

!!! principle "Principio de ingeniería"
    Si has participado en manifestaciones durante mucho tiempo, incluso un diagrama detallado proporcionado por el agente puede ser difícil de verificar. **Recrea tu comprensión de la estructura del proyecto basándote en un escenario específico. Luego, determina qué otras funciones dependen de las soluciones que se han identificado.** Así, cada conexión adicional tendrá una base verificable para su verificación.

1. **Escribe su versión de lo que ocurrió antes de contactar al agente.** Para programar una cita, indica dónde se necesita cambiar la hora, qué tipo de correo electrónico espera recibir y qué componentes aún no puede identificar.
2. **Selecciona un objeto que pueda ser rastreado.** Por ejemplo, una reunión con el número 42. Pídele al agente que encuentre todas las tareas relacionadas con esa reunión, incluyendo aquellas que fueron canceladas y aquellas que fueron reprogramadas. Una sola reunión puede tener múltiples tareas asociadas a ella. Por lo tanto, asegúrate de distinguir entre el número de la reunión y el número específico de la tarea.
3. **Compara la secuencia real con la previsión.** Para cada evento, busca una base en el código y una confirmación de su ocurrencia (por ejemplo, un registro del resultado de la prueba). Marca el primer punto de discrepancia.
4. **Determina el origen de la solución.** A través de la historia de Git, encuentra el cambio que condujo al surgimiento de la segunda forma de enviar archivos. Compara este cambio con la descripción de la tarea y las pruebas de esa época. Si la razón no está claramente documentada, pregúnteles al equipo o déjelos como una hipótesis.
5. **Verifica las funciones vecinas.** ¿Quién más cambia la hora de la reunión? ¿Cómo se relacionan la reprogramación, el cancelamiento y el reenvío de mensajes? ¿Dónde más se utiliza la misma cola de espera? Agrega las conexiones confirmadas al mapa.
6. **Prueba tu comprensión en una situación nueva.** Antes de intentarlo realmente, predecina el resultado. Pide al agente que reproduzca la secuencia de acontecimientos y vuelve a la situación real, sin dar ninguna indicación sobre lo que esperas que ocurra.

**Explicación en papel.** Imagina que, después de una queja sobre los recordatorios antiguos, el equipo ha cambiado el calendario. Para simplificar, asumimos que hay un solo participante y un solo recordatorio por reunión. Todos los horarios están indicados en la misma zona horaria. Al mover una reunión, el planificador crea una nueva tarea y guarda su número en el calendario. Ahora, el responsable de procesamiento verifica si el número de la tarea recibida coincide con el número actual en el calendario antes de enviarla. El envío solo está permitido cuando hay coincidencia. En este ejemplo, asumimos que el calendario permanece inalterado durante el proceso de verificación y envío.

Sigue el registro para seguir el destino de cada tarea. ¿En qué momento podemos determinar que no se debe enviar un correo electrónico antiguo? ¿Qué información se necesita para confirmar la entrega del nuevo correo electrónico?

| Tiempo | Eventos en el registro de la ejecución de la prueba |
| --- | --- |
| 07:30 | La reunión 42 está programada para las 10:00. El sistema crea el trabajo de recordatorio 81 para las 09:00 y lo registra en el horario. |
| 08:00 | La reunión se llevará a cabo a las 14:00. El sistema crea la tarea número 92 para las 13:00 y actualiza el horario para indicar que la tarea número 92 es la más importante. |
| 09:00 | El controlador recibe el trabajo número 81. El horario indica que el trabajo número 92 está listo. |
| 13:00 | El controlador recibe el trabajo número 92. El horario sigue indicando que se trata del trabajo número 92. |

El trabajo número 81 se volvió obsoleto a las 08:00. Al verificar cada trabajo en comparación con el horario establecido, el procesador de datos omite el trabajo número 81 a las 09:00 y intenta enviar el correo electrónico correspondiente al trabajo número 92 a las 13:00. Recibir un trabajo de la cola, pasar el correo electrónico al servicio de correo y entregarlo al destinatario son tres eventos distintos. Para confirmar la entrega, se necesita evidencia adicional, como la llegada del correo electrónico a una bandeja de entrada de prueba.

!!! result-check "Cómo comprobar el resultado"
    Cambien una condición. Supongamos que el organizador cancela la reunión a las 12:00 y que en el horario ya no se indica ningún ID de trabajo. A las 13:00, el controlador debería saltar el trabajo número 92. En caso de una falla temporal, verifiquen por separado si el controlador vuelve a verificar el ID del trabajo durante el reintento. Si la cancelación ocurre después de esta verificación, determina qué tan tarde el sistema garantiza que la cancelación tendrá efecto.

## Cuándo reducir el ritmo de desarrollo y cómo retomar las nuevas funcionalidades {#agent-development-pace}

!!! principle "Principio de ingeniería"
    Cuando nuevos consumidores se conectan a un subsistema, se vuelve más costoso cambiar su comportamiento. **Antes de expandir un subsistema, verifica si puede predecir las consecuencias de cualquier modificación posterior para sus consumidores. Si no es posible, aborde primero el problema específico que se presenta.** A veces, basta con mejorar la documentación; otras veces, son necesarias correcciones en el código.

| Situación | Cómo dividir el trabajo | ¿Cuándo comenzará la próxima función? |
| --- | --- | --- |
| ¿Entiendes quién toma las decisiones y quiénes dependen de esas decisiones? | Seguir haciendo pequeños cambios, cada uno de los cuales sea autónomo. | Tanto los nuevos como los comportamientos anteriores han sido confirmados en una sola versión. |
| El esquema está desactualizado, pero su funcionamiento real cumple con los requisitos necesarios. | Aclara el mapa y agrega el ejemplo faltante del proceso de verificación. | Otro desarrollador puede explicar y verificar la transición disputada, basándose en el mapa. |
| Varios agentes interpretan una regla de manera diferente. | Pausen los cambios dependientes, acuerden las reglas y verifícalas en la versión combinada. | Todos los escenarios que se mencionan siguen un conjunto de reglas acordadas. Las diferencias entre estos escenarios están claramente justificadas. |
| Después de cada corrección del error, el objeto se devuelve por un camino diferente. | Reserva tiempo para investigar las causas comunes y [Verificación de duplicados](#agent-growth-duplicates). | La razón es conocida. La solución se ha aplicado a todos los métodos que se vieron afectados por este problema. La prueba sigue detectando el mismo error que existía antes. |

**Cómo alternar entre el desarrollo y la estabilización.** Antes de comenzar el desarrollo de una nueva función, identifica las soluciones generales en las que se basa esa función. Después de que la función sea aceptada, actualiza las relaciones que han cambiado en el mapa. Antes de conectarse con el siguiente usuario, verifica las interacciones entre las funciones que ya han sido lanzadas. Elige la profundidad de la verificación según las consecuencias de cualquier error. Un número fijo de tareas entre las revisiones no tiene en cuenta la diferencia entre cambiar la firma y tener un segundo modo de enviar correos electrónicos.

Supongamos que el equipo quiere agregar recordatorios a la aplicación móvil. Todavía no se sabe cómo el sistema maneja las tareas que ya no son actuales. Por lo tanto, puede preparar la apariencia de la notificación utilizando datos de prueba. La conexión a los datos reales debe posponerse por ahora. Primero, determina dónde se verifica la validez del recordatorio y si esta regla se aplica en casos de recordatorios repetidos. Luego, decide si el canal móvil puede utilizar el mismo mecanismo.

!!! result-check "Cómo comprobar el resultado"
    Antes de continuar con el desarrollo, selecciona un caso que falte en el informe del agente. Supongamos que el organizador reprograma una reunión dos veces antes de que se envíe el primer recordatorio. Si la reunión requiere un solo recordatorio, solo debería estar activo el recordatorio más reciente. Muestra dónde el programa toma esta decisión y qué observación podría refutar su predicción. Si su predicción falla, encuentra la discrepancia entre los requisitos, el mapa y el comportamiento del programa. Si la comprobación es positiva, decide [si la característica necesita otro cambio](#agent-good-enough). Para los defectos recurrentes, [investigue cómo se acumulan las inconsistencias en el código](#agent-code-entropy).
