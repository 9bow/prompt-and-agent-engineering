# Cómo elegir un enfoque para una tarea con un agente {#agent-methods}

!!! principle "Principio de ingeniería"
    Una solicitud para «corregir la sincronización» podría indicar un error, una brecha en tu comprensión del sistema o una desacuerdo sobre qué debería hacer el producto. **Antes de editar el código, identifica lo que está retrasando la decisión.** Un error reproducible requiere una prueba. Una causa desconocida requiere investigación. Un requisito controvertido necesita una decisión por parte de la persona responsable del producto.

El agente puede implementar rápidamente una de las formas posibles de actuar. La importancia de esta rapidez se hace evidente durante una revisión, cuando el equipo discute primero si los requisitos son correctos. Separa estas dos preguntas de antemano: ¿Qué hace el programa ahora? ¿Qué debería hacer bajo las mismas condiciones? La respuesta a la primera pregunta suele poderse encontrar al ejecutar el programa. Para la segunda pregunta, se necesitan requisitos coordinados.

## Cuándo corregir el fallo, investigar la causa o aclarar los requisitos {#agent-method-fit}

Considera tres situaciones, y determina dónde debería comenzar un agente en cada una de ellas.

**Ocurre un error durante la reproducción.** Después de actualizar la biblioteca para importar las tablas, la aplicación pierde la última línea del archivo CSV, si el archivo termina sin un carácter nueva línea. Según lo acordado, la aplicación acepta ambas versiones del archivo. Pídele al agente que prepare dos archivos con datos idénticos, y que verifique el número y el contenido de las líneas importadas. Si la prueba detecta un error en la versión actual, se pueden tomar medidas correctivas.

**Cuando se desconoce la causa.** Imagina que una compilación en CI ha pasado de seis a dieciocho minutos. El agente propone guardar las dependencias en caché. Compara primero cuánto tardó cada etapa en dos ejecuciones realizadas en máquinas de características similares. Si los doce minutos adicionales se fueron en esperar en la cola, la caché de dependencias no reducirá esa espera.

Si la idea de usar una caché fue tuya, al pedirle al agente «Configura la caché» ya estás eligiendo la solución. Mientras no sepas qué causa la demora, [presenta tu idea como una hipótesis](#agent-design-brief) y pídele que mida cuánto se tarda en descargar las dependencias. Si la compilación y las pruebas se ejecutan en paralelo, [averigua qué paso determina cuándo recibes el resultado](#agent-cycle-timing).

Una investigación breve que ayuda a elegir entre varias opciones de diseño se conoce como *spike*. Dale al agente una pregunta, los datos disponibles y un criterio para detenerse. Por ejemplo, «Compara los registros de dos compilaciones y localiza el paso que provoca la demora. Si los registros no indican cuánto se esperó hasta que quedó libre un ejecutor de CI, señala qué mediciones faltan. Deja intacta la configuración de CI». Saber por qué faltan datos para llegar a una conclusión también es un resultado útil.

**El comportamiento debe ser acordado entre los involucrados.** Imagina que el usuario cambió la etiqueta en el teléfono sin conexión a red, y la eliminó en el ordenador portátil. ¿Qué se debe hacer después de conectar el teléfono nuevamente? Restaurar la etiqueta preservará los cambios realizados, pero también anulará la eliminación intencional. Eliminar la etiqueta en ambos dispositivos podría causar la pérdida de texto. El agente está capacitado para mostrar las consecuencias de ambas decisiones y preparar una tercera opción que preserve una copia confluida de la etiqueta. La elección debe ser tomada por el propietario del producto.

!!! result-check "Cómo comprobar el resultado"
    Después de la primera etapa, identifica qué incertidumbres se han resuelto. El desarrollador ahora cuenta con un resultado de prueba para un archivo CSV específico. También se sabe dónde ocurre el retraso en la construcción, o si existe una regla acordada para resolver los conflictos. Si el agente solo envió una lista de archivos que han sido modificados, entonces la pregunta original podría seguir sin respuesta.

## Cómo combinar métodos de desarrollo en una tarea con un agente {#agent-method-combine}

!!! principle "Principio de ingeniería"
    El usuario describe el resultado que espera, los equipos acuerdan cómo intercambiar datos y el desarrollador verifica la implementación. **Elige cómo documentar cada uno de estos acuerdos.** En una misma tarea puedes combinar varios métodos.

| Método | Cuando esto ayuda… | ¿Qué pedirle al agente? |
| --- | --- | --- |
| Edición directa | La causa local es conocida, y las consecuencias pueden determinarse fácilmente. Por ejemplo, un error en la firma puede ser identificado fácilmente. | Un pequeño cambio y una verificación para asegurar que la pantalla muestre la firma de manera correcta. |
| Desarrollo basado en pruebas (Test-Driven Development, TDD) | El comportamiento requerido puede ser expresado a través de una prueba automatizada. | En primer lugar, está la prueba que falla por las razones esperadas. Luego, hay una mínima mejora y simplificación del código durante las pruebas continuas. |
| Desarrollo guiado por especificaciones (SDD) | Todos los que trabajan en este cambio deben acordar el alcance de cada tarea. | [Especificaciones](#agent-spec) incluyen condiciones, excepciones y ejemplos de aceptación antes de la implementación. |
| Desarrollo basado en el comportamiento (BDD) | Verifica la comprensión del escenario junto con aquellas personas que utilizarán la función. | Ejemplo de la estructura «dado - cuando - entonces» en el idioma del usuario: |
| Desarrollo basado en contratos | El cliente y el servicio se desarrollan de forma independiente. | Solicitudes aceptadas, respuestas, errores y reglas de compatibilidad |

Supongamos que el equipo ha decidido mantener una copia conflictiva de la nota. En el escenario BDD, se puede decir que, después de restaurar la red, la nota eliminada permanece en la cola, mientras que el texto no sincronizado está disponible en una copia separada. El contrato de sincronización determina cómo el cliente reporta la versión de la nota y cómo el servidor devuelve el identificador de la copia. La prueba automatizada asegura que el envío de los mismos cambios no genere una segunda copia de ellos. [Formato de script Gherkin](https://cucumber.io/docs/gherkin/reference/) · [Pruebas basadas en contratos](https://martinfowler.com/bliki/ContractTest.html)

!!! result-check "Cómo comprobar el resultado"
    Compara el mismo escenario en el script, en el contrato y en la prueba. Si el script promete preservar el texto, pero la prueba solo verifica la respuesta exitosa del servidor, entonces es necesario realizar una comprobación del contenido de la copia. Para una tarea pequeña, es suficiente tener descripciones que eliminen cualquier incertidumbre real.
