# Presupuesto de tokens y espacio de contexto {#agent-context}

!!! principle "Principio de ingeniería"
    Un registro muy largo puede dejar sin espacio al código y los requisitos. **Incluye el comando, las líneas cercanas al primer fallo y la ruta al registro completo.** El agente podrá iniciar el diagnóstico y consultar más líneas cuando haga falta.

Supongamos que abre una sesión nueva para reproducir la queja del operador en Passage. ¿Qué necesita el agente del trabajo anterior? Dale la ruta a `orders.py`, el comando del operador y el estado esperado. En ese archivo puede leer la función de búsqueda, su llamante y ambos registros numerados A-17. Abra el historial de soporte completo solo si tiene una pregunta que pueda responder.

## Presupuesto para una llamada {#agent-context-window}

Las instrucciones, las descripciones de herramientas, el historial, el código y los resultados de las herramientas pueden ocupar espacio contextual. Deje espacio para la salida también. Suponga que nuestro modelo tiene una ventana de token 16,384 compartida y nuestra aplicación envía todo el historial acumulado sin acortarlo automáticamente.

| Lo que usa el espacio | Tokens |
| --- | ---: |
| Instrucciones y descripciones de herramientas | 1,600 |
| Historial de tareas actual | 2,400 |
| Extractos de fuentes y resultados ya seleccionados | 4,000 |
| Reservado para la respuesta | 2,048 |
| **Quedan nuevas entradas** | **6,336** |

Un registro 9,000-token no cabe en el espacio restante. Puede mantener la salida de texto completo en `md_protocols/artifacts/20261210T101500Z-order-status-claude.log`. Ponga el comando, el código de salida, las líneas alrededor del primer error significativo y un enlace relativo al archivo `.log` en el registro de sesión Markdown. El agente puede encontrar el primer error en el archivo y leer solo el rango relevante de líneas. En la práctica, el *plantilla de chat* añade sus propios tokens. Utilice la longitud de entrada formateada y los límites de API elegidos. Un modelo puede tener un límite de salida separado, y los tokens de razonamiento pueden usar parte del presupuesto. [Ventana de contexto](#11-context-window) · [Presupuesto de razonamiento](#51-thinking-budget)

!!! result-check "Cómo verificar el resultado"
    Comprueba que la entrada cabe y queda espacio para la respuesta. Busca el error original siguiendo la referencia del resumen.

## Presupuesto para la tarea completa {#agent-context-cost}

!!! principle "Principio de ingeniería"
    Una respuesta breve puede haber requerido una docena de intentos costosos. **Suma el consumo desde el encargo hasta la aceptación, incluidas las llamadas de otros agentes.** Así puedes comparar dos métodos aunque necesiten distintas cantidades de reintentos.

La ventana de contexto limita una llamada. El uso total crece con cada llamada, incluyendo reintentos y agentes paralelos. Tres intentos de que cada uno use 1,900 y 300 tokens de salida consumen 6,600. Un intento preparado con 3,600 de entrada y 800 tokens de salida utiliza 4,400. Estos recuentos describen el trabajo. Calcule el costo monetario por separado utilizando las tasas de entrada, salida y entrada en caché. Un golpe de caché puede acelerar el procesamiento de un prefijo repetido, pero el prefijo aún ocupa espacio de contexto. [Economía de tokens](#56-token-economics) · [Caché de prompts](#37-prompt-caching)

Busca la función por nombre y léela junto a quien llama. En nuestro prototipo, vea qué tienda `main` pasa a `find_status`, luego verifique con qué lo compara la búsqueda. Durante el diagnóstico, antes de aplicar la corrección, distinguir los hechos establecidos de la pregunta abierta en el registro de sesión Markdown `md_protocols/20261210T101500Z-order-status-claude.md`.

```text
Datos: depot y passage tienen pedidos distintos con el mismo número A-17.
Comprobado: el operador de passage ve «Listo para recoger» y esperaba «Enviado».
Fuente: orders.py, los datos de ejemplo y la llamada a find_status.
Siguiente paso: comprobar si find_status compara el código de tienda.
```

Incluya la revisión de trabajo y la ruta a la salida completa en el registro de sesión. Al comparar formas de completar la misma tarea, cuente los tokens hasta un resultado aceptado, incluidos los reintentos. [Entregar el trabajo con un tronco](#agent-handoff)

!!! result-check "Cómo verificar el resultado"
    Suma todas las llamadas, aunque repitan el mismo texto. Si la entrada total ya incluye los tokens en caché, réstalos antes de calcular el coste de la entrada ordinaria. Aplica la tarifa del servicio a cada categoría de entrada y salida.
