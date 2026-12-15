# Cuándo convertir una comprobación en una habilidad del agente {#agent-skills}

!!! principle "Principio de ingeniería"
    Si continúas explicando el mismo procedimiento a diferentes agentes, **escribe una habilidad que indique cuándo deben utilizarse dichos procedimientos, qué pasos seguir y qué resultados se esperan obtener**. El siguiente agente podrá elegir el procedimiento adecuado para la tarea, y el desarrollador podrá verificar el informe para determinar qué pasos realmente se ejecutaron.

Imagina que desarrollas una aplicación web en varios idiomas. Las etiquetas de los botones y los mensajes de error cambian a menudo. Un agente añade el texto en inglés, otro completa las traducciones y un tercero comprueba la versión antes de publicarla. En ocasiones, los usuarios ven la clave interna `save` en lugar del texto del botón. Cada vez que ocurre, un ingeniero tiene que explicar dónde están los archivos de traducción, cuál sirve de referencia y cómo proceder si las claves no coinciden.

Una **habilidad** describe un procedimiento que se repite. Recorre los pasos *a mano* una vez para identificar cuáles se pueden automatizar. Si basta con un comando conocido, escríbelo directamente en las reglas del proyecto. Merece la pena crear una habilidad cuando el agente tiene que elegir qué hacer, interpretar el resultado y utilizarlo en el paso siguiente.

| ¿Dónde registrar el acuerdo? | Ejemplo de localización |
| --- | --- |
| Reglas del proyecto (`AGENTS.md`) | Antes de realizar cualquier cambio en el conjunto de mensajes, verifica todos los idiomas que son compatibles. |
| Escrito o [un conjunto de pruebas](#agent-regression-suite) | Léase dos diccionarios, encuentra las discrepancias y devuelva un código de salida. |
| Habilidad (`SKILL.md`) | Identifica el diccionario de referencia, verifica las traducciones, investigue cualquier discrepancia y informa los resultados. |
| Comprobación automática de CI | Ejecuta el mismo script cada vez que los diccionarios cambian, incluso si el agente omite la comprobación. |

Puede [dividir el trabajo de verificar la documentación](#agent-docs-rules) de la misma manera. La habilidad ayuda al agente a identificar qué versiones del guía se ven afectadas por un cambio. Un script verifica los comandos que se encuentran en los ejemplos.

**Cómo convertir el trabajo terminado en una habilidad.** Pide al agente que [compare varias implementaciones que hayan funcionado bien](#agent-rule-examples) e identifique los pasos en los que el desarrollador tuvo que tomar una decisión. Por ejemplo, una habilidad para [crear un cuadro de diálogo](#agent-ui-brief) podría explicar cómo encontrar una plantilla adecuada, qué estados de la interfaz conviene comparar y cómo investigar las diferencias visuales. Conserva los tamaños y colores de los campos en los componentes y en el tema visual. Prueba la habilidad con un cuadro de diálogo que no figure entre los ejemplos de partida.

## Cómo escribir un SKILL.md para comprobar claves de traducción {#agent-skill-authoring}

Vamos a crear una habilidad llamada `check-locales` para el agente. Esta habilidad verifica que los archivos de configuración de idioma en inglés y ruso tengan los mismos valores de claves de mensajes (por ejemplo, `save` para el botón «Guardar»). La calidad de la traducción requiere una revisión separada.

**Para esta actividad**, crea un directorio vacío que contenga cuatro subdirectorios: `locales`, `tools`, `check-locales` y `md_protocols`. Necesitará Python 3 y un editor de texto. Ejecuta los comandos desde la raíz del proyecto. Puede realizar cada paso manualmente. Para probar la selección automática de habilidades, necesitará un cliente del agente que lo soporte.

Guarda `{"save":"Save","cancel":"Cancel"}` en `locales/en.json` y `{"save":"Сохранить","cancel":"Отмена"}` en `locales/ru.json`. En este ejemplo, los dos archivos usan UTF-8 y contienen objetos JSON sin anidamiento y sin claves repetidas. Guarda el código siguiente en `tools/check_keys.py`.

```python
import json
import sys
from pathlib import Path


def keys(path):
    data = json.loads(Path(path).read_text(encoding="utf-8"))
    if not isinstance(data, dict) or not all(isinstance(v, str) for v in data.values()):
        raise ValueError(f"{path}: se esperaba un objeto con valores de tipo cadena")
    return set(data)


reference, translation = map(keys, sys.argv[1:])
missing = sorted(reference - translation)
extra = sorted(translation - reference)
print("missing:", missing)
print("extra:", extra)
sys.exit(1 if missing or extra else 0)
```

El script compara conjuntos de claves. No detectará ningún error en la traducción, y ignorará las líneas vacías. Si la aplicación reemplaza el nombre del usuario por `{name}`, esta sustitución debe verificarse por separado. Especifica estas restricciones directamente en la descripción de la habilidad. De lo contrario, el agente podría declarar que la traducción está lista después de solo una ejecución exitosa.

En el formato de Agent Skills, el valor `name` corresponde al nombre de la categoría de habilidad. El cliente agente puede elegir un procedimiento adecuado en función del campo `description`. Añade la siguiente instrucción a `check-locales/SKILL.md`.

```markdown
---
name: check-locales
description: Comprueba si los diccionarios planos en.json y ru.json conservan las mismas claves tras añadir, eliminar o renombrar un mensaje de la interfaz.
---

1. Desde la raíz del proyecto, localiza tools/check_keys.py y ambos diccionarios en locales/.
   Usa en.json como referencia. Si falta un archivo, indica qué paso queda bloqueado.
2. Ejecuta este comando desde la raíz del proyecto
   python3 tools/check_keys.py locales/en.json locales/ru.json
3. Si ambas listas están vacías y el código de salida es 0, las claves coinciden.
   Si el código es 1 y aparecen dos listas, indica qué claves faltan y cuáles sobran.
   Si no se imprime ninguna lista, investiga si falló la ejecución o la lectura de un archivo.
4. Registra la revisión, el comando, la salida, el código de salida y la conclusión en md_protocols/.
   No cambies las traducciones. Esta comprobación no evalúa su calidad.
```

**Prueba el procedimiento en sí.** Ejecuta el comando con los archivos originales. Ambas listas deben estar vacías, y el código de salida debe ser 0. Luego, renombre `cancel` a `close` en `ru.json`. Se espera que aparezcan los errores `missing: ['cancel']` y `extra: ['close']`, con código de salida 1. El número de claves sigue siendo el mismo; por lo tanto, comparar los tamaños de los diccionarios no revelará el problema. Guarda una copia del archivo defectuoso para probar la habilidad y restaurar el archivo original. Agrega ambos casos a la [suite de regresión](#agent-regression-suite).

Las instrucciones son leídas por el agente, y los comandos se ejecutan mediante las herramientas disponibles. Para esta experiencia, es suficiente utilizar Python local. Si algunas comprobaciones se realizan mediante un servicio externo, entonces la herramienta para acceder a ese servicio puede conectarse a través de MCP. [Cómo funciona MCP](#60-mcp) · [Especificaciones de habilidades del agente](https://agentskills.io/specification)

!!! analogy "Analogía cotidiana"
    En el índice de la receta de esta receta, encontrará la receta para «Pastel de Manzana». La receta indica cuándo debemos encender el horno y cómo verificar si el pastel está listo utilizando un palillo. El proceso es similar. La descripción ayuda a elegir la receta adecuada, mientras que las instrucciones guían paso a paso. Finalmente, verificar si la tarea se ha completado correctamente nos permite saber si todo se hizo como se debe.

```{.text .ascii-diagram role="img" aria-label="En el “harness”, las reglas del proyecto y las instrucciones de habilidad guían la elección de las acciones a llevar a cabo. Un comando local y una herramienta MCP ofrecen dos formas de llevar a cabo esa tarea."}
            Entorno de trabajo del agente (harness)

   AGENTS.md                       SKILL.md
   Reglas para                     Cómo revisar los
   todo el proyecto                archivos de traducción
         |                              |
         +--------------+---------------+
                        v
                  Elegir una herramienta
                 /             \
  Comando local                 Herramienta externa
  python3 tools/check_keys.py   por MCP si hace falta
```

!!! result-check "Cómo comprobar el resultado"
    En el nuevo cuadro de diálogo, solicita al agente que siga los pasos descritos en `check-locales/SKILL.md` en el caso en que el nombre de la clave haya sido cambiado. Basándose en el informe, verifica dónde fue que el agente buscó el diccionario de referencia, cómo distinguió entre las dos listas, y si los archivos originales se mantuvieron sin cambios.

## Cómo activar una habilidad en Claude Code {#agent-skill-discovery}

!!! principle "Principio de ingeniería"
    Supongamos que el agente realiza una comprobación de localización cuando todo lo que se solicita es el significado de una palabra. **Aclara cuándo se debe utilizar la habilidad en su descripción.** Prueba las solicitudes que utilizan palabras similares para fines diferentes. Una descripción demasiado amplia puede provocar ejecuciones innecesarias. Una descripción demasiado restringida, por otro lado, puede impedir que el agente encuentre un procedimiento útil.

Para probar `check-locales` en tu instalación de **Claude Code**, copia las instrucciones de `check-locales/SKILL.md` a `.claude/skills/check-locales/SKILL.md` y abre el proyecto en el cliente. Modifica el diccionario y ejecuta `/check-locales`. Si el agente elige la habilidad automáticamente, la descripción le sirve para decidir cuándo usarla. Supón que mañana cambias de cliente y allí no existe el comando `/check-locales`. Para esta tarea basta con indicarle al agente la ruta a `SKILL.md` y pedirle que siga los pasos. Si vas a repetir el procedimiento, averigua dónde busca ese cliente las habilidades del proyecto. [Cómo integrar habilidades en Claude Code](https://code.claude.com/docs/en/skills)

Durante el proceso de carga paso a paso, al principio solo está disponible el directorio de nombres y las descripciones breves. Cuando se selecciona una habilidad, el cliente proporciona sus instrucciones principales. Los archivos adicionales son leídos por el agente según sea necesario. Así, docenas de procedimientos largos no ocupan la ventana durante cada tarea. La ejecución de los comandos depende de las herramientas disponibles, de los permisos actuales y del entorno en el que se ejecuta. Si los datos de prueba no están disponibles, se indican los escenarios que aún necesitan ser probados. [Otro ejemplo de pruebas automatizadas](#agent-regression-suite) · [Cómo agregar soporte para habilidades al cliente](https://agentskills.io/client-implementation/adding-skills-support)

```text
descripciones de habilidades → ¿encaja la tarea en alguna de ellas?
                               ├─ sí → abrir SKILL.md → utilizar el recurso → verificar
                               └─ no → seguir el procedimiento habitual
```

| Pide información para probar la habilidad. | Comportamiento esperado |
| --- | --- |
| «Después de cambiar el nombre del mensaje, compara las claves de los diccionarios ruso e inglés». | Sigue las instrucciones y informa el código de salida, así como ambas listas. |
| «Explica por qué conviene traducir “Cancel” como “Cancelar” en esta pantalla». | Valora la traducción en función de lo que hace el botón. Comparar las claves de traducción no resuelve esa duda. |
| Hay una coma adicional que falta en el diccionario. ¿Por qué el script se bloqueó? | Según el mensaje de error, es necesario distinguir entre los errores que ocurren al leer los datos JSON y aquellos casos en los que no hay ninguna traducción en absoluto. |

!!! result-check "Cómo comprobar el resultado"
    Abre diálogos individuales con el agente para comparar los datos clave y discutir las traducciones. Ten en cuenta en qué casos el agente eligió una habilidad sin ningún indicio directo. Si la selección explícita funciona, pero la selección automática no, revisa la descripción y la configuración del cliente.

## Qué comprobar antes de actualizar una habilidad del agente {#agent-skill-provenance}

!!! principle "Principio de ingeniería"
    Supongamos que recibes una actualización en la habilidad. El nombre de la habilidad permanece inalterado, pero los comandos que ejecuta pueden haber cambiado. **Verifica de dónde proviene la actualización y revisa los cambios en las instrucciones, los scripts y las dependencias.** Por ejemplo, una habilidad que antes utilizaba para comparar diccionarios localmente, ahora podría enviar cadenas de texto a un servicio de traducción.

Imagina que el equipo ha movido las comprobaciones de localización a `scripts/check_all.py` en el directorio de habilidades. Compara los procedimientos antiguos y nuevos antes de permitir que un agente ejecute la actualización en su proyecto.

1. Identifica el repositorio de origen y la revisión en la que se probó la habilidad instalada. Compara el directorio completo de la habilidad con la versión propuesta, incluidos el script y sus dependencias. Anota el identificador del commit verificado para poder recuperar esa versión exacta. Si compruebas la suma de verificación de un archivo comprimido, contrástala con el valor que haya publicado el autor por un canal de confianza.
2. Lee el comando revisado. Si para comparar las claves del diccionario es necesario utilizar una biblioteca de red, una credencial de producción o permiso para escribir en los diccionarios, averigua qué tarea requiere ese acceso. Determina de dónde proviene el nuevo paquete y qué otras cosas instala. Un nombre que coincida con la sugerencia del modelo no es suficiente como prueba.
3. Prueba la actualización en un directorio de prueba, utilizando diccionarios de ejemplo y sin usar credenciales de producción. En un registro en formato Markdown, ubicado en la carpeta `md_protocols/`, anota la revisión y la salida obtenida tanto para los diccionarios originales como para aquellos que contienen datos deliberadamente incorrectos. Para un servidor MCP, verifica también su fuente, versión y el comando que se utilizará para ejecutar la actualización. [Lugares donde se verifican los permisos](#agent-tool-identity) · [Estructura del directorio de habilidades del agente](https://agentskills.io/specification)

!!! result-check "Cómo comprobar el resultado"
    Ejecuta las habilidades antiguas y las actualizadas de forma independiente, utilizando los mismos datos de prueba. Compara los comandos que ejecutan, los permisos que solicitan y las listas de claves que generan. También verifique cómo cada versión reporta la presencia o ausencia de un archivo específico.

## Guía de archivos de instrucciones de Codex {#agent-instruction-discovery}

!!! principle "Principio de ingeniería"
    Un cliente que se lance desde la raíz del proyecto podría olvidarse de las instrucciones que se encuentran en el directorio de un módulo. **Verifica cómo el directorio de trabajo afecta las instrucciones que el cliente carga y qué reglas tienen prioridad.** Por ejemplo, un módulo que importa traducciones podría tener reglas adicionales para preservar los marcadores de mensaje.

**Verifica el final del «S»**. Por defecto, Codex busca el archivo `AGENTS.md`. Si su proyecto ya utiliza el archivo `AGENT.md`, puede establecer `project_doc_fallback_filenames = ["AGENT.md"]`. Dentro de un directorio, el nombre de archivo estándar tiene prioridad sobre el archivo de respaldo. Verifica cómo otros clientes encuentran las instrucciones antes de depender del mismo comportamiento. [Instrucciones del proyecto en Codex](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

Cuando inicias la ejecución de Codex en un repositorio Git, este primero lee las instrucciones personales que tienes en el directorio principal de Codex (generalmente `~/.codex`). Luego, recopila las instrucciones del proyecto desde la raíz del repositorio hasta el directorio de trabajo. Se lee como máximo un archivo de instrucciones por directorio. Dentro de un mismo directorio, el archivo `AGENTS.override.md` tiene prioridad sobre el archivo `AGENTS.md`. Los archivos que se encuentran más cerca del directorio de trabajo refinan las reglas generales.

Supongamos que su equipo mantiene las reglas de importación de traducciones en el archivo `services/import/AGENTS.md`. Si inicia Codex desde la raíz del proyecto, la cadena de instrucciones inicial no incluirá automáticamente este archivo anidado. Si lo inicia desde `services/import` y la regla sigue sin tener efecto, verifica el tamaño total de las instrucciones del proyecto. El límite predeterminado para `project_doc_max_bytes` es de 32 KiB. Si las instrucciones de nivel superior utilizan toda la capacidad permitida, es posible que el cliente nunca llegue a la regla local. [Cómo Codex descubre las instrucciones](https://learn.chatgpt.com/docs/agent-configuration/agents-md)

!!! result-check "Cómo comprobar el resultado"
    Supongamos que las instrucciones locales requieren que se verifique si hay posibles espacios reservados en las traducciones. Inicia el proceso de comprobación dos veces: una desde la raíz del proyecto y otra desde `services/import`. Asigna la misma tarea a ambas sesiones, utilizando un archivo de ejemplo en el que falten los espacios reservados. Pídele al agente que identifique la fuente de la regla. Compara las rutas de acceso de los archivos, los comandos que se ejecutan realmente y los mensajes relacionados con los espacios reservados que no están presentes. Si los resultados coinciden, verifica dónde cada sesión obtuvo la regla.
