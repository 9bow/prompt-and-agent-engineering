# ¿Qué competencias de ingeniería conviene seguir practicando en la era de la IA? {#agent-core-skills data-edition-fallback="agent-methods"}

Imagina a dos desarrolladores que trabajan en un servicio de reservas. Uno escribe una consulta de memoria. El otro consulta la documentación de SQL. Los dos obtienen los resultados esperados con los datos de prueba. Entonces el segundo pregunta qué pasaría si dos personas intentasen reservar el último asiento a la vez. Esa pregunta cambia el plan de pruebas.

**Aunque puedas delegar una tarea en un agente, ¿qué deberías saber hacer por tu cuenta?** Depende de las decisiones que te corresponda tomar, del tiempo que tengas para comprobarlas y de quién afrontará las consecuencias de un error.

## Qué recordar, qué consultar y qué practicar por tu cuenta {#agent-skill-priorities}

!!! principle "Principio de ingeniería"
    **Elige una decisión que tendrá que enfrentar en el trabajo.** Identifica qué cosas puede detectar sin ayuda de ningún dispositivo, qué cosas puede consultar a medida que avanza y qué cosas debería practicar con anticipación. Para encontrar la página correcta en la documentación, primero tiene que reconocer el problema.

Retomemos la reserva de entradas de cine. El agente propone comprobar la disponibilidad antes de crear la reserva. Ves dos operaciones en la base de datos. La primera consulta el número de asientos libres y la segunda resta uno. ¿Qué conviene recordar antes de pedirle al agente que explique el código?

| Lo que el ingeniero debe hacer | Ejemplo de servicio de reservas |
| --- | --- |
| Detectar un riesgo al leer el código | Otra solicitud podría reclamar el último asiento, entre la lectura y la actualización. |
| Encuentra información precisa. | Identifica la versión de la base de datos y averigua cómo se manejan las actualizaciones simultáneas en la misma fila. |
| Verifica el mecanismo de forma independiente. | Haz dos solicitudes que compitan por el último lugar. Verifica ambas respuestas, así como el número de asientos restantes y el número de reservas confirmadas. |

**¿Por qué la cantidad final no es suficiente?** Supongamos que queda un solo asiento disponible para la proyección. Ambos manejadores de solicitudes leen esa cantidad antes de escribir un nuevo valor. Cada uno guarda su propia reserva y devuelve la cantidad calculada anteriormente. La base de datos acepta ambas escrituras.

```{.text .ascii-diagram role="img" aria-label="Ambos operadores ven que hay un solo asiento disponible, y cada uno de ellos reserva cero asientos. Se han confirmado dos reservas para un único asiento."}
Tiempo    Solicitud de Anna       Solicitud de Boris
  |       Lee 1 asiento libre
  |                               Lee 1 asiento libre
  |       Guarda 0
  |       Confirma la reserva
  |                               Guarda 0
  v                               Confirma la reserva

Resultado  0 asientos libres y 2 reservas confirmadas.
```

Una prueba que solo verifique que el número de asientos disponibles es no negativo, pasará. Un ingeniero que comprenda las reglas de reserva también contará los pedidos confirmados. Si dos solicitudes válidas compiten por el último asiento y el sistema está en buen estado, uno de los clientes recibirá una confirmación, y el otro sabrá que el asiento ya está agotado. Una vez que ambas solicitudes hayan terminado, la base de datos solo debería contener un único pedido confirmado para ese último asiento.

**Cómo evaluar la corrección propuesta.** Una opción es que la base de datos reduzca el número de asientos disponibles solo si ese número sigue siendo positivo. La verificación y la reducción deben ser atomicas. Si la actualización afecta a cero filas, el controlador debe rechazar la reserva. Se debe reducir el número de asientos y crear la reserva en una sola transacción, de modo que un error en la inserción no impida que se reserve un asiento. Consulta la documentación de su versión de base de datos para saber cómo maneja las escrituras concurrentes y qué debe hacer el controlador en caso de conflictos.

Puedes pedirle a un agente que configure el entorno de prueba. Es necesario especificar qué tipo de interacción desencadena el error. Incluso si envías ambas solicitudes al mismo tiempo, el servidor puede procesarlas una tras otra. En la versión original, debes solicitar que se muestre un registro que indique que ambas operaciones de lectura se completaron antes de que se realizara la primera escritura. Si la solución hace que la segunda solicitud tenga que esperar a la primera, ya no se puede forzar esa secuencia. Asegúrate de que la segunda solicitud realmente haya esperado y haya recibido la respuesta adecuada. Forzar que ambas operaciones de lectura se completen antes de que se realice la primera escritura podría hacer que la prueba se bloquee indefinidamente.

!!! result-check "Cómo comprobar el resultado"
    Supongamos que el agente le muestra un registro de dos reservas exitosas en el mismo segundo. ¿Qué más necesita saber antes de reportar un error? Comprueba para qué se utilizaron cada una de las reservas y cuántos asientos estaban disponibles de antemano. Dos reservas son legítimas si se tratan de diferentes proyecciones o si había dos asientos disponibles.

## Cómo elegir una habilidad para practicar en tu próxima tarea {#agent-skill-practice}

!!! principle "Principio de ingeniería"
    **Piensa en una decisión que tomaste basándote en la confianza en una tarea reciente.** Convierte esa decisión en una acción que puedas llevar a cabo por tu cuenta. Es más fácil evaluar si puedes verificar una decisión cuestionable, que si realmente has mejorado en el uso de las bases de datos.

Un ingeniero en llamada puede tener unos minutos para elegir una estrategia de recuperación. Un desarrollador que está creando una función puede tener tiempo para consultar la documentación y realizar un experimento. La misma tecnología requiere diferentes prioridades en cada rol.

| Área | ¿Qué delegar al agente? | ¿Qué se debe aprender para hacerlo uno mismo? |
| --- | --- | --- |
| Idiomas y bibliotecas | Escribe una rutina para el convertidor de datos. | Lee el código y prediga qué sucederá con una entrada vacía. También, indica quién se encargará de cualquier excepción que pueda surgir. |
| Trabajar con datos | Escribe una consulta y prepara un conjunto de datos. | Predecir cómo los intentos de reintentar o las escrituras concurrentes afectarán los datos. |
| Diseño | Proponer cambios alternativos en la interfaz de un módulo. | Identifica a un llamante cuyo contrato podría verse afectado por alguna de las alternativas. |
| Diagnósticos | Recopila los registros de varios servicios utilizando un ID de solicitud. | Elige una observación que permita distinguir entre dos posibles causas del fracaso. |
| Rendimiento | Prepárate para realizar una prueba de carga. | Verifica si la carga de trabajo es realista y dónde se ha desplazado el punto de cuello de botella. |
| Análisis de requisitos | Requiera las solicitudes según el tema. | Identifica qué no pueden hacer los usuarios y cómo se vería el éxito. |

**Cómo practicar.** Elige una decisión tomada en una revisión reciente. Supongamos que agregó un índice de búsqueda de documentos siguiendo los consejos del agente. Por ahora, solo puede repetir el orden de búsqueda. Establece un objetivo específico para la práctica. ¿Puede utilizar el plan de búsqueda para explicar por qué la búsqueda se ralentizó en el caso de un cliente?

1. Antes de consultar al agente, escribe una hipótesis. Quizás la consulta de un cliente coincida con casi todos los documentos, mientras que la de otro cliente coincida solo con unos pocos de entre un millón de documentos.
2. Reproduce ambos casos en los datos de prueba. Compara el número de filas escaneadas con el número de filas que se devuelven al usuario en cada caso.
3. Pídele al agente otra posible causa de la diferencia en los tiempos, y una forma de probar ambas hipótesis. Por ejemplo, una de las consultas podría indicar que los datos ya están almacenados en la memoria.
4. En una consulta diferente, elige tú mismo la comparación y explica el resultado a un colega. Si le resulta difícil entender el plan de consulta, practique ese paso por separado.

Memoriza lo que te ayude a hacer la pregunta adecuada a tiempo. Ten a mano fuentes fiables y herramientas de consulta. Practica en un entorno seguro las operaciones en las que tendrás que reaccionar con rapidez.

!!! result-check "Cómo comprobar el resultado"
    Imagina que estás de guardia y necesitas decidir si es seguro reiniciar una tarea que se interrumpió. ¿Cómo podrías practicar esa decisión? En un conjunto de datos de prueba, detén la tarea después de que guarde el primer registro. Predice el estado de los datos después de un reintento. Recarga la tarea y verifica cómo reconoce el trabajo completado. Si puedes explicar cuándo un reintento se vuelve inseguro, tendrás una base para tomar decisiones.
