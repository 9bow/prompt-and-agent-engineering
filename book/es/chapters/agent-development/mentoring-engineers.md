# Cómo formar profesionales autónomos en la era de la IA {#agent-mentoring data-edition-fallback="agent-method-combine"}

Imagina que estás guiando a una desarrolladora junior. En su primer mes, ella arregló varios errores con el «agente». En el momento de la revisión, puede explicar cada línea que cambió. En la siguiente tarea, tiene dificultades para elegir qué archivo abrir primero. Hasta ahora, el «agente» siempre ha tomado esa decisión. ¿Cómo puedes ayudarla a practicar cómo elegir dónde comenzar?

Las personas se vuelven independientes, una tarea a la vez. Alguien puede estar cómodo leyendo código, pero necesita ayuda para seleccionar los datos de prueba y también para entender el procedimiento de lanzamiento del producto por primera vez. Un mentor debe identificar qué decisiones pueden tomar los colegas jóvenes de forma independiente, y cuáles aún requieren trabajo en equipo.

## Cómo diseñar una tarea de mentoría y retirar la ayuda gradualmente {#agent-mentoring-steps}

!!! principle "Principio de ingeniería"
    **Elige una tarea de ingeniería que el estudiante pueda realizar de forma independiente.** Cualquier ayuda adicional debe proporcionarse de manera directa. Si está enseñando al estudiante cómo localizar defectos, el agente puede preparar los datos relevantes. Si está enseñando al estudiante cómo seleccionar datos para las pruebas, deja esta decisión en manos del estudiante.

Supongamos que un empleado envía un informe de horas semanales. La aplicación permite que el empleado indique entre 0 y 24 horas al día, incluidas las horas del fin de semana. El empleado ingresa 0 para las horas del fin de semana y ve el mensaje «Complete this field». La tarea del aprendiz es encontrar dónde el sistema pierde la distinción entre cero y un valor faltante.

**Lo que hará el instructor:** Tomará una versión de prueba de la aplicación, un empleado ficticio y una semana sin ningún registro real. Asegúrate de que el defecto se reproduzca. Indica al estudiante los requisitos y cómo abrir el formulario. Permite al estudiante elegir los datos de entrada y las ubicaciones para la primera verificación. Explica cuándo es necesario detenerse y llamar a un colega (por ejemplo, si la versión de prueba intenta enviar un informe al sistema de trabajo real).

**Cómo proporcionar ayuda en cantidades adecuadas.** Antes de dar alguna sugerencia, pídele al estudiante que muestre lo que ya ha comprobado y dónde existen dificultades. Empieza con la cantidad mínima de ayuda necesaria para el siguiente paso.

| Donde el estudiante se quedó atascado | Referencia de un mentor o agente. | Lo que el estudiante todavía tiene que decidir… |
| --- | --- | --- |
| No estoy seguro con qué comparar este fracaso. | ¿Qué otro tipo de entrada podría generar exactamente un mensaje como este? | Compara un campo vacío con un cero explícito. |
| No estoy seguro dónde buscar el error. | ¿Cómo puedes saber si el servidor recibió la solicitud? | Verifica la presentación del formulario y selecciona el código del lado del cliente o en el servidor. |
| Encontramos la solicitud, pero la causa de dicha solicitud no está clara. | «Mostrar el valor antes de que se envíe la solicitud, así como el contenido de la misma solicitud». | Identifica dónde desapareció el campo. |
| La solución funciona para cero. | ¿Cuál fue la limitación anterior que ya no podía funcionar? | Verifica que los campos vacíos estén realmente vacíos, y que los valores no excedan el rango permitido. |

**Cómo pedirle al agente que te guíe como mentor**

> Primero pregúntame qué comportamiento esperaba y qué he observado. Espera a que formule una hipótesis. Dame una pista cada vez y pregúntame qué resultado me haría cambiar de opinión. Hasta que te pida una revisión conjunta, evita revelar en qué archivo está el fallo o mostrarme la solución.

Si un estudiante repite las mismas acciones sin adquirir ningún conocimiento nuevo, muéstrele el primer paso difícil utilizando otro ejemplo sencillo. Luego, vuelve al problema original y permite que el estudiante decida por sí mismo cómo continuar. En situaciones urgentes, un desarrollador experimentado puede realizar las correcciones necesarias de inmediato, mientras que la explicación detallada puede ser tratada más adelante.

!!! result-check "Cómo comprobar el resultado"
    Supongamos que en la aplicación de prueba, el valor del formulario antes de ser enviado es igual al número 0. La solicitud se envía, pero el campo de tiempo falta en el cuerpo de la solicitud. ¿Dónde debemos buscar primero? Necesitamos rastrear el proceso desde el estado del formulario hasta que sea enviado. La ausencia del campo de tiempo, incluso antes de que el formulario sea enviado al servidor, nos indica un punto específico donde podemos verificar este problema. La razón exacta de esto todavía es desconocida.

## Cómo comprobar si una habilidad recién adquirida sirve en otra tarea {#agent-mentoring-assessment}

!!! principle "Principio de ingeniería"
    **Cambia solo una condición importante y mira si el estudiante reconsiderará el plan para la revisión.** Repetir los mismos pasos de corrección puede confundirse fácilmente con una habilidad para encontrar las razones detrás del problema.

Considera otro caso en el que importa distinguir el cero de un campo vacío. En la configuración de las notificaciones, cero minutos significa «enviar ahora». Si el campo está vacío, se aplica el tiempo de espera predeterminado del equipo. El usuario escribe un cero, pero la notificación tarda 15 minutos en llegar. Esta vez sí aparece un 0 en el cuerpo de la solicitud.

```{.text .ascii-diagram role="img" aria-label="En el primer ejercicio, el cero se pierde antes de enviar la solicitud. En el segundo, llega al servidor, pero se ignora al calcular cuánto esperar."}
                 Formulario  Solicitud      Acción del servidor
Horas              0   -->  sin campo  -->  rechaza el informe
Avisos             0   -->  incluye 0 --->  elige 15 minutos
```

**Dale los datos a medida que los pida.** Empieza por mostrarle la queja del usuario. Si te pide el cuerpo de la solicitud, enséñale el valor enviado. Si propone comprobar qué guardó el servidor, dile que guardó un 0. Cuando pida el registro de la tarea en segundo plano, muéstrale que la tarea leyó ese 0 y aun así eligió el tiempo de espera del equipo. Ya tiene motivos para examinar la condición que determina cuánto espera la tarea antes de enviar la notificación. De poco serviría modificar el formulario.

Después, pídele que prepare un caso en el que sí deba aplicarse el tiempo de espera del equipo. Cambia ese valor de 15 a 30 minutos. Si el campo está vacío, la notificación debe tardar 30 minutos. Si vale cero, debe enviarse de inmediato. Así también detectará una corrección que trate todos los campos vacíos como ceros.

**Qué anotar al terminar.** Para la próxima sesión basta con recordar qué hizo la persona, qué pista necesitó y qué hará después. Por ejemplo, «Eligió dos entradas por su cuenta y localizó el fallo en la tarea en segundo plano. Con una pista, probó a dejar el campo vacío. La próxima vez elegirá sin ayuda cómo comprobar que se mantiene el comportamiento anterior». Aclara cómo evaluarás ese paso. Contar las consultas al agente no te dirá si la persona ya sabe hacerlo.

Una vez que un desarrollador puede aislar un error y verificar de forma independiente una solución propuesta, puede delegar una mayor parte de la implementación al agente. Luego, se cambia de roles: el desarrollador revisa el trabajo de otro y ayuda a un colega a investigar un defecto similar. Se acuerdan, además, los nuevos permisos necesarios para modificar el sistema de producción.

!!! result-check "Cómo comprobar el resultado"
    Supongamos que el desarrollador sospecha inmediatamente de una comprobación que busca detectar el valor cero en el formulario de notificación. Luego, se da cuenta de que la solicitud realmente contiene un valor cero, y por eso descarta esa hipótesis. ¿Es eso un progreso? Sí. Cambiaron su enfoque en respuesta a las pruebas obtenidas. Pidanles que indiquen dónde apareció el retraso de 15 minutos y cómo verificarán ambos ajustes válidos después de la corrección.
