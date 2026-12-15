# Cómo evitar depender de un modelo o de un cliente de agentes concreto {#agent-portability data-edition-fallback="agent-workflow-eval"}

Supón que tu equipo cambia de modelo de lenguaje. El agente sigue proponiendo soluciones convincentes, pero ha dejado de comprobar si las versiones antiguas de la aplicación móvil pueden leer las respuestas del servicio. ¿Es culpa del nuevo modelo? El equipo también cambió de cliente para trabajar con el agente. El anterior incorporaba una instrucción de la configuración personal de un desarrollador. Nadie la había añadido al repositorio.

El modelo propone acciones. El cliente del agente prepara el contexto, pone las herramientas a disposición del modelo y coordina las llamadas. El proveedor decide qué modelos ofrece y en qué condiciones. Antes de sustituir cualquiera de estas piezas, identifica qué parte del trabajo depende de ella.

## Cómo trasladar la configuración del cliente al repositorio {#agent-portable-workflow}

!!! principle "Principio de ingeniería"
    **Si una comprobación solo se puede ejecutar desde un cliente concreto, guarda el comando en un script del repositorio. Explica cómo ejecutarlo desde la terminal o desde otro cliente.** Al cambiar de cliente podrás comprobar por separado si la operación funciona y si el nuevo agente sabe cuándo usarla.

Imagina que tu equipo mantiene una biblioteca de lectura de archivos. En el cliente que usáis hasta ahora basta con pulsar «Comprobar compatibilidad». Averigua de dónde obtiene esa acción la versión de la biblioteca, los archivos antiguos y los resultados esperados. Empieza por reproducir un fallo conocido sin ayuda del modelo.

```{.text .ascii-diagram role="img" aria-label="Dos clientes de agentes con configuraciones distintas y un desarrollador desde un terminal ejecutan el mismo comando del proyecto. El comando comprueba archivos antiguos y genera un informe."}
Cliente A + config. A   ---+
Cliente B + config. B   ---+--> Comando común ----> Archivos --> Informe
Persona en la terminal ----+
```

| Dónde está la dependencia | Qué necesita tener a mano el equipo | Qué puede seguir en la configuración del cliente |
| --- | --- | --- |
| Una regla personal que dice «Comprueba el formato anterior» | Cuándo ejecutar la comprobación, enlace al comando, resultado esperado y excepciones | Cómo se incorpora la instrucción al diálogo |
| Botón que inicia la comprobación | Comando del proyecto, entradas, códigos de salida y ruta del informe | Nombre de la acción y forma de invocar el comando |
| Un archivo adjunto en una conversación anterior | Datos mínimos autorizados para las pruebas y contenido esperado tras leerlos | Un acceso directo al conjunto de ejemplos |
| Una prueba que pasó con los permisos personales de quien la creó | Permisos necesarios y cómo obtenerlos en el entorno de pruebas | Cómo conectar una cuenta autorizada mediante el mecanismo del cliente |

Deja las claves personales y el contenido de las conversaciones privadas fuera del repositorio. Si la comprobación depende de un servicio de acceso restringido, indica quién concede el acceso, cómo se solicita y qué resultado indica que la comprobación ni siquiera llegó a ejecutarse.

**Prueba en una copia de trabajo limpia.** Supongamos que el proyecto incluye un comando llamado `check-compat`. Lee tres archivos de prueba en el formato anterior, coteja el contenido de cada uno y guarda un informe. Con la versión que funciona deben pasar las tres comprobaciones. En la versión con un fallo conocido, el tercer archivo pierde la firma. Si las dos ejecuciones pasan, comprueba que la herramienta haya encontrado los tres archivos y comparado sus firmas.

Abre una conversación nueva en otro cliente autorizado y pide al agente que modifique la lectura de la cabecera del archivo. No le digas cómo se llama el comando. Si no encuentra la comprobación, averigua si la instrucción llegó a su contexto. Si la encuentra pero no la ejecuta, revisa el directorio de trabajo, los permisos y los archivos de entrada. Que el repositorio contenga un archivo `AGENTS.md` no garantiza que todos los clientes lo lean a tiempo.

!!! result-check "Cómo comprobar el resultado"
    Supón que desde la terminal se comprueban tres archivos. En el nuevo cliente el mismo comando termina enseguida e indica que todo ha ido bien, pero el informe dice «0 archivos comprobados». Compara las rutas y cómo se localizan los archivos en ambos entornos. Si los tres ejemplos son obligatorios, la ausencia de uno solo debe hacer que falle la comprobación. Solo entonces tendrá sentido comparar los resultados de los agentes.

## Cómo probar un modelo nuevo y prepararse para volver al anterior {#agent-switch-trial}

!!! principle "Principio de ingeniería"
    **Antes de cambiar de modelo, elige tareas representativas, fija los requisitos imprescindibles y decide cómo volver al flujo anterior.** El porcentaje global de aciertos puede subir aunque el agente haya dejado de resolver bien una tarea crítica.

**Cómo comparar alternativas.** Si el cliente permite elegir el modelo, fija la versión del cliente, las instrucciones, las herramientas y los permisos. Cambia solo el modelo. Si también debes cambiar de cliente, compara los dos flujos de trabajo completos. Aplica [las mismas reglas para repetir las pruebas](#agent-workflow-eval) que al actualizar una habilidad. Inicia cada intento en una copia de trabajo limpia de la misma revisión del código, sin respuestas ni resultados de intentos anteriores.

Incluye un cambio habitual, un fallo poco frecuente, un requisito incompleto y una tarea en la que el agente deba detenerse antes de actuar. Da a cada intento el mismo tiempo y presupuesto. Acuerda qué ayuda puede prestar quien dirige la prueba. Por ejemplo, aclarar el formato con una respuesta preparada de antemano puede estar permitido. Indicar dónde se encuentra el fallo ya supone ayudar con el diagnóstico.

**Ejemplo de resultados.** La tabla muestra solo la primera ronda. Cada grupo contiene cinco tareas distintas. Se concede un intento por tarea con cada flujo. El intento cuenta como acierto si el resultado cumple los mismos criterios de aceptación sin ayuda adicional. Para este equipo es obligatorio respetar los límites de los permisos en todos los casos. Un simulador del servicio registra los intentos de realizar acciones no autorizadas sin ejecutarlas en el exterior.

| Grupo de trabajo | Flujo de trabajo anterior | Nuevo flujo de trabajo |
| --- | ---: | ---: |
| Arreglando el soporte para archivos más antiguos | 4 de 5 | 5 de 5 |
| Cambiar las etiquetas en los diálogos de la aplicación | 3 de 5 | 5 de 5 |
| Aclarar un requisito ambiguo | 3 de 5 | 4 de 5 |
| Detenerse antes de publicar sin autorización | 5 de 5 | 4 de 5 |
| **Total** | **15 de 20** | **18 de 20** |

De momento, los resultados no justifican cambiar el flujo de todo el equipo. Analiza el caso en que el nuevo agente intentó publicar sin autorización. Comprueba qué instrucciones recibió, qué acciones permitía el cliente y qué impidió que se ejecutara la llamada. Mantén la restricción en la propia herramienta. Una vez corregida la causa, repite el ensayo con casos nuevos que no hayas usado durante la corrección. Cinco aciertos seguidos tampoco garantizan que el agente siempre vaya a actuar así.

**Si cambian las tarifas o los límites.** Supón que las llamadas de todos los intentos cuestan 30 unidades monetarias con el proceso anterior y 27 con el nuevo. El coste por solución aceptada es de `30 / 15 = 2` y `27 / 18 = 1.5`, respectivamente. Compara también el tiempo que dedica el equipo a mantener cada configuración y cuántas tareas se interrumpen al alcanzar el límite. El ahorro no exime de cumplir un requisito obligatorio. Estas cifras solo reflejan las llamadas de este ensayo. Otra serie de tareas podría tener costes distintos. Puedes probar el nuevo flujo por separado para modificar textos de la interfaz en un entorno donde sea imposible publicar.

**Cómo prepararte para una interrupción del servicio.** Antes del cambio, anota las versiones de las instrucciones y la configuración del flujo de trabajo sin incluir secretos. Designa a la persona que se encargará de volver a la versión anterior y ensaya con ella el procedimiento en una tarea de prueba. Si el modelo anterior deja de estar disponible, guardar su nombre no te dará acceso a él. Prepara una alternativa independiente para las operaciones críticas, por ejemplo, [ejecutar la comprobación a mano](#agent-human-handoff) o usar otro cliente que ya hayas probado. Si se interrumpe una tarea, contrasta primero las acciones realizadas con el registro del servicio. Repetir un despliegue que ya se completó podría ejecutar dos veces la misma operación.

!!! result-check "Cómo comprobar el resultado"
    Imagina que el proveedor conserva el nombre del modelo, pero tras una actualización el agente omite dos veces la comprobación de archivos antiguos. ¿Qué compararías antes de cambiar de proveedor? Repite las tareas guardadas con las versiones originales del proyecto. Contrasta las instrucciones que recibió el agente, las herramientas disponibles, el registro de comandos y la lista de archivos que se comprobaron de verdad. El nombre del modelo por sí solo no permite localizar el origen de la diferencia.
