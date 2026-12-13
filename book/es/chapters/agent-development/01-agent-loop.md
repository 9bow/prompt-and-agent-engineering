# Parte 4. Desarrollo de software con agentes {#agent-development}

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

## Haz la primera comprobación por tu cuenta {#agent-first-observation}

### Los pedidos y una versión funcional de orders.py {#agent-order-example}

<span id="agent-index-example"></span>

Empieza con una **versión que funciona** para conocer el resultado correcto. Cambiarás una línea en una copia para reproducir el problema del operador. `depot` y `passage` identifican las dos tiendas a las que tiene acceso. Observa el tercer pedido. Su número se guardó con espacios a ambos lados.

| Tienda | Número almacenado | Estado |
| --- | --- | --- |
| `depot` (Depot) | `A-17` | Listo para recoger |
| `passage` (Passage) | `A-17` | Enviado |
| `depot` (Depot) | `" B-04 "` | En preparación |

Guarda el ejemplo en `orders.py`. El comando pasa la tienda y el número de pedido a `find_status`. La función recorre las filas y devuelve el estado del primer registro coincidente. Si encuentra el pedido, el comando imprime su estado y termina con código 0. En caso contrario, imprime «Pedido no encontrado» y termina con código 1.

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

### Localiza el error y verifica la corrección {#agent-first-run}

En su copia de trabajo de `orders.py`, elimine solo `order_store == store and` de la condición de búsqueda. Darle al agente la petición del operador:

> El pedido A-17 en Passage tiene Enviado, pero la búsqueda dice “Listo para recoger”. Reproduce el problema y arregla la búsqueda. Guarde los comandos y los resultados reales para ambas tiendas antes y después de la edición en el registro Markdown `md_protocols/20261210T101500Z-order-status-claude.md`. Conservar los registros de pedidos originales.

Ejecute estos comandos antes y después del cambio. También puede ejecutarlos independientemente del agente.

```bash
python3 orders.py --store depot --number A-17
python3 orders.py --store passage --number A-17
```

Antes de la corrección, el número coincide con la primera fila para ambas consultas. Ambos comandos imprimen “Listo para recoger” y salen con el código 0. La corrección debe coincidir con la tienda y el número en el mismo registro. Compare el cambio con la versión de trabajo anterior. Depot debería mostrar “Listo para recoger”, y Passage debería mostrar ahora “Enviado”. Repita ambos comandos y verifique los resultados del agente contra la tabla. En Bash, `echo $?` muestra el código de salida del último comando.

## Cuando el agente sigue editando y el fallo persiste {#agent-debug-hypotheses}

Imagina que el servicio ahora tiene un formulario web. La línea de comandos dice "Enviado" para A-17 en Passage, pero el operador todavía ve "Listo para recoger" en la pantalla. El agente propone volver a escribir `find_status`. Ya tienes dos explicaciones plausibles. El formulario puede enviar el código de tienda equivocado, o puede mostrar un resultado obsoleto. Otra edición de búsqueda no te dirá lo que sucedió.

> Pausa las ediciones. Seleccione Passage en el formulario de prueba e introduzca A-17. Para esa misma solicitud, registre el código de tienda del formulario enviado, el estado que devolvió la API y el estado en pantalla en su registro de sesión Markdown en `md_protocols/`.

Suponga que la solicitud contiene `passage` y la respuesta dice “Enviado”. Si el formulario muestra “Listo para recoger”, pida al agente que trace lo que el formulario hace con esa respuesta. Si la solicitud ya contiene `depot`, primero compruebe cómo el almacén seleccionado entra en la solicitud. Si el agente solo tiene acceso al terminal, puede capturar la solicitud y la respuesta en su navegador de prueba. Hasta entonces la causa está abierta. Después de la corrección, repita los pasos del operador a través del formulario.

Aquí, el soporte ya sabe lo que el operador debería ver. ¿Por dónde empezar si falta un pedido en la tienda seleccionada y nadie ha decidido qué debería decir la pantalla? [Elegir un enfoque](#agent-methods)
