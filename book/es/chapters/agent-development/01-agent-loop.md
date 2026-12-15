# Parte 4. Desarrollo de software con agentes {#agent-development}

!!! principle "Principio de ingeniería"
    Supongamos que un agente te explica cómo piensa corregir un error. ¿Cómo puedes saber qué ha hecho hasta ahora? **Pídele que te muestre el comando que ejecutó y el resultado** (por ejemplo, una consulta del estado de un pedido y la respuesta del programa). La salida te permitirá comprobar si el agente ha reproducido el problema que describe el usuario.

**Cómo leer esta parte.** Puedes consultar por separado los capítulos dedicados a elegir un enfoque, preparar un repositorio, revisar cambios y traspasar una tarea. Cada uno aborda un problema de ingeniería. Las instrucciones para proyectos hipotéticos ilustran cómo trabajar con el agente. Los ejercicios prácticos incluyen los archivos y los resultados esperados para que puedas reproducirlos en tu equipo.

**Entorno para el ejercicio de búsqueda de pedidos.** Crea un directorio vacío. Necesitas un editor, un terminal y Python 3 con su biblioteca estándar. Comprueba la versión con `python3 --version`. Basta con saber leer funciones de Python y ejecutar un comando desde el directorio que contiene el archivo. Guarda primero [orders.py](#agent-order-example) y después añade [las pruebas](#agent-script-parity). Conserva ambos archivos para los ejercicios de aceptación y revisión. También puedes comprobar la búsqueda a mano.

Imagina que mantienes el sistema de búsqueda de pedidos de dos tiendas de una cadena, Depot y Passage. Un operador de Passage avisa al equipo de soporte. «Busco el pedido A-17 y la pantalla dice “Listo para recoger”, pero el cliente ya ha recibido la notificación de envío». Al consultar los registros, el equipo confirma que el pedido de Passage ya se ha enviado. En Depot hay **otro pedido con el mismo número**, y ese sí está listo para recoger. Tienes el aviso del operador y dos resultados conocidos. ¿Por dónde empezarías?

Si ya delegas tareas de desarrollo, [elige qué habilidades quieres seguir ejercitando](#agent-core-skills) y [comprueba si entiendes los cambios del proyecto](#agent-engineering-control). Para aprender una tecnología nueva, [prueba a usar el agente como mentor](#agent-learning).

Para aplicar estas ideas a tu proyecto, empieza por [el entorno de trabajo del agente](#agent-harness) y [la estructura de directorios del proyecto](#agent-project-records). Tras los primeros cambios, decide [si conviene iniciar el siguiente incremento](#agent-entropy-routine). Usa la [lista de comprobación](#agent-practice-checklist) para evaluar tu forma de trabajar.

## Cómo trabaja un agente en un repositorio {#agent-loop}

Para que un agente corrija la búsqueda, abre el directorio del ejercicio que contiene `orders.py` en [Claude Code](https://code.claude.com/docs/en/overview), [OpenCode](https://opencode.ai/docs/) u otro cliente de agentes. Llamaremos **sesión de trabajo con el agente** a la conversación y a las acciones que el agente realiza durante ella. Dale permiso para acceder a ese directorio local y ejecutar Python. Los tres pedidos ficticios se pueden consultar sin conexión a la red, sin credenciales de las tiendas y sin acceso a una base de datos de producción. Los ejemplos se probaron con Python 3.12.

Tú defines el objetivo y el resultado que esperas. El modelo propone un paso, por ejemplo, localizar la función de búsqueda. El cliente del agente comprueba los permisos, ejecuta el comando autorizado y devuelve la salida al modelo. Con esos datos, el modelo puede elegir la siguiente comprobación, hacerte una pregunta o mostrarte el resultado. [Cómo solicita el modelo el uso de una herramienta](#43-tool-use-function-calling)

```{.text .ascii-diagram role="img" aria-label="El modelo propone el siguiente paso. El cliente ejecuta una orden permitida y devuelve su resultado al modelo. El modelo utiliza esa información para decidir qué hacer a continuación."}
Objetivo y criterios de aceptación
  |
  v
El modelo elige el siguiente paso <----------+
  |                                          |
  +--> Pregunta o informe de resultados      |
  |                                          |
  v                                          |
El cliente valida los permisos               |
  |                                          |
  +--> Comando permitido --> salida ---------+
```

!!! result-check "Cómo comprobar el resultado"
    Toma el primer comando, `python3 --version`. Basándote en su salida y en el código que genera, puedes determinar si Python está en ejecución y qué versión está disponible. Para obtener información sobre el proceso de búsqueda, necesitas ejecutar el comando con un número específico.

## Cómo comprobar la búsqueda de pedidos en dos tiendas {#agent-first-observation}

!!! principle "Principio de ingeniería"
    Un algoritmo con errores puede, aun así, producir respuestas correctas de forma aleatoria. **Elige dos casos en los que uno de los parámetros importantes difiere (por ejemplo, una tienda con el mismo número de pedido, pero con respuestas diferentes).** Así, se puede determinar si el programa tiene en cuenta esta característica.

### El programa de búsqueda orders.py y sus datos de prueba {#agent-order-example}

<span id="agent-index-example"></span>

Empieza con la **versión correcta del programa de búsqueda de pedidos**. El pedido A-17 se encuentra en dos tiendas, y cada pedido tiene su propio estado. Luego, es necesario cambiar una línea en la copia del archivo `orders.py`, de modo que la búsqueda devuelva el estado de un pedido proveniente de otra tienda. `depot` y `passage` son los códigos de las dos tiendas a las que el operador tiene acceso. Presta atención también al tercer pedido. La cajera ha guardado su número de pedido, con espacios al final.

| Tienda | Número de pedido tal como se guardó | Estado |
| --- | --- | --- |
| `depot` (Depot) | `A-17` | Listo para recoger |
| `passage` (Passage) | `A-17` | Enviado |
| `depot` (Depot) | `" B-04 "` | En preparación |

Guarda el ejemplo de trabajo como `orders.py`. La función `main` pasa la lista de pedidos, el código y el número del pedido a la función `find_status`. La consulta devuelve el estado del primer registro que coincida con tanto la tienda como el número de pedido normalizado. La función `number_key` aplica las mismas operaciones a la entrada y al número almacenado. Elimina los espacios en blanco al principio y al final del número y convierte las letras en mayúsculas para compararlos. En caso de éxito, el comando imprime el estado y termina con código 0. Si el pedido no se encuentra en la tienda seleccionada, se imprime «Pedido no encontrado» y se termina con código 1.

```python
import argparse

ORDERS = [
    ("depot", "A-17", "Listo para recoger"),
    ("passage", "A-17", "Enviado"),
    ("depot", " B-04 ", "En preparación"),
]


def number_key(text):
    return text.strip().casefold()


def find_status(orders, store, number):
    key = number_key(number)
    for order_store, order_number, status in orders:
        if order_store == store and number_key(order_number) == key:
            return status
    return None


def main():
    parser = argparse.ArgumentParser()
    parser.add_argument("--store", required=True)
    parser.add_argument("--number", required=True)
    args = parser.parse_args()
    status = find_status(ORDERS, args.store, args.number)
    if status is None:
        print("Pedido no encontrado")
        return 1
    print(status)
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```

!!! result-check "Cómo comprobar el resultado"
    Usa la tabla de pedidos para predecir qué estado debería ver el operador de cada tienda al consultar A-17. Con la versión correcta de `orders.py`, ejecuta `python3 orders.py --store depot --number A-17`. Sustituye `depot` por `passage` y vuelve a ejecutar el comando. Compara cada resultado con los datos del pedido A-17 de la tienda correspondiente.

### Cómo reproducir el fallo de búsqueda y comprobar la corrección {#agent-first-run}

!!! principle "Principio de ingeniería"
    Si el error no vuelve a ocurrir, es difícil determinar si los cambios realmente han ayudado. **Antes de realizar cualquier cambio en el código, mantén al menos un ejemplo del error (el orden de ejecución, los datos de prueba, las respuestas esperadas y las respuestas reales).** El mismo ejemplo mostrará qué ha cambiado después de la corrección.

Guarda el archivo `orders.py` correcto en la carpeta adyacente para una verificación posterior. En la carpeta de entrenamiento, abre el archivo `orders.py` y elimina solo la condición `order_store == store and` de los criterios de búsqueda. La línea restante debe ser `if number_key(order_number) == key:`.

En el directorio del ejercicio, ejecuta `python3 orders.py --store depot --number A-17` y `python3 orders.py --store passage --number A-17`. Al faltar la comprobación de la tienda, ambas consultas devuelven «Listo para recoger». Sin embargo, el pedido de Passage ya se ha enviado. Abre ese directorio en el cliente del agente y asígnale la siguiente tarea.

> El pedido A-17 de Passage ya se ha enviado, pero la búsqueda muestra «Listo para recoger». Reproduce el fallo que ha comunicado el operador y corrige la búsqueda. Anota en el registro de sesión en Markdown `md_protocols/20261210T101500Z-order-status-claude.md` los comandos y las respuestas reales de las dos tiendas antes y después del cambio. Conserva intactos los registros de pedidos originales.

Aquí hay dos comandos para verificar el texto antes y después de la edición. Estos comandos pueden ejecutarse de forma independiente.

```bash
python3 orders.py --store depot --number A-17
python3 orders.py --store passage --number A-17
```

Antes de la corrección, ambas consultas encuentran el primer registro con el número A-17. Los dos comandos muestran «Listo para recoger» y terminan con el código 0. Compara la versión corregida con el ejemplo original. La tienda y el número deben coincidir en un mismo registro. Repite los dos comandos. En Bash, ejecuta `echo $?` inmediatamente después de cada uno para ver su código de salida.

!!! result-check "Cómo comprobar el resultado"
    Compara los resultados de la búsqueda de A-17 en las dos tiendas antes y después de corregir `orders.py`. Tras la corrección, `depot` debe seguir devolviendo «Listo para recoger» y `passage` debe devolver «Enviado». Ambos comandos deben terminar con el código 0.

## Qué hacer si el agente sigue modificando el código y el fallo persiste {#agent-debug-hypotheses}

!!! principle "Principio de ingeniería"
    Supongamos que el agente ha modificado varias veces un módulo y el fallo persiste. **Pídele que deje de editar el código y siga una sola solicitud de un módulo a otro. Por ejemplo, ¿qué código de tienda envió el formulario y cuál recibió la función de búsqueda?** La primera diferencia con los datos esperados te ayudará a decidir qué hipótesis comprobar a continuación.

Imagina que el servicio ya tiene un formulario web. Al consultar A-17 en Passage desde la línea de comandos, obtienes «Enviado». En la pantalla del operador sigue apareciendo «Listo para recoger». El agente propone reescribir `find_status` otra vez. Quizá el formulario envíe el código de otra tienda. También podría recibir la respuesta correcta y mostrar la anterior. Volver a modificar la búsqueda no aclara cuál de las dos cosas está pasando.

!!! analogy "Analogía cotidiana"
    Imagina que pediste té, pero en lugar de eso, te sirvieron café. En el recibo está escrito «té», y el camarero colocó una taza de té en el mostrador. Ahora está claro dónde está el error: ¿qué taza se llevó el camarero del mostrador y a qué mesa se la llevó?

> Haz una pausa en las ediciones. Selecciona la «Passage» en el formulario de prueba y ingresa «A-17». Para esa misma solicitud, registra tres datos en el registro de Markdown del agente, en el archivo `md_protocols/`. Captura el código de la tienda que se envió en el formulario, el estado en la respuesta de la API y el texto que aparece en la pantalla.

Supongamos que la solicitud contiene `passage` y la respuesta indica «Enviado». Si el formulario muestra «Listo para recoger», pide al agente que siga el recorrido de la respuesta en la interfaz. Si la propia solicitud ya contiene `depot`, averigua primero cómo se incorpora la tienda elegida a la consulta. Si el agente solo tiene acceso al terminal, puedes capturar tú la solicitud y la respuesta en el navegador de pruebas. Hasta ver esos datos, la causa sigue abierta. Tras la corrección, repite los pasos del operador.

!!! result-check "Cómo comprobar el resultado"
    Realiza una búsqueda para encontrar el A-17 y encuentra el primer punto en el que aparezca un estado incorrecto. Si lo único que tiene es una captura de pantalla, verifica también la respuesta del servidor. Eso le ayudará a distinguir si hay un error en la búsqueda o en la visualización de los datos.

En este ejercicio de práctica, la respuesta deseada ya está conocida. En el próximo capítulo, discutiremos otras situaciones en las que es necesario determinar primero la causa del fallo o coordinar el comportamiento del programa. [Cómo elegir el enfoque adecuado para resolver el problema](#agent-methods)
