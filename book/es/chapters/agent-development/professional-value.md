# ¿Qué valor aporta un profesional de la ingeniería en la era de la IA? {#agent-professional-value data-edition-fallback="book-conclusion"}

Supongamos que dos desarrolladores tienen la misma tarea y acceso al mismo modelo. Cada mañana, el personal descarga un gran conjunto de resultados una y otra vez. El gerente quiere que la exportación funcione dos veces más rápido. Un desarrollador logra completar la tarea en un día. El otro pasa la mañana con las personas que utilizan el informe y regresa con una propuesta para cambiar la tarea en sí.

¿Cuál de ellos contribuyó más? Por ahora, solo sabemos qué hizo cada uno de ellos. Para responder a esta pregunta, necesitamos saber por qué las personas necesitaban exportar datos, qué limitaciones tiene el sistema y qué ha cambiado en el funcionamiento del laboratorio.

## ¿Qué decisiones siguen correspondiendo a la persona que desarrolla el software? {#agent-value-decisions}

!!! principle "Principio de ingeniería"
    **Identifica qué decisión quiere tomar el usuario con ayuda del programa y cómo se relaciona con el cambio que pide. Compara en qué le ayuda cada opción y qué errores nuevos podría provocar.**

Volvamos al ejemplo del laboratorio. Cada mañana, los empleados revisaban las exportaciones de ayer y hoy. Estaban interesados en saber qué resultados se habían obtenido, qué problemas se habían resuelto y qué problemas se habían dejado sin solución. Incluso la exportación inmediata seguía proporcionándoles suficiente trabajo, en comparación con las dos tablas. Además, el archivo completo era necesario también para otro departamento, que lo utilizaba para realizar comparaciones mensuales.

**Opciones para discutir con el agente y los usuarios**

| Opción | Beneficio para los usuarios | Lo que el ingeniero necesita descubrir |
| --- | --- | --- |
| Acelera la exportación completa. | Todos los que reciben el archivo esperan menos tiempo. | ¿Cuánto tiempo se pierde esperando y cuánto se dedica a la comparación manual? |
| Enumera los cambios realizados en las últimas 24 horas. | El personal puede ver los cambios recientes de inmediato. | ¿Quién notará la corrección hecha el viernes, si el empleado regresa el lunes? |
| Muestra los cambios realizados en la última comparación confirmada. | El trabajo puede reanudarse después de una interrupción. | ¿Quién verifica si los resultados devueltos son precisos? Y, ¿cómo se pueden corregir las verificaciones incorrectas? |

**Lo que reveló el ensayo.** El desarrollador y el personal del laboratorio colocaron dos impresiones una al lado de la otra. Alguien había corregido una fila y eliminado otra en la tabla más reciente. Las impresiones mostraban que una fila había desaparecido, pero no podían determinar por qué. Quizás alguien había retirado un resultado o cambiado el filtro de exportación. Comparar archivos sin tener acceso a los registros de retiro puede generar alertas falsas.

Luego, el ingeniero preguntó dónde se almacenaban las revisiones y quién tenía derecho a acceder a ellas. Dado que la fuente del problema aún no ha sido encontrada, se puede mostrar una lista de discrepancias, marcadas con la etiqueta «La causa requiere una investigación más detallada». La decisión sobre si esto es suficiente para el trabajo de la mañana se toma en conjunto con los empleados del laboratorio. Si no se permite saltar las revisiones, el equipo continuará realizando las comprobaciones obligatorias hasta que se determine un nuevo método.

El agente puede ayudarte antes de que escribas una sola línea de código. Pídele que rastree el origen de cada fila de la exportación y averigüe en qué casos queda fuera del archivo. Después, pídele que busque un contraejemplo que refute tu propuesta.

> Supongamos que mostramos los cambios desde la última revisión confirmada. Identifica tres situaciones en las que un usuario podría pasar por alto un problema o llegar a una conclusión equivocada. En cada caso, distingue lo que puedes deducir del código de lo que hace falta averiguar con los usuarios. Propón cómo comprobar uno de los casos sin modificar el sistema en producción.

**¿Cuándo es apropiado seguir la solicitud original?** Imaginemos otro laboratorio donde el programa compara automáticamente los archivos, y los destinatarios tienen que esperar a que se complete el proceso de exportación. En este caso, acelerar el proceso de exportación puede ser más beneficioso que crear una nueva pantalla para mostrar las diferencias. También es útil poder abandonar una idea personal, ya que esto ahorra tiempo y tiene en cuenta las condiciones reales.

!!! result-check "Cómo comprobar el resultado"
    Supongamos que, el viernes, el técnico de laboratorio abrió la lista de cambios, pero no tuvo tiempo de comprobarlos. El lunes, la lista está vacía. ¿Qué solución se necesita encontrar en el código? Es necesario determinar cuándo el programa debe recordar qué cambios han sido verificados por el técnico. Si esto es suficiente, entonces los cambios que no han sido verificados pueden eliminarse de la lista. Prueba estos dos escenarios por separado: cuando se sale antes de que se confirme el resultado, y cuando se realiza una verificación completa.

## Cómo demostrar tu contribución y elegir en qué mejorar {#agent-value-evidence}

!!! principle "Principio de ingeniería"
    **Cuando una decisión es importante, documenta la solución elegida, por qué la elegiste, qué resultados observaste y qué dudas quedan.** Meses después, esas notas te ayudarán a decidir en qué circunstancias conviene revisar la solución o modificarla.

Supongamos que el laboratorio ha aceptado realizar la prueba de la lista preliminar de diferencias. El personal sigue comparando los resultados con el conjunto completo de datos. El equipo mide el tiempo que se tarda desde el inicio del proceso hasta que se completa la verificación de las comparaciones. Esto incluye también el análisis de las filas que son objeto de disputa. Los números que se indican a continuación son ficticios.

| Durante más de cinco días laborales | Flujo de trabajo anterior | Con la nueva lista… |
| --- | ---: | ---: |
| Comparaciones completadas | 20 | 25 |
| Tiempo total dedicado al personal | 200 minutos | 175 minutos |
| Tiempo promedio por comparación | 10 minutos | 7 minutos |

La diferencia observada es de tres minutos por comparación. ¿Podemos realmente decir que esta función ahorra el 30 % del tiempo? De hecho, el tiempo promedio para ambos grupos difiere en un 30 %. Pero en la segunda semana, podría haber habido menos correcciones por comparación. Es necesario comparar el volumen y la complejidad del trabajo, así como el número de errores y mensajes falsos. Para probar esto, se pueden proporcionar a los participantes conjuntos de datos comparables con cambios conocidos, y el orden en el que se presentan estos datos puede cambiarse de dos maneras. También es necesario tener en cuenta el tiempo requerido para preparar y mantener la función.

**Cómo describir tu contribución al proyecto**

- **Lo que se descubrió.** De las dos imágenes de los datos, no es posible determinar la causa del desaparecimiento de los resultados. Es posible que los empleados hayan malinterpretado el cambio en el filtro como una revisión.
- **¿Qué solución se propuso?** Se sugirió que se destacaran las diferencias, separadamente de las razones que las causaban. Esto también permitiría una revisión completa de la situación, así como tomar en consideración la confirmación proporcionada por el empleado.
- **Lo que el equipo ha verificado:** en los ejemplos preparados, fue evidente la diferencia entre una revisión y los cambios en el filtro. Durante la ejecución piloto, se midió el tiempo de procesamiento. Los efectos a largo plazo todavía necesitan ser evaluados.
- **¿Qué pueden usar los colegas?** Hemos guardado dos conjuntos de datos que presentan los mismos síntomas externos, pero causas diferentes. Hemos añadido estos datos al «test» para la próxima versión del proceso de exportación.

Cuando se rechaza seguir con mejoras peligrosas o innecesarias, puede ser difícil demostrar los beneficios de dichas mejoras. Es importante tener un caso reproducible en el que la propuesta original haya dado como resultado resultados incorrectos, y documentar cómo esto afectó el proceso de toma de decisiones del equipo. Las posibles pérdidas y costes asociados con las opciones rechazadas siguen siendo estimaciones. Separa estas estimaciones de los resultados reales obtenidos con las opciones rechazadas.

**Si te preocupa quedarte atrás frente a quienes usan la IA con más frecuencia…** Elige una tarea que conozcas bien y para la que suela faltarte tiempo. Supón que en cada revisión de código tienes que localizar a mano todos los puntos donde el programa genera archivos de exportación. Pídele al agente que haga esa búsqueda en una versión del código que ya hayas revisado. Compara su lista con los puntos de llamada que conoces e intenta encontrar al menos una omisión. Si consigues una lista igual de completa en menos tiempo y sabes detectar qué se le escapa al agente, habrás ganado eficiencia. Ponlo a prueba en la próxima revisión.

**Cómo elegir el siguiente objetivo para uno mismo.** Recuerda la situación reciente en la que esperaste la orientación de un colega experimentado. Si ese colega identificó un requisito oculto, observa el comportamiento del usuario junto con él. Si puedes identificar las razones a partir de los registros de acceso, intenta implementar un enfoque similar por tu cuenta. Si has desarrollado un método de prueba que ahora es utilizado por todo el equipo, averigua cómo influyó en los cambios posteriores. En todos los casos, define claramente las acciones que deseas aprender a realizar sin tener que orientación.

Con el paso del tiempo, la forma habitual de escribir código podría cambiar varias veces más. Sigue haciendo referencia a esas dos preguntas de vez en cuando. ¿Qué soluciones están disponibles para mí gracias a este agente? ¿Qué soluciones puedo utilizar para explicar y reevaluar estas soluciones, si las circunstancias cambian mañana?

!!! result-check "Cómo comprobar el resultado"
    Imagina que, un mes después, otro desarrollador agregó un filtro de exportación. El nueva prueba detectó que la línea que estaba oculta por el filtro estaba marcada como «devuelto». ¿Qué pueden decir sobre la valía del trabajo realizado anteriormente? Existe un caso específico en el que la reutilización de esta prueba podría haber evitado errores antes de que el producto se lanzara. No está claro cuántos errores habrían ocurrido sin él, a lo largo de un año.
