# Cómo desarrollar una funcionalidad en varias sesiones con un agente {#agent-multi-session}

!!! principle "Principio de ingeniería"
    Supongamos que un agente crea tablas de base de datos, escribe la API y informa que la función está 80 % completa. Los usuarios aún no pueden ejecutar ninguna tarea. **Divide el trabajo en escenarios, de modo que cada uno produzca un resultado que pueda observarse.** Después de cada avance, el equipo puede utilizar una versión funcional del sistema para decidir qué hacer a continuación.

Considera el desarrollo del procesamiento en segundo plano de los videos. El usuario carga el video, inicia el proceso de codificación y luego descarga el resultado más tarde. El procesamiento dura unos minutos. Durante este tiempo, el usuario puede cerrar su navegador, y el servicio de procesamiento puede ser reiniciado. Esta función puede ser asignada a un agente durante varias sesiones. Es importante que la finalización de cada paso pueda determinarse sin que se guarde ningún historial de diálogo.

```{.text .ascii-diagram role="img" aria-label="Registra la revisión y el escenario verificados después de cada hito. El siguiente agente repetirá el escenario e investigará cualquier discrepancia antes de realizar cambios."}
Caso especificado -> Versión funcional -> Resultado de la prueba
                                           |
                                           v
                                 Nueva sesión del agente
                                           |
                              Repetir el caso aceptado
                                /                     \
                      Coinciden                   Difieren
                               |                     |
                         Siguiente fase     Revisar código y datos
```

## Cómo definir el alcance de cada incremento funcional {#agent-feature-milestones}

Elige una prueba rápida para cada incremento de datos, y especifica [cuándo probar todo el sistema](#agent-affected-tests). Por ejemplo, se puede probar la adición de un video a la cola de forma independiente. Antes de lanzar el producto, también verifique que el usuario pueda descargar su propio video procesado.

Los desarrolladores pueden dividir el trabajo entre diferentes componentes: el sistema de almacenamiento de videos, la API, el manejo de colas y la página web para cargar los videos. Esto facilita la distribución de las tareas. Para fines de aceptación, otra división es más útil. En cada línea de la especificación, debe quedar claro qué nuevas funciones están disponibles para el usuario y cómo se pueden confirmar los resultados.

| Incremento | Lo que ya puedes probar | ¿Qué tipo de fracaso puedes detectar? |
| --- | --- | --- |
| Añadir un trabajo a la cola | El usuario envía el video, y ve el identificador y el estado «En cola» después de actualizar la página. | Había un mensaje de confirmación en la página, pero el servidor perdió la tarea. |
| Ejecutar el controlador | En el video corto, puedes ver el inicio del procesamiento y cómo se pasa al estado de «Completado». | La tarea ya ha sido escrita, pero el procesador aún no la recibe. |
| Guardando el resultado | Después de reintegrarse al sistema, el usuario descarga y abre el archivo completado. | El resultado se almacenó únicamente en la carpeta temporal del proceso. |
| Errores y intentos de corrección | Después de un fallo temporal, se puede ver un intento de reintento. Si el formato no es correcto, esto indica la razón del fallo. | Repeticiones infinitas, o varios resultados de la misma operación. |
| Cancelación | Para las tareas que están en la cola y que ya están siendo procesadas, se ha verificado que el comportamiento coordinado es adecuado. | El controlador publicó el resultado después de que se confirmara la cancelación. |
| Observabilidad | Basándose en el identificador de la tarea, el desarrollador puede determinar el tiempo de espera y las razones de la interrupción. | El mal funcionamiento es visible para el usuario, pero no se puede investigar. |

En cada paso, determinar el escenario en el que la acción no puede completarse. Por ejemplo, si un usuario no tiene ninguna tarea, se mostrará una lista vacía. Si ocurre un error al obtener la lista, se mostrará un mensaje que indique el error. Si, en lugar de un mensaje, se muestra una pantalla vacía, el usuario podría pensar que el proceso de descarga falló, y podría intentar cargar el video nuevamente.

Este es un ejemplo de los límites de la aceptación. Es útil tener un registro mínimo de los eventos desde la primera etapa. El panel de diagnóstico puede completarse más adelante. Hasta que el codificador real esté conectado, es aceptable reemplazar el controlador por una versión de prueba, siempre y cuando las especificaciones indiquen claramente que la calidad de la salida final aún no ha sido verificada.

**Qué almacenar entre sesiones.** En la especificación `md_specs/video-jobs.md`, especifica el estado, las dependencias, los datos de prueba y un enlace al resultado de la última comprobación para cada escenario. Si la API devuelve un estado, pero ese estado aún no está visible en la pantalla, entonces simplemente registre ese estado también. Esto es más preciso que marcar toda la tarea como «completa» para el siguiente agente.

!!! result-check "Cómo comprobar el resultado"
    Selecciona el primer incremento y proporcione una breve demostración. El usuario envía la solicitud, cierra la pestaña, vuelve a abrir la lista y encuentra la tarea con el mismo identificador. Si el comando solo permite mostrar la tabla en la base de datos, entonces la parte del primer paso que se realiza en el lado del usuario sigue estando abierta.

## Cómo iniciar una conversación nueva con un agente {#agent-next-milestone}

!!! principle "Principio de ingeniería"
    La aceptación se aplica a una versión específica del código fuente. **Antes de continuar, ejecuta nuevamente el último escenario aceptado con los mismos datos.** Esto le ayuda a distinguir los problemas relacionados con la transferencia de datos de los efectos de los nuevos cambios.

Supongamos que ayer fue posible agendar la tarea. Hoy, el desarrollador necesita ejecutar el handler. En el nuevo cuadro de diálogo, es suficiente proporcionar la ruta hacia la especificación, el protocolo de la sesión anterior, el número de versión y el script más inacabado.

> Verifica que, después de actualizar la página, el video enviado permanezca en la cola con el mismo identificador. Si el resultado coincide con el protocolo establecido, entonces adjunte el controlador para el video de prueba. Por ahora, dejen de lado los intentos de cancelación y reintentos. Muestra cómo la colocación del video en la cola, la ejecución del controlador y el estado en la pantalla están relacionados entre sí.

Si el escenario anterior no funciona hoy, deja de desarrollar la nueva fase. Compara las versiones del servicio y de la aplicación web, el script de prueba, el estado de la cola y los ajustes del entorno. Por ejemplo, si el handler ya está habilitado en el nuevo entorno, el script de prueba puede procesarse hasta que la página se actualice. Para replicar la experiencia original, es necesario pausar temporalmente el handler en un entorno de prueba aislado.

Al trabajar con varios agentes al mismo tiempo, es necesario coordinar los estados de las tareas y las transiciones permitidas entre ellas de antemano. Por ejemplo, si un agente considera cancelar la acción final, mientras que otro permite que el manejo del proceso se realice posteriormente con el estado «Completado», ambas partes pueden pasar pruebas de forma independiente. Sin embargo, cuando estos elementos se combinan, pueden surgir problemas. Si el desarrollador no puede responder inmediatamente a las preguntas relacionadas con la cancelación, [establece un punto de interrupción para la operación autónoma](#agent-autonomy).

Antes de lanzar la versión final, vuelve a verificar todos los escenarios que se han implementado en una versión final. Si varios agentes están trabajando en una función simultáneamente, [Verificar cómo han cambiado las relaciones entre los componentes](#agent-system-understanding). Cuando las soluciones alternativas están disponibles, [evaluar si es hora de dejar de agregar funciones](#agent-code-entropy). [Experiencia en la organización del trabajo a largo plazo con los agentes](https://www.anthropic.com/research/effective-harnesses-for-long-running-agents)

!!! result-check "Cómo comprobar el resultado"
    En la etapa de confirmación para cancelar la solicitud, envíe dos tareas diferentes. Espera la confirmación de que una de ellas ha sido cancelada. Asegúrate de que la segunda tarea se haya completado y de que su resultado esté disponible. Luego, reinicie la aplicación y abre la lista nuevamente. Ambos estados deberían seguir estar registrados en la lista.
