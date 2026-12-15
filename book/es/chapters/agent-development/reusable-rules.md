# Cómo extraer reglas de ingeniería de un proyecto existente con ayuda de un agente {#agent-reusable-rules data-edition-fallback="agent-repo-instructions"}

Imagina que revisas una función de exportación que acaba de escribir un agente. Por tercera vez este mes dejas el mismo comentario. «Fíjate en cómo funciona el exportador de informes que ya tenemos. El usuario nunca debe descargar un archivo incompleto, aunque la exportación se interrumpa a mitad del proceso». El agente corrige el código. A la semana siguiente, otro agente añade un formato nuevo y tienes que volver a explicar el mismo requisito.

**Cada solución de ingeniería de calidad que necesita replicarse varias veces en el proyecto tiene sentido si se puede convertir en una regla accesible para los agentes.** Proporciona ejemplos de cómo se puede aplicar esta regla, así como las formas en que se pueden detectar las infracciones. Si es suficiente llamar a una sola función común para implementar la regla, haz que esta función sea accesible para todos los módulos necesarios.

El agente puede manejar la parte más laboriosa de este trabajo. Pídele que examine varias implementaciones, analiza las razones de sus diferencias y proponga una regla que pueda ser probada en la próxima tarea.

## Cómo pedir al agente que busque buenos ejemplos para el código nuevo {#agent-rule-examples}

!!! principle "Principio de ingeniería"
    **Indica qué propiedades de la solución desea conservar.** Pídele al agente que encuentre varias implementaciones que cumplan con los mismos requisitos. Debe identificarse al menos un caso en el que este enfoque no funcione. Esto facilita la separación de los aspectos útiles de la solución de los detalles de un único módulo.

Imagina un servicio de informes que exporta facturas en CSV y actas en PDF. En la primera exportación, el botón de descarga solo aparece cuando el archivo se ha guardado por completo. Mientras se prepara una actualización, el mismo botón permite descargar la versión anterior. Si la exportación se interrumpe, el usuario debe poder ver la causa y seguir descargando el último archivo completo. El equipo quiere añadir más formatos.

**Cómo pedirle al agente que estudie el código existente**

> Miren cómo se implementa la exportación de facturas y recibos en nuestro proyecto. Crear un conjunto de reglas según las cuales otro agente puede agregar un nuevo formato. Por ahora, solo está permitido leer los datos.
>
> Sigue el camino que va desde la solicitud hasta el proceso de descarga. Identifica quién es responsable de seleccionar los datos, crear archivos, permitir la descarga y manejar los errores. Compara el código general, las pruebas, las especificaciones actuales y las soluciones arquitecturales. Indica las revisiones, los caminos a los archivos y los nombres de las funciones involucradas.
>
> Para cada regla propuesta, explica qué tipo de error se protege, en qué áreas se aplica, qué excepciones existen y cómo se pueden detectar las infracciones. Proporciona ejemplos de implementaciones correctas y ejemplos de implementaciones incorrectas. Además, señala cualquier discrepancia entre los módulos, así como los problemas que requieren una solución por parte del equipo.

**Cómo leer los resultados de la investigación.** Imagina que un agente ha devuelto tal tabla. Los nombres de las funciones y los archivos se refieren al proyecto de entrenamiento.

| Dónde buscó el agente | Qué encontró | Qué puedes deducir |
| --- | --- | --- |
| `export_invoices` en `invoices/csv.py` | Escribe en un archivo temporal y llama a `publish_report` después de cerrarlo. | La escritura del archivo y su publicación son pasos separados. |
| `export_act` en `acts/pdf.py` | Escribe en un almacén privado y pasa el objeto terminado a `publish_report`. | Ambos módulos publican el archivo mediante `publish_report`, pero lo preparan en lugares distintos. |
| `publish_report` en `reports/catalog.py` | Actualiza el enlace en el catálogo de informes disponibles. Las descargas pasan por ese catálogo. | Comprueba si es posible acceder al archivo incompleto sin pasar por el catálogo. |
| Prueba de interrupción de la escritura en `tests/test_export.py` | Tras un fallo se sigue descargando el archivo anterior. | La prueba confirma que la versión anterior sigue intacta. Queda por comprobar si se puede descargar el archivo nuevo mientras se está escribiendo. |

La regla «Todos los formatos deben exportarse primero a un archivo temporal en disco» descartaría una implementación válida para PDF. Expresa el requisito común desde el punto de vista de quien descarga el informe. **Hasta que termine de escribirse la nueva versión, el enlace de descarga debe seguir apuntando a la última versión completa.** En la primera exportación aún no hay una versión anterior, así que el enlace solo aparece cuando el archivo está listo.

!!! result-check "Cómo comprobar el resultado"
    Dale al agente un tercer caso. El archivo ZIP se crea en partes y se almacena en un lugar seguro. ¿Se puede utilizar este método sin tener que tener un archivo local? Sí, siempre y cuando el archivo incompleto no sea accesible para el usuario. Solo después de que el proceso se complete con éxito, el mecanismo público abrirá la versión final del archivo. Indica dónde se cumplen ambas condiciones.

## Cómo distinguir una convención del proyecto de una excepción heredada {#agent-rule-exceptions}

!!! principle "Principio de ingeniería"
    **Antes de recomendar un modelo para el nuevo código, es necesario determinar qué tan bien el equipo logró resolver el problema, y si su solución sigue funcionando hoy en día.** Los métodos más comunes pueden volverse obsoletos con el tiempo, mientras que los ejemplos más innovadores podrían ser simplemente experimentos que aún no han sido completamente probados.

Supongamos que el agente examinó 30 módulos para la exportación de informes. En 25 de estos módulos, los archivos se escriben directamente en el destino donde el usuario los descargará. Solo cinco módulos llaman a la función `publish_report`, lo que permite que los archivos listos para su uso estén disponibles para la descarga. Si simplemente pedimos que se haga lo mismo en la mayoría de los módulos, entonces el nuevo método de exportación heredará los mismos errores que antes.

¿Cómo sabes qué ejemplo utilizar como base?

1. **Verifica las asignaciones de los módulos.** El informe para su descarga y el flujo de eventos de diagnóstico resuelven diferentes problemas. El observador de eventos puede requerir que cada entrada se muestre de inmediato. Verifica si las implementaciones comparadas pertenecen a la misma categoría de problemas.
2. **Encuentra el momento en que se cambió la decisión.** Pídele al agente que rastree el aparecimiento de la función general en la historia de Git. En nuestro ejemplo, después del incidente con el archivo incompleto, el equipo escribió en la solución que todas las nuevas exportaciones para descarga debían pasar por un directorio específico. Cinco módulos ya han sido transferidos, y los demás están a la espera de ser migrados.
3. **Compara las condiciones acordadas con el código real utilizado.** Asegúrate de que el módulo de referencia se utilice en la versión lanzada, y de que pasen las pruebas sin ningún error. Si el único ejemplo se encuentra en un prototipo deshabilitado, indica esto en el informe.
4. **Considera las contradicciones antes de realizar cualquier cambio en las instrucciones.** Si la especificación actual y las decisiones arquitecturales entran en conflicto, proporcione tanto la especificación como un escenario detallado en el que los resultados difieren. Hasta que se proporcionen aclaraciones adicionales, deja las conclusiones controvertidas como propuestas.

**Cómo limitar las excepciones.** En el registro de migración, anota qué módulos antiguos todavía utilizan la escritura directa. Indica los riesgos que implica y quién es responsable de la migración. Además, especifica la ruta y la ubicación donde ocurre la llamada. Permitir temporalmente una llamada específica no aplica a las nuevas funciones que se encuentran en el mismo directorio.

!!! result-check "Cómo comprobar el resultado"
    Supongamos que ayer, 25 módulos escribieron sus informes directamente en la carpeta de descargas. Hoy en día, un módulo antiguo fue transferido a la función `publish_report`, y se agregó un mecanismo de informes directo al nuevo módulo. El contador sigue indicando 25. Compara las listas de llamadas antes y después de los cambios. El nuevo enfoque debe incluirse en el informe, mientras que la sección corregida debe eliminarse de la lista de excepciones.

## Cómo convertir un ejemplo de código en una regla, una habilidad y una comprobación {#agent-rule-adoption}

!!! principle "Principio de ingeniería"
    **Coloca cada parte de la solución en el lugar donde ayude a realizar la siguiente tarea.** Una función compartida te evita tener que implementar la misma lógica dos veces. Una instrucción breve indica al agente dónde encontrarla. Una habilidad describe las decisiones que deben tomarse y en qué orden. Una prueba fallida identifica qué garantía el programa no cumple.

```{.text .ascii-diagram role="img" aria-label="Un agente propone una regla basada en varias implementaciones. El equipo la verifica contra un nuevo caso y una excepción, antes de adoptarla."}
Implementaciones + requisitos + historial de cambios
                     |
                     v
            Propuesta del agente
                     |
           Caso nuevo y excepción
                     |
                     v
           Decisión del equipo de desarrollo
             /       |       \
            v        v        v
      Reglas        Código  Pruebas
```

**Ejemplo de entrada en AGENTS.md**

> Al agregar un informe para descargar, publique el archivo completado utilizando `reports/catalog.py::publish_report`. Mantén el acceso al archivo de la versión anterior hasta que se complete la grabación. En un sistema de almacenamiento cerrado, utiliza `acts/pdf.py::export_act`. Verifica si la publicación fue exitosa y si la grabación se interrumpió. Existen requisitos separados para los flujos de eventos.

| ¿Dónde registrar la decisión? | ¿Qué quedará en el proyecto después de que se complete el diálogo? |
| --- | --- |
| Código de la biblioteca | Una única operación cambia la versión del informe que queda disponible. Cada módulo de exportación le pasa el archivo terminado. |
| Documentación de la arquitectura | Las razones para elegir esta opción, los límites de su aplicación y las condiciones para revisar la decisión… |
| [Habilidad definida en SKILL.md](#agent-skill-authoring) | Cómo encontrar un exportador adecuado, elegir la forma de preparar el archivo, simular la pausa durante la grabación y presentar los resultados de la revisión. |
| Las comprobaciones estructurales en CI | La lista de las nuevas ubicaciones donde el exportador escribe directamente en el archivo descargable, o donde ellos mismos cambian el enlace en el directorio. El informe indica qué módulos han sido verificados con éxito. |
| Prueba de comportamiento | Durante el proceso de escritura, después de que ocurra un error y después de que la publicación tenga éxito, el usuario recibe exactamente la versión que esperaba. |

Si un agente solo necesita una referencia a las funciones y comandos utilizados para ejecutar pruebas, entonces no es necesario crear una habilidad separada. Las instrucciones que contienen el algoritmo completo de la biblioteca se volverán obsoletas con el tiempo. Cuando cambie el mecanismo de publicación, asegúrate de mantener la regla de que los resultados sean visibles y actualiza la referencia a la implementación.

**Cómo probar la regla en otro agente.** Abre un nuevo diálogo, sin ningún historial de discusiones previas. Pídele al agente que exporte el archivo en formato ZIP en una copia de trabajo separada. Especifica la tarea del usuario en la solicitud, pero no sugiera el nombre de la función. Verifica si el agente puede encontrar una operación común, evitar copiar excepciones temporales y qué pruebas propondrá. Luego, dale al agente la tarea de generar el flujo de eventos. Si el agente retrasa todos los eventos hasta que se complete la tarea, reduzca el alcance de las instrucciones.

!!! result-check "Cómo comprobar el resultado"
    Para una nueva exportación, prepárate con dos versiones con contenidos diferentes. Haz una pausa en la grabación de la segunda versión en medio del proceso, y luego descargue el informe utilizando el método habitual. Repite el proceso de descarga después de simular un error, y luego después de un reinicio exitoso. La secuencia esperada es: primera versión, primera versión, segunda versión en su totalidad. Si se viola esta secuencia, identifica dónde se rompen las reglas y investigue los procesos de implementación y verificación.
