# Parte 4. Desarrollo de software con agentes {#agent-development}

!!! principle "Principio de ingeniería"
    El agente describe una solución. ¿Qué ha hecho ya? **Pídele que muestre la acción realizada y el resultado que observó.** La salida del comando permite distinguir los hechos de las hipótesis y elegir el siguiente paso.

**Entorno de trabajo para la cuarta parte.** Crea una carpeta vacía. Necesitarás un editor, una terminal y Python 3 con su biblioteca estándar. Comprueba la versión con `python3 --version`. Basta con saber leer una función de Python y ejecutar un comando desde la carpeta que contiene el archivo. Guarda primero [orders.py](#agent-order-example) y luego añade [las pruebas](#agent-script-parity). También puedes comprobar la búsqueda a mano.

Mantienes la función de búsqueda de pedidos de dos tiendas de una misma cadena, Depot y Passage. Un operador de Passage abre una incidencia. «He consultado A-17. La pantalla indica “Listo para recoger”, pero el cliente ha recibido una notificación de envío». El equipo de soporte ha comprobado los datos. El A-17 de Passage ya se ha enviado. Depot tiene **otro pedido con el mismo número**, listo para recoger. Dispones de la reclamación y de dos resultados conocidos. ¿Qué comprobarías primero?

Para trabajar con tu propio proyecto, empieza por el [entorno de trabajo del agente](#agent-harness) y la [estructura de directorios](#agent-project-records). Tras el primer cambio, decide [si conviene avanzar](#agent-entropy-routine). La [lista de verificación](#agent-practice-checklist) te permite evaluar tus prácticas actuales.

## Cómo trabaja un agente en un repositorio {#agent-loop}

Para delegar la corrección, abre la carpeta del ejercicio en [Claude Code](https://code.claude.com/docs/en/overview), [OpenCode](https://opencode.ai/docs/) u otro cliente de agentes. Dale permiso para trabajar en esa carpeta y ejecutar Python localmente. La búsqueda entre tres pedidos ficticios funciona sin conexión, sin credenciales de las tiendas y sin acceso a la base de datos de producción. Los ejemplos se probaron con Python 3.12.

Tú fijas el objetivo y los criterios de aceptación. El modelo propone un paso, por ejemplo, localizar la función de búsqueda. El cliente comprueba los permisos, ejecuta el comando autorizado y devuelve la salida al modelo. A partir de ese resultado, el modelo puede proponer otra comprobación, hacerte una pregunta o comunicarte el resultado. [Cómo llama un modelo a una herramienta](#43-tool-use-function-calling)

```{.text .ascii-diagram role="img" aria-label="El modelo propone el siguiente paso. El cliente ejecuta un comando autorizado y devuelve el resultado al modelo. Las preguntas y los informes llegan al usuario."}
Objetivo y criterios de aceptación
  |
  v
El modelo elige el paso <--------------------+
  |                                          |
  +--> Pregunta o informe para ti            |
  |                                          |
  v                                          |
El cliente valida los permisos               |
  |                                          |
  +--> Comando permitido --> salida ---------+
```

!!! result-check "Cómo verificar el resultado"
    Empieza con `python3 --version`. La salida y el código de salida permiten comprobar si Python se ejecuta y qué versión está disponible. Para evaluar la búsqueda hace falta otra prueba con un número de pedido.

## Haz la primera comprobación por tu cuenta {#agent-first-observation}

!!! principle "Principio de ingeniería"
    Un algoritmo defectuoso puede acertar en un caso. **Elige dos entradas que difieran en un dato relevante y exijan respuestas distintas.** Así puedes saber si el programa tiene en cuenta ese dato.

### Los pedidos y una versión funcional de orders.py {#agent-order-example}

<span id="agent-index-example"></span>

Empieza con una **versión que funciona** para conocer el resultado correcto. Cambiarás una línea en una copia para reproducir el problema del operador. `depot` y `passage` identifican las dos tiendas a las que tiene acceso. Observa el tercer pedido. Su número se guardó con espacios a ambos lados.

| Tienda | Número almacenado | Estado |
| --- | --- | --- |
| `depot` (Depot) | `A-17` | Listo para recoger |
| `passage` (Passage) | `A-17` | Enviado |
| `depot` (Depot) | `" B-04 "` | En preparación |

Guarda el ejemplo en `orders.py`. El comando pasa la tienda y el número de pedido a `find_status`. La función devuelve el estado de la primera fila que coincide en tienda y número normalizado. Para comparar los números, `number_key` elimina los espacios de los extremos y unifica las mayúsculas y minúsculas tanto en la consulta como en el registro. Si encuentra el pedido, el comando imprime su estado y termina con código 0. En caso contrario, imprime «Pedido no encontrado» y termina con código 1.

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

!!! result-check "Cómo verificar el resultado"
    Usa la tabla para predecir los dos estados de A-17. En la versión que funciona, ejecuta `python3 orders.py --store depot --number A-17`. Sustituye `depot` por `passage` y repite el comando. Compara cada respuesta con el registro de su tienda.

### Localiza el error y verifica la corrección {#agent-first-run}

!!! principle "Principio de ingeniería"
    Es difícil evaluar una corrección si no puedes reproducir el fallo. **Guarda un caso mínimo que falle antes de modificar el código.** Al repetir ese caso podrás observar el efecto del cambio.

En su copia de trabajo de `orders.py`, elimine solo `order_store == store and` de la condición de búsqueda. Darle al agente la petición del operador:

> El pedido A-17 en Passage tiene Enviado, pero la búsqueda dice “Listo para recoger”. Reproduce el problema y arregla la búsqueda. Guarde los comandos y los resultados reales para ambas tiendas antes y después de la edición en el registro Markdown `md_protocols/20261210T101500Z-order-status-claude.md`. Conservar los registros de pedidos originales.

Ejecute estos comandos antes y después del cambio. También puede ejecutarlos independientemente del agente.

```bash
python3 orders.py --store depot --number A-17
python3 orders.py --store passage --number A-17
```

Antes de la corrección, ambas consultas encuentran el primer registro con el número A-17. Los dos comandos muestran “Listo para recoger” y terminan con el código 0. Compara el cambio con el ejemplo que funciona. La tienda y el número deben coincidir en el mismo registro. Repite los dos comandos. En Bash, ejecuta `echo $?` justo después de cada uno para ver su código de salida.

!!! result-check "Cómo verificar el resultado"
    Compara los resultados antes y después del cambio. Tras la corrección, `depot` debe seguir mostrando “Listo para recoger” y `passage` debe mostrar “Enviado”. Ambos comandos deben terminar con el código 0.

## Cuando el agente sigue editando y el fallo persiste {#agent-debug-hypotheses}

!!! principle "Principio de ingeniería"
    El fallo persiste tras varios cambios en el mismo módulo. **Detén los cambios y sigue una petición a través de los módulos.** La primera diferencia respecto a los datos esperados indica qué hipótesis conviene comprobar.

Imagina que el servicio ahora tiene un formulario web. La línea de comandos dice "Enviado" para A-17 en Passage, pero el operador todavía ve "Listo para recoger" en la pantalla. El agente propone volver a escribir `find_status`. Ya tienes dos explicaciones plausibles. El formulario puede enviar el código de tienda equivocado, o puede mostrar un resultado obsoleto. Otra edición de búsqueda no te dirá lo que sucedió.

!!! analogy "Analogía cotidiana"
    Pediste té y te trajeron café. En la comanda figura «té» y el barista dejó una taza de té en la barra. Ya puedes centrarte en el paso siguiente. ¿Qué taza recogió el camarero y a qué mesa la llevó?

> Pausa las ediciones. Seleccione Passage en el formulario de prueba e introduzca A-17. Para esa misma solicitud, registre el código de tienda del formulario enviado, el estado que devolvió la API y el estado en pantalla en su registro de sesión Markdown en `md_protocols/`.

Suponga que la solicitud contiene `passage` y la respuesta dice “Enviado”. Si el formulario muestra “Listo para recoger”, pida al agente que trace lo que el formulario hace con esa respuesta. Si la solicitud ya contiene `depot`, primero compruebe cómo el almacén seleccionado entra en la solicitud. Si el agente solo tiene acceso al terminal, puede capturar la solicitud y la respuesta en su navegador de prueba. Hasta entonces la causa está abierta. Después de la corrección, repita los pasos del operador a través del formulario.

!!! result-check "Cómo verificar el resultado"
    Localiza el último valor correcto y el primero incorrecto de la misma petición. Si falta un paso, observa los datos en ese punto.

Aquí, el soporte ya sabe lo que el operador debería ver. ¿Por dónde empezar si falta un pedido en la tienda seleccionada y nadie ha decidido qué debería decir la pantalla? [Elegir un enfoque](#agent-methods)
