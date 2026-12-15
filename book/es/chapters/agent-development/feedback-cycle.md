# Cómo acelerar el desarrollo con agentes desde el primer cambio hasta las pruebas en preproducción {#agent-feedback-cycle data-edition-fallback="agent-harness-design"}

Imagina que el importador de documentos se salta la última página de un archivo de varias páginas. Le pides a un agente que corrija el fallo. El agente tarda dos minutos en modificar el código y otros veintiocho en instalar dependencias, compilar la aplicación, ejecutar las pruebas y esperar los resultados en preproducción. Ha pasado media hora y descubres que sigue faltando la última página. El agente cambia la condición del bucle y vuelve a empezar.

Diez intentos seguidos llevan cinco horas. Incluso si el agente reduce el tiempo que dedica a escribir cada cambio a un minuto, eso solo ahorra diez minutos en total, en todos los diez intentos. ¿Qué pasaría si pudieras detectar la página faltante en segundos, antes de comenzar a desarrollar la aplicación?

**Mide dos intervalos desde el inicio del proceso de edición.** El primer intervalo termina cuando el desarrollador o agente determina que un error específico ha sido corregido. El segundo intervalo termina cuando todas las versiones del código han sido revisadas y aprobadas por el equipo. Estos intervalos tienen diferentes razones para causar retrasos, y también involucran diferentes métodos para acortar el proceso.

## Cómo medir el tiempo entre un cambio de código y el resultado de una prueba {#agent-cycle-timing}

!!! principle "Principio de ingeniería"
    **Sigue una de las ediciones desde el inicio hasta que se complete la comprobación final.** En cada etapa, registra el tiempo de espera y el tiempo real de ejecución. En el informe de pruebas, podría ver que se tardaron 40 segundos en completar las pruebas, pero es posible que no se dé cuenta de que en realidad se tardó una cuarta parte de hora en ejecutar estas pruebas.

Considera la posibilidad de importar un documento. Se necesitan 30 minutos desde el inicio de la edición hasta que el resultado esté listo en el área de pruebas. Los pasos se realizan en secuencia. El tiempo necesario para cada paso es hipotético.

| Etapa | Minutos | ¿Qué debemos verificar en el registro? |
| --- | ---: | --- |
| El agente edita el código. | 2 | ¿Cuándo estuvo lista la primera revisión? |
| Esperando a que el runner de CI funcione. | 3 | ¿Cuántas tareas han estado esperando en la cola antes de comenzar a ser procesadas? |
| Instalando las dependencias | 4 | ¿Qué paquetes tuvieron que descargarse nuevamente? |
| Creación de imágenes | 5 | ¿Por qué se tuvo que recompilar la aplicación web junto con el importador, cuando el código no cambió en absoluto? |
| Preparación de la base de datos | 3 | Tiempo dedicado a las migraciones y a la carga de los datos de prueba |
| Ejecutar pruebas | 8 | Cuando se completó la prueba de la última página |
| Despliegue en preproducción | 3 | ¿Cuánto tiempo se invirtió en transmitir la imagen y en esperar a que estuviera lista? |
| Registrando algo en un navegador | 2 | Cuando el usuario logró abrir el documento importado… |
| **Tiempo hasta obtener un resultado en preproducción** | **30** | **¿En qué momento se detectó por primera vez el error?** |

**Cuando varias etapas se ejecutan en paralelo**, la suma de sus duraciones mide el trabajo total. El tiempo que hay que esperar depende de la *ruta crítica*, la secuencia más larga de operaciones que dependen unas de otras y que deben completarse para terminar la verificación. Supón que, tras compilar la aplicación, se inician a la vez las pruebas de la API y las de la interfaz en el navegador. Las primeras tardan cuatro minutos y las segundas, siete. La etapa siguiente solo puede empezar cuando terminen ambas.

```{.text .ascii-diagram role="img" aria-label="Después de tres minutos de proceso de construcción, cuatro minutos de verificación de la API y siete minutos de verificación de la interfaz de usuario, todo se ejecuta en paralelo. La fase de aceptación toma otros dos minutos, lo que suma un total de doce minutos."}
                   +--> API, 4 min ---------+
Compilar, 3 min ---+                        +--> Aceptación, 2 min
                   +--> UI, 7 min ----------+

Tiempo total: 3 + max(4, 7) + 2 = 12 min
```

**Cómo pedirle al agente que averigüe dónde se pierde tiempo**

> Sigue uno de los procesos a través de los registros del entorno de ejecución local, del control de calidad y del entorno de pruebas. Para cada etapa, muestra el tiempo que se tardó en completarla, las horas de inicio y finalización, los datos de entrada y la salida resultante. Marca las operaciones en paralelo. Identifica la primera comprobación que pueda detectar cualquier página faltante.
>
> Compara varias ejecuciones en el mismo runner de CI. Separa la primera ejecución en un entorno limpio de las ejecuciones repetidas después de realizar cambios en una función. Indica qué archivos se descargan nuevamente, qué componentes se vuelven a construir y qué recursos se recrean. Para cada posible retraso, proponga una forma de probar su explicación. Deja la configuración sin cambiar por ahora.

Compara las ejecuciones con el mismo conjunto de pruebas y volumen de datos. Para cada serie, indica el número de ejecuciones, la mediana (el valor medio de una secuencia ordenada) y la duración de las ejecuciones más lentas. Además, analiza los errores y los intentos repetidos por separado. Si las compilaciones interrumpidas ya no se incluyen en las estadísticas, el tiempo promedio necesario para completar con éxito la tarea puede disminuir, aunque el equipo tendrá que esperar más tiempo.

**Compara las ejecuciones en condiciones frías y cálidas.** Verifica una revisión en un runner fresco, con caché vacío. Ejecuta los mismos controles nuevamente en ese runner. En la tercera ejecución, medie el efecto de una edición típica en una sola función. Si solo la segunda ejecución es rápida, averigua qué resultados en caché invalidan el cambio realizado en la fuente.

!!! result-check "Cómo comprobar el resultado"
    En el diagrama, reduce el tiempo necesario para la verificación de la API de cuatro minutos a uno minuto. El proceso de aceptación seguirá comenzando en el décimo minuto. Ahora, reduce el tiempo necesario para la verificación basada en el navegador de siete minutos a cinco minutos, manteniendo el tiempo original de verificación de la API en cuatro minutos. El resultado estará listo en diez minutos. Verifica los cálculos con respecto a los marcadores que indican el inicio y el final de todo el proceso.

## Cómo seleccionar pruebas para los componentes modificados {#agent-affected-tests}

!!! principle "Principio de ingeniería"
    **Empieza con una prueba que simule el defecto.** Luego, prueba a los usuarios del código modificado y asegúrate de que se realice una ejecución completa. La ubicación del archivo en el repositorio indica dónde se encuentran las pruebas. El límite para la prueba se determina por el comportamiento que podría haber cambiado.

Se seleccionan las comprobaciones en función de qué partes del sistema se ven afectadas por un cambio. Esto se denomina *Análisis de Impacto de los Cambios*. Supongamos que un editor de documentos utiliza un analizador de páginas compartido en la ventana de vista previa, un importador de fondo y una herramienta de conversión. Si un agente cambia una función del analizador, si solo se ejecutan las pruebas en el directorio del importador, el usuario podría ser el primero en detectar un error de conversión.

1. **Después de hacer cualquier ajuste, ejecuta una prueba rápida con el documento que consta de dos páginas diferentes.** Compara el contenido de la última página. El tiempo necesario para preparar dicho documento debe incluirse en la estimación.
2. **Antes de transferir el incremento**, identifica a los consumidores directos e indirectos, basándose en las dependencias de los módulos, las llamadas, las colas y los diagramas de datos. Verifica los procesos de previsualización, importación y conversión. Guarda la lista de las pruebas seleccionadas y los fundamentos para su selección.
3. **En el proceso de CI, se deben realizar las pruebas necesarias para la versión final.** Si todo el conjunto de cambios puede implementarse dentro de un plazo aceptable, entonces se procede con cada cambio. En un proyecto complejo, el equipo puede realizar revisiones rápidas para los cambios menores, mientras que se realizan pruebas de compatibilidad más detalladas de acuerdo con el cronograma, antes de que el producto sea lanzado. Se debe indicar de antemano qué pruebas deben completarse antes de fusionar y lanzar el producto.

| Cambio | ¿Qué debemos verificar primero? | ¿Cuándo expandir el alcance? |
| --- | --- | --- |
| Texto de un botón | La pantalla, las traducciones y la accesibilidad de la etiqueta | Ha cambiado el componente de botón compartido o varias pantallas usan la misma clave de traducción. |
| Campo de respuesta de la API | Código que escribe y lee el campo | En este sistema, tanto los clientes antiguos como los nuevos trabajan al mismo tiempo. |
| Migración de la base de datos | Crear una base de datos vacía y actualizar la base de datos con el esquema y los datos originales. | Las tablas generales han cambiado, o bien existen dos versiones del servicio coexistiendo durante el proceso de lanzamiento. |
| Biblioteca compartida, permisos o configuración de compilación | Prueba el cambio concreto. | Si desconoces qué componentes dependen del cambio, ejecuta desde el principio toda la batería de pruebas. |

El historial de cobertura ayuda a identificar las pruebas que anteriormente ejecutaron las líneas de código modificadas. La nueva rama aún no ha sido ejecutada, y el suscriptor de este evento podría encontrarse en otro repositorio. Por lo tanto, es útil que el agente compare el historial de cobertura con la configuración del sistema. Si la lista de pruebas afectadas está vacía, se debe determinar la razón de esto. Para el comportamiento modificado, puede ser necesario realizar una nueva prueba.

!!! result-check "Cómo comprobar el resultado"
    Compara las ejecuciones selectivas y completas de una revisión. Si se encuentra un error fuera del conjunto seleccionado, reproduzca ese error en la versión original. Si el error es causado por modificaciones realizadas en el importador, añade las conexiones faltantes a las reglas para la selección de pruebas. Comprueba nuevamente el proceso de selección. Además, identifica la causa de los errores del programa.

## Por qué se reconstruyen las imágenes de contenedor y se vuelven a descargar las dependencias {#agent-cycle-cache}

!!! principle "Principio de ingeniería"
    **Para cada operación repetitiva, determinar qué datos de entrada determinan su resultado.** El valor resultante puede ser utilizado nuevamente, siempre que esos datos y condiciones sigan siendo compatibles.

En el proyecto Docker, se crea la imagen del servicio de importación. Primero, todo el repositorio se copia en la imagen. Luego, se instalan los paquetes de Python. Un solo cambio en el controlador modifica el contenido de los archivos copiados. El colector ya no puede utilizar el mismo resultado obtenido en esta etapa y en las etapas siguientes que dependen de él.

```{.text .ascii-diagram role="img" aria-label="La versión original copia todo el código fuente antes de instalar los paquetes. La versión revisada, por su parte, copia los archivos de dependencia e instala los paquetes, antes de copiar el código de la aplicación."}
Cada vez que cambia el código
    copiar proyecto ---------> instalar paquetes --> compilar la aplicación

Si para instalar basta con el archivo de dependencias
    dependencias -----> instalar paquetes --> código fuente --> compilar
    |__________________________________|
          se reutiliza desde la caché
```

Antes de instalar las dependencias, copia todos los archivos que el instalador lee, incluyendo los archivos de bloqueo y las definiciones de paquetes locales. Utiliza `.dockerignore` para mantener fuera del contexto de la construcción los registros y directorios de salida innecesarios. Cuando una biblioteca compartida cambia, reconstruya las imágenes que dependen de ella. [Orden de las capas de Docker y almacenamiento en caché de la construcción](https://docs.docker.com/build/cache/optimize/)

| Trabajo repetitivo | ¿Qué se debe conservar? | ¿Cuándo debemos reconstruirlo? |
| --- | --- | --- |
| Instalación de herramientas del sistema | Imagen base con el compilador y las bibliotecas | Cuando se cambia a una plataforma diferente, herramientas o durante las actualizaciones planificadas de la versión base… |
| Descargar los paquetes | La memoria caché de las descargas realizadas por los gestores de paquetes. En los ejecutores de pruebas de una sola vez, verifica dónde se almacena esta memoria caché entre las tareas. | Si no existe un paquete adecuado disponible, descargue la versión correcta y verifica si contiene las dependencias especificadas. |
| Cargar un modelo grande para una prueba | Se debe versionar los pesos del modelo por separado de la imagen de la aplicación. | Si la versión requerida ha cambiado, o si la cantidad de verificación no coincide con la indicada, |
| Instalar todos los servicios desde cero. | Plantilla de entorno preconfigurado | Si las versiones de las herramientas o los ajustes del entorno necesarios han cambiado |

**Cómo distinguir entre las dos razones de los retrasos.** Es posible que el instalador tenga que realizar la instalación del paquete nuevamente, pero seguirá recuperando los paquetes desde la memoria caché local. En el registro de eventos, marca por separado el número de veces que se realiza cada paso, la cantidad de tráfico de red involucrado y el tiempo necesario para descomprimir los paquetes. Esto nos ayudará a entender qué operaciones pueden reducirse.

!!! result-check "Cómo comprobar el resultado"
    Primero, cambia únicamente el texto de un mensaje en el importador. Verifica que el nuevo texto se haya incorporado a la imagen, y que el proceso de compilación haya evitado la reinstalación de los paquetes sin cambios. Luego, cambia la versión de una dependencia en la rama de prueba y verifica qué versión realmente se instaló. Repite el proceso de compilación en un entorno limpio, con una caché vacío, para poder detectar los archivos faltantes y las dependencias ocultas.

## Cómo probar el sistema en local, en CI y en preproducción {#agent-test-environments}

!!! principle "Principio de ingeniería"
    **Para cada escenario importante, diseñe una forma de preparar los datos, ejecutar el sistema, esperar los resultados, verificarlos y restaurar el estado original.** Indica qué componentes reales están involucrados en la verificación de cada entorno y qué se reemplaza por simulación.

Supongamos que un usuario carga un documento de dos páginas. Después de reiniciar la aplicación, el usuario debería poder ver ambas páginas en su orden original. Para asegurar esto, se necesitan un cliente, una API, una cola de procesamiento y un sistema de almacenamiento. Si el desarrollador solo puede llamar a la función de análisis de forma local, será difícil replicar la situación en la que una página se pierde entre la cola de procesamiento y el sistema de almacenamiento.

| Entorno | Cómo reproducir la escena | Riesgo restante |
| --- | --- | --- |
| Máquina del desarrollador | Utiliza una sola orden para activar el sistema de funcionamiento mínimo, que incluye una base de datos local y una cola de espera. Abre el documento utilizando el cliente correspondiente. En cuanto al servicio externo, utiliza un mecanismo de apagado gestionado. | El «dummy» también puede responder a un error o a una solicitud repetida de manera diferente. |
| CI | En un entorno limpio, obtenga la misma versión de las fuentes originales. Desenrrollar las dependencias, ejecutar el escenario completo y guardar los registros. | Se ha probado una configuración específica. Algunas de las integraciones pueden ser reemplazadas. |
| Entorno de pruebas aislado | Despliega la versión compilada y prueba el recorrido del usuario a través de la dirección de red de la aplicación y sus integraciones de prueba. | La carga, el volumen de datos y la configuración aún pueden diferir de los de producción. |

Si el dispositivo externo o el servicio cerrado no está disponible en el ordenador portátil, entonces se debe tener un método local para reproducir las respuestas exitosas, los fallos y los retrasos. Además, es necesario planificar la verificación del contrato con la integración de pruebas reales. En el informe, debe quedar claro dónde se realizaron cada prueba.

**Cómo preparar los datos una vez.** Crea un conjunto de archivos pequeños que sean versionables, con contenidos conocidos y una imagen del estado de la base de datos después de cargar los datos originales. Para cada ejecución, crea una copia separada de esa imagen, con la versión deseada del esquema. Identifica tus propios cuentas de prueba, colas y directorios de archivos, o organiza los datos según el identificador de la ejecución. Después de que ocurra un error, solo es necesario limpiar los objetos relacionados con esa ejecución.

Si está comprobando las actualizaciones del banco de datos, restaure la instantánea **antes de la migración** y realiza la migración durante las pruebas. La instantánea del banco de datos actualizado le permitirá probar la legibilidad del documento. Sin embargo, también ocultará cualquier error que pueda surgir al transferir las páginas antiguas. Además, haz también la comprobación para crear un banco de datos desde cero.

!!! result-check "Cómo comprobar el resultado"
    Pídele al agente que ejecute el proceso de importación dos veces, utilizando documentos diferentes. Primero, haz esto de forma secuencial; luego, de forma paralela. Basándose en los identificadores de las tareas, asegúrate de que cada ejecución lea sus propias páginas. Para la operación de fondo, espera un estado específico con un límite de tiempo. Si se excede ese límite, guarda el último estado de la tarea y los registros del proceso.

## Cómo desplegar un incremento en una máquina virtual para probarlo {#agent-stage-delivery}

!!! principle "Principio de ingeniería"
    **Crea una versión de prueba una vez y, a continuación, envía el mismo artefacto al entorno de preproducción (por ejemplo, la imagen del servicio).** La entrega exitosa del archivo no significa que la nueva versión de la aplicación esté lista para ser utilizada en preproducción.

Supongamos que solo el controlador de importaciones ha cambiado en el proyecto. El nuevo controlador es compatible con las versiones actuales de la API y de la aplicación web. No es necesario transferir datos. El equipo utiliza dos máquinas virtuales. En la primera máquina, se prueba la API; en la segunda máquina, los scripts se ejecutan a través del navegador. La misma versión del controlador debería funcionar en ambas máquinas.

```{.text .ascii-diagram role="img" aria-label="El CI construye y prueba la imagen de importación. Dos máquinas virtuales reciben la misma imagen. En cada máquina, verifica la versión del controlador en ejecución y ejecuta el escenario asignado."}
Revisión ---------> Compilar en CI --> Probar imagen --> Registro
                                                     |
                        +----------------------------+
                        |                            |
                        v                            v
                    VM de la API                 VM del navegador
                    Ver versión                  Ver versión
                    Ver respuesta                Abrir documento
```

1. **Registra exactamente lo que has desplegado.** Guardar la revisión de origen, compilar ID y una huella digital del contenido de la imagen (la *digest*). Grabar versiones compatibles de la API, aplicación web, esquema de base de datos y datos de prueba. Un nombre de imagen con la etiqueta `latest` puede apuntar a diferentes contenidos con el tiempo. [Dibujos de imágenes Docker](https://docs.docker.com/dhi/core-concepts/digests/)
2. **Prepara el entorno de pruebas.** Para las ramas paralelas, crea máquinas virtuales temporales utilizando una plantilla verificada. Alternativamente, puede utilizar instancias independientes de la aplicación. Establece una fecha límite para eliminar estas instancias. En el entorno de pruebas general, decide quién puede actualizarlo durante las pruebas.
3. **Realiza los cambios necesarios.** Obtén la imagen del controlador desde el sistema de almacenamiento, basándose en el identificador especificado. Solo reemplaza el controlador si se confirma su compatibilidad. Al cambiar el formato de los mensajes en la cola, primero verifique el estado de las tareas que ya han sido asignadas, y coordine el orden de actualización de los remitentes y destinatarios.
4. **Espera a que las instancias estén listas y verifica la versión.** Compara los IDs de las imágenes de las instancias en ejecución. Envía una tarea de prueba, luego busca su ID en los registros para saber qué versión del trabajo procesó realmente esa tarea. Esto puede revelar que un proceso más antiguo sigue consumiendo tareas desde la cola compartida.
5. **Verifica los resultados y restaure el entorno.** Guarda el informe, complete las tareas de prueba, elimina el entorno temporal, o vuelva a la versión sincronizada del entorno de prueba. Si los datos han cambiado, verifica cómo restaurarlos de antemano. Volver al estado anterior no cancela el proceso de migración.

!!! result-check "Cómo comprobar el resultado"
    Considera la discrepancia entre el informe de CI y los resultados en preproducción. Según el registro de CI, la versión 42 ha superado todas las pruebas. En preproducción, la API responde con la versión 42, pero el documento de control sigue procesando la versión 41. El testeo del nuevo manejador aún no ha terminado. Identifica la razón del problema de enrutamiento y luego repite el script con un nuevo identificador de tarea.

## Cómo agilizar las comprobaciones con el harness del proyecto {#agent-cycle-harness}

!!! principle "Principio de ingeniería"
    **Dale al agente comandos breves para las diferentes etapas.** Además, especifica qué resultados son suficientes para pasar a la siguiente etapa. Así, se puede aumentar la velocidad, asegurando a la vez que se realizan las comprobaciones necesarias y que se identifican cualquier escenario que pueda pasarse por alto.

En el proyecto de ejemplo, los desarrolladores describieron los comandos necesarios para ejecutar las pruebas en el archivo `Makefile`. A continuación, se explica cómo un agente puede invocar estos comandos desde la terminal. No es necesario instalar ningún programa para leer este capítulo.

| Ejemplo de comando | ¿Qué hace el harness? |
| --- | --- |
| `make test-fast` | Reproduce un error específico en un archivo pequeño. |
| `make test-affected` | Muestra una lista de los componentes afectados, las pruebas que se seleccionaron y las razones por las cuales se eligieron esas pruebas. Cuando el gráfico de dependencias está incompleto, este proceso de ejecución se extiende. |
| `make test-full` | Se inician todas las pruebas, y se registra el número de pruebas que se ejecutaron, las que fallaron y las que se omitieron. |
| `make env-prepare`, `make env-reset` | Crea datos aislados y devuelve **su propio** entorno de prueba al estado original. |
| `make deploy-test`, `make verify-test` | Obtiene el artefacto especificado en el entorno de preproducción designado. También verifica la versión y la escritura de usuario. |
| `make profile-development-cycle` | Se indica la duración de cada etapa, así como el tiempo de espera y los retrasos que se pueden producir durante el proceso. |

**Regla de ejemplo para AGENTS.md:**

> Después de realizar los ajustes locales, empieza por reproducir el defecto. Antes de enviar los cambios, realiza comprobaciones en los componentes afectados. Explica la composición del conjunto e indique cualquier elemento que falte. Espera hasta que se complete el proceso de CI para obtener la versión final. En la fase de prueba, verifica la versión del componente funcional. Si la verificación se bloquea, indica la razón y espera a que se complete la acción que depende de ese resultado.

**¿Cuándo se amortiza una mejora del harness?** Supón que el equipo reduce de 30 a 5 minutos un ciclo de pasos consecutivos sin eliminar ninguna comprobación. En 100 iteraciones se ahorran 2500 minutos, es decir, 41 horas y 40 minutos. Si una persona dedicó cinco horas a la mejora y antes no podía avanzar en otra cosa mientras esperaba, recupera esas cinco horas en 12 iteraciones. Si aprovechaba la espera para otras tareas, estima por separado [cuántas horas de trabajo se liberan de verdad](#agent-team-effort). Incluye también el mantenimiento del harness.

!!! result-check "Cómo comprobar el resultado"
    Compara ambas versiones del proceso, tanto en un programa funcional como en una copia con defectos conocidos. Compara la lista de pruebas realizadas, el tiempo empleado para detectar errores y el tiempo necesario para [aceptar los resultados](#agent-acceptance). Si la ejecución se aceleró debido a que se omitió la última página de la prueba, el aumento en el tiempo dedicado al proceso compensó la pérdida en la cantidad de pruebas realizadas.
