# Cómo mantener al día la documentación del proyecto al trabajar con agentes {#agent-docs data-edition-fallback="agent-project-records"}

Supongamos que un agente agrega la opción de exportación en formato JSON para los informes. Durante las pruebas, se dio cuenta de que el programa ahora generaba JSON incluso cuando el llamador omite el formato. El agente actualiza el archivo `README.md` para describir lo que realmente hace el programa. El código y la documentación coinciden. Entonces, ¿por qué el trabajo de generación de informes nocturnos dejó de funcionar?

El script de procesamiento durante la noche llamó a la utilidad, sin especificar ningún parámetro, y esperaba un archivo CSV como entrada. El equipo estuvo de acuerdo en mantener este comportamiento sin cambios. El agente interpretó esto como una nueva regla y ignoró las discrepancias que, de otra manera, podrían ayudar a detectar errores antes de que se reportaran.

## Cuándo actualizar las especificaciones, las instrucciones y la documentación de arquitectura {#agent-docs-timing}

!!! principle "Principio de ingeniería"
    **Antes de la implementación, identifica qué aspectos necesitan ser modificados y qué comportamientos deben mantenerse.** Antes de fusionar el código, pruébalo en una sola versión del código y de la implementación, así como en las instrucciones para los usuarios. Las especificaciones constituyen un criterio independiente para el testeo, y un ejemplo de la documentación muestra si el lector puede lograr los resultados deseados.

**Ejemplo para analizar.** Imagina una herramienta en cuya versión 1.4 el comando `report export` genera un CSV. La versión 1.5 añadirá la opción de exportar en JSON con `report export --format json`. El comando original deberá seguir generando un CSV. Puedes seguir el ejemplo sin instalar nada.

| Cuándo | Lo que hacen el desarrollador y el agente juntos |
| --- | --- |
| Antes de la primera edición | Se compara la especificación con la versión 1.4 y se identifican los usuarios que dependen de las antiguas instrucciones. Esto incluye el script nocturno. En `md_specs/export.md`, se registran tanto las llamadas a las funciones como los formatos esperados para la versión 1.5. |
| Durante la implementación | Si los límites de los módulos cambian, el diagrama en `docs/architecture/` se actualiza correspondientemente. Por ejemplo, muestra que el módulo de generación de informes selecciona ciertas líneas de texto, mientras que el módulo de exportación determina el formato deseado. El protocolo también indica qué comandos ya han sido verificados. |
| Antes de fusionar… | Actualiza la referencia de comandos y los ejemplos en formato Markdown, dentro de la misma interfaz de edición. Durante el proceso de compilación, se duplican ambos ejemplos de las ramas verificadas, y se compara el contenido de los archivos exportados con los datos originales. |
| En el momento del lanzamiento… | Se verifica qué versión de las instrucciones se está publicando. Actualmente, solo está disponible la versión 1.4 para los usuarios. El ejemplo con JSON indica «A partir de la versión 1.5» o deja esto como una nota para futuras versiones en la documentación. |

Escribe un borrador de las instrucciones antes de implementarlas realmente. Si no está claro en el borrador cómo elegir el formato del informe, aclare la sintaxis de los comandos de exportación (por ejemplo, `report export --format json`). Durante el proceso de reescritura interna, sin cambiar los comandos, el comportamiento o los dispositivos de los módulos, es suficiente asegurar que las instrucciones originales sigan siendo válidas.

Cuando el agente transfiere los términos acordados de la comunicación escrita a las especificaciones, verifica si su [propuesta de implementación](#agent-design-evidence) se ha convertido en una exigencia obligatoria. Por ejemplo, el equipo ha acordado apoyar el formato JSON, pero tú propusiste crear un registro para los formatos. Dado que la decisión respecto al registro aún no se ha tomado, manténgalo como una de las opciones de implementación. De lo contrario, el siguiente agente podría comenzar creando un registro, incluso si agregar solo una función para la serialización JSON es suficiente.

**Cómo resolver las discrepancias.** Primero, asegúrate de que esté comparando la descripción y el programa para una misma versión. Luego, encuentra un requisito consistente para la corrección. En el ejemplo del procesamiento nocturno, tanto el código como la nueva versión del archivo README deben ser corregidos.

```{.text .ascii-diagram role="img" aria-label="Si el comportamiento esperado está de acuerdo, compara tanto el código como la documentación con él, y corrija cualquier discrepancia. Si hay algo que no está claro, resuelva primero ese requisito."}
              ¿Qué formato se promete por defecto?
                     /                       \
             Se exige CSV                  Sin decidir
                    |                            |
        +-----------+-----------+                v
        v                       v          Preguntar a
  ¿Qué genera            ¿Qué dice la      quien dirige
  el código?             documentación?    la funcionalidad
        |                       |
  Si es JSON,            Si es JSON,
  corregir el código     corregir la guía
```

Después de corregir las breves instrucciones que se encuentran en el archivo README, se puede redactar de nuevo de la siguiente manera:

> El comando `report export` genera un archivo en formato CSV. A partir de la versión 1.5, se puede utilizar el comando `report export --format json` para exportar los resultados en formato JSON. Los scripts que leen archivos CSV pueden ejecutarse sin ningún cambio.

Si los desarrolladores deciden cambiar el formato predeterminado, primero es necesario discutir la transición con los propietarios de los scripts que leen archivos CSV. Se deben actualizar los requisitos, las pruebas y las instrucciones relacionadas con la transición. Además, hay que mantener un registro de cómo se manejó la versión 1.4.

!!! result-check "Cómo comprobar el resultado"
    Supongamos que en la versión 1.5, ambos comandos utilizados para exportar el informe terminaban con un código de 0. El primer resultado debe ser analizado tal como lo hizo el script nocturno. El segundo resultado debe ser procesado como JSON. Se deben comparar los identificadores y las sumas presentes en ambos informes con los valores esperados para el conjunto de datos dado. El código 0 por sí solo no indica ningún formato o completitud del informe.

## Cómo repartir el trabajo de documentación entre AGENTS.md, las habilidades del agente y la CI {#agent-docs-rules}

!!! principle "Principio de ingeniería"
    **En las reglas del proyecto, especifica bajo qué circunstancias el agente debe revisar la documentación.** Los procedimientos repetidos deben establecerse como habilidades y las verificaciones únicas deben automatizarse. Así, los desarrolladores no tendrán que recordar cada paso involucrado con cada revisión.

**Ejemplo de regla para `AGENTS.md`**

```markdown
Cuando cambie un comando, un ajuste o una respuesta de la API, localiza
las instrucciones y los ejemplos afectados. Contrasta el comportamiento
con la especificación. Comunica las discrepancias al desarrollador y pide
su aprobación antes de modificar un requisito. Actualiza las instrucciones
y los ejemplos en el mismo parche que el código. Antes de entregar, enumera
los ejemplos verificados, la versión y los resultados. Si alguno no se pudo
compilar o ejecutar, explica por qué.
```

Para una sola orden, es suficiente tener las reglas y las referencias relacionadas con el script de prueba. Si el proyecto incluye un manual, junto con instrucciones para utilizar la interfaz de línea de comando, y varias versiones de la API, entonces el proceso de verificación de la consistencia puede describirse de manera sencilla en [Habilidades para el agente](#agent-skill-authoring).

**Extracto de un procedimiento en el archivo `SKILL.md`.**

1. Basándose en los cambios en el código, determina qué ha cambiado para el usuario. Si un parámetro ha sido renombrado, busca ambos nombres en la documentación. Revisa los ejemplos de llamadas y las descripciones de los resultados sin ningún parámetro.
2. Determina la fuente de donde proviene cada fragmento de texto. Si la referencia de la API está compilada a partir de un diagrama, corrige el error en la fuente y compila nuevamente la referencia. La edición manual de la página completada se eliminará durante la próxima compilación.
3. En una versión limpia del código fuente, repite las instrucciones para los datos de prueba. Registra tanto los resultados esperados como los resultados reales. Además, especifica qué preguntas requieren una solución por parte del desarrollador.

**¿Qué asignar al sistema de automatización?** Incluye una comprobación de los enlaces y ejemplos de la documentación en el «harness». Ejecúlelo en la fase de CI antes de realizar la fusión. Por ejemplo, el script extrae los ejemplos exportados que están marcados en la documentación, los compara con el conjunto de comandos permitidos y los ejecuta en un entorno aislado, utilizando datos ficticios. Si la prueba ejecuta su propia versión del comando, los errores en la documentación podrían pasar desapercibidos.

!!! result-check "Cómo comprobar el resultado"
    En una copia separada de la documentación, reemplaza `--format` por el parámetro inexistente `--fromat`. La comprobación debe indicar que el ejemplo está dañado. Restaura la ortografía correcta y vuelve a realizar la comprobación. Si ambas pruebas son exitosas, determina qué texto realmente está siendo verificado por CI.

## Cómo detectar archivos Markdown desactualizados o contradictorios {#agent-docs-audit}

!!! principle "Principio de ingeniería"
    **Para cada regla, determina dónde encontrará el lector su versión actual de la regla y a qué versión pertenece.** Cuando varios agentes actualizan de forma independiente copias de las instrucciones, incluso una fecha reciente de revisión no garantiza que esté obteniendo la descripción correcta.

Comienza con una acción definida por el usuario. Pídele al agente que encuentre todos los lugares en los que se describe la descripción del informe, incluyendo los enlaces desde `AGENTS.md`, así como las habilidades y las instrucciones iniciales para el proyecto. Para cada coincidencia, determina el propósito del documento.

| Lo que encontró el agente | ¿Qué hacer? |
| --- | --- |
| Las instrucciones completas para la exportación se encuentran en el archivo README y en la guía de usuario. | Incluye un breve ejemplo de funcionamiento en el archivo README, junto con una referencia a los parámetros en el archivo `docs/export.md`. Revisar el ejemplo junto con las instrucciones. |
| La ayuda de la versión 1.4 omite `--format` | Guarda la referencia con una etiqueta de versión clara. La utilidad de versión 1.4 aún no admite este parámetro. |
| En `md_protocols/`, hay una ejecución que no tuvo éxito y que debe ser corregida. | Guarda la observación original. Añade un enlace hacia el recheck y la versión con las correcciones. |
| Las instrucciones internas ya no son válidas, pero la habilidad del agente sigue siendo importante. | Primero, mueva la información útil y actualiza los enlaces. Si la dirección antigua sigue siendo utilizada desde el exterior, mantén un enlace que indique esa dirección para su reemplazo. |

**Cuándo revisar los controles.** Cuando se elimina una función, también se deben eliminar cualquier ejemplo obsoleto, referencias y consejos para corregir errores de la documentación actual. Antes de lanzar la versión, realiza los controles básicos según las instrucciones de esta versión. Revisar regularmente las páginas que cambian con frecuencia, como las instrucciones para restaurar desde una copia de seguridad después de actualizar el sistema de almacenamiento. Si se encuentran errores con frecuencia en una sección específica, incluir esa sección en la revisión del módulo correspondiente.

Si una guía apunta a un módulo como ejemplo para un nuevo código, marca [Si el equipo todavía recomienda ese enfoque](#agent-rule-exceptions). Un enlace puede seguir funcionando mucho tiempo después de que el módulo se haya retenido solo por compatibilidad. Identificar el reemplazo actual y explicar por qué el viejo ejemplo sigue ahí.

**Instrucciones para un revisor independiente**

> Consulta las especificaciones para obtener instrucciones sobre cómo exportar datos en la versión 1.5. Empieza examinando el archivo README como nuevo usuario. Compara los comandos descritos en el archivo README con los resultados reales obtenidos de los datos de prueba. Para cada discrepancia, especifica el archivo, el número de línea, la versión, el resultado esperado y el resultado real. Además, enumere cualquier referencia obsoleta y las preguntas respecto a las cuales no existe consenso sobre los requisitos. Por ahora, no realice ningún cambio.

!!! result-check "Cómo comprobar el resultado"
    Abrir un nuevo diálogo con el agente, sin ninguna correspondencia previa. Proporciona la versión de la herramienta, los datos de prueba y un enlace al archivo README. ¿Puede obtener ambos informes, explicar la elección del formato para el script nocturno e identificar las limitaciones de la versión 1.4, sin ningún indicio del autor con respecto a la edición?
