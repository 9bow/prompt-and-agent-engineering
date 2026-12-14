# Cuando el agente utiliza un servicio externo {#agent-external-tools}

!!! principle "Principio de ingeniería"
    El agente puede enviar un identificador válido de un recurso ajeno. **Haz que el servicio compruebe los permisos del usuario autenticado sobre ese recurso y para esa acción.** El formato correcto de los argumentos por sí solo no acredita el permiso.

Con `orders.py`, puede comprobar cualquiera de las tiendas ejecutando un comando local. Ahora suponga que el soporte le pide que conecte el agente a un servicio de pedidos donde cada operador tiene acceso solo a sus tiendas asignadas. Antes de darle al agente una herramienta de búsqueda, establezca cuáles órdenes puede devolver una llamada realizada en nombre de un operador en particular. Luego, usa las mismas órdenes ficticias para comparar dos formas de buscarlas. [¿A qué tiendas puede acceder el operador?](#agent-tool-identity) · [¿Qué herramienta de búsqueda se ajusta a la tarea?](#agent-tool-evals)

## Cómo decide el servicio qué pedidos se pueden consultar {#agent-tool-identity}

Extienda el ejemplo. Un operador inicia sesión y la aplicación recibe su lista de tiendas permitidas de un servicio de acceso. Un operador en Passage pregunta por A-17. El agente propone `find_order(store="passage", number="A-17")`. Si los argumentos dicen `depot` en su lugar, ¿qué autoridad gobernará la solicitud?

```text
operador → la aplicación comprueba la identidad y las tiendas permitidas
modelo   → propone el nombre de la herramienta y sus argumentos
           el controlador comprueba la tienda y la acción solicitada
           ├─ permitida → consultar el servicio de pedidos en modo de lectura
           └─ denegada → rechazar sin revelar el pedido de la otra tienda
```

!!! analogy "Analogía cotidiana"
    En un punto de recogida, el número de seguimiento indica al empleado qué paquete debe buscar. Antes de entregarlo, comprueba los datos del destinatario. El número responde a «¿qué paquete?». Para saber quién puede recogerlo hace falta otra comprobación.

Un diseño pone a un corredor de confianza entre el entorno de trabajo y el servicio. Toma la identidad del usuario de una sesión autenticada, almacena u obtiene credenciales de servicio fuera del proceso que ejecuta los scripts sugeridos por el agente y permite la conexión con el servicio requerido. El servicio de recepción verifica la audiencia del token y permite las operaciones. Con OAuth en MCP, el token está vinculado al servidor receptor. Una llamada API descendente necesita credenciales válidas para esa API. El registro solo necesita una operación ID y la decisión de acceso. [MCP autorización](https://modelcontextprotocol.io/specification/latest/basic/authorization)

**Comprobaciones de aceptación utilizando datos de prueba.** Para un operador con acceso solo a Passage, pruebe tres solicitudes. `passage / A-17` debe devolver "Enviado". `depot / A-17` debe ser negado antes de que se devuelvan los detalles de esa orden. Intentar cambiar el estado con acceso de solo lectura también debe ser denegado, dejando el registro intacto. Estos controles cubren la integración de la cuenta. En nuestra `orders.py` local, el operador tiene acceso a ambas tiendas.

!!! result-check "Cómo verificar el resultado"
    Desde una misma cuenta de prueba, solicita un objeto permitido y otro restringido. Comprueba que la denegación no revela datos ajenos.

## Comparación de dos herramientas de búsqueda de pedidos {#agent-tool-evals}

!!! principle "Principio de ingeniería"
    Dos herramientas dan la misma respuesta con distinto número de pasos. **Compáralas en las mismas tareas, con los mismos datos y permisos.** Así verás cuántas llamadas y cuántos datos adicionales exige cada interfaz para obtener una respuesta correcta.

**Antes de empezar.** Utilice Python 3 y [orders.py](#agent-order-example) con los tres pedidos originales. Cada par en la salida contiene un resultado y un recuento de llamadas. Todas las páginas se construyen localmente.

Habiendo establecido qué filas se pueden leer, considere la facilidad con la que el agente puede usarlas. El operador necesita el estado de un número. Podrías ofrecer `list_orders`, que regresa una fila a la vez desde la tienda elegida y un puntero a la siguiente página. O ofrece `find_order`, que también toma un número de pedido. Ambos son de solo lectura y están restringidos a una tienda permitida. ¿Qué interfaz es mejor para esta tarea?

Guardar `compare_tools.py` junto a la `orders.py` en funcionamiento. Simula las respuestas de la herramienta localmente. Con un tamaño de página de uno, la paginación es visible incluso en tres registros. El script muestra lo que recibiría un agente si escaneara páginas hasta encontrar una coincidencia o llegar a la última página.

```python
from orders import ORDERS, find_status, number_key


def list_orders(store, offset, page_size=1):
    if page_size < 1:
        raise ValueError("page_size must be positive")
    rows = [(number, status) for shop, number, status in ORDERS if shop == store]
    end = offset + page_size
    page = rows[offset:end]
    next_page = end if end < len(rows) else None
    return page, next_page


def find_order(store, number):
    return find_status(ORDERS, store, number)


def scan(store, number):
    offset = 0
    calls = 0
    while offset is not None:
        page, offset = list_orders(store, offset)
        calls += 1
        for raw_number, status in page:
            if number_key(raw_number) == number_key(number):
                return status, calls
    return None, calls


for shop, number in [("depot", "b-04"), ("passage", "B-04"), ("passage", " a-17 ")]:
    status, calls = scan(shop, number)
    direct = find_order(shop, number)
    print(shop, repr(number), (status, calls), (direct, 1))
```

Ejecutar `python3 compare_tools.py`. La primera tupla muestra la respuesta basada en lista y el recuento de llamadas. El segundo muestra las mismas medidas para una búsqueda directa.

| Consulta | Respuesta esperada | Llamadas `list_orders` | Llamadas `find_order` |
| --- | --- | ---: | ---: |
| `depot / b-04` | En preparación | 2 | 1 |
| `passage / B-04` | Pedido ausente (`None`) | 1 | 1 |
| `passage / ' a-17 '` | Enviado | 1 | 1 |

**¿Qué medimos?** Ambas herramientas producen tres respuestas correctas. En el primer escenario, la lista muestra A-17 a pesar de que la tarea se refiere a otro orden. Para establecer una falta, la lista debe ser leída a través de la última página. Varíe el tamaño de la página y el número de registros en una copia: el recuento de llamadas y el volumen de datos irrelevantes pueden cambiar en diferentes direcciones. Para un segundo conjunto de series `page_size=2` en la definición de `list_orders`. El límite de corte y la página siguiente usan `end`. La búsqueda de `depot / b-04` ahora toma una llamada de lista en lugar de dos.

**¿Qué necesita un agente real?** El script cuenta las llamadas a herramientas. Realice un experimento separado para comparar agentes.

1. Arreglar el modelo, el contexto inicial, los permisos, los resultados esperados y el presupuesto. Dele a un grupo solo la herramienta de lista y al otro solo la búsqueda directa.
2. Use las mismas solicitudes, incluido un número de pedido faltante y una solicitud sin una tienda que necesite aclaración.
3. En `md_protocols/20261211T130000Z-order-tools-eval.md`, registre la fracción de resultados correctos, llamadas y reintentos, tokens de entrada y salida reales de los informes de uso del modelo y el tiempo hasta una respuesta aceptada.

Descripciones de prueba en solicitudes nuevas. Ambas rutas son aceptables si cada una da la respuesta correcta dentro de los permisos otorgados. [Ejemplos de evaluación de herramientas](https://www.anthropic.com/research/writing-tools-for-agents)

!!! result-check "Cómo verificar el resultado"
    Prueba una búsqueda con resultado y otra sin él. Compara precisión de las respuestas, volumen de datos y reintentos. Después mide el coste hasta la aceptación.
