# Cómo genera texto un modelo {#ii}

## 13. Inferencia {#13-inference}

**Inferencia** es utilizar un modelo entrenado. En la generación ordinaria, la red ejecuta un paso directo con pesos fijos para producir logits para el siguiente token. El decodificador selecciona un token. Si la generación continúa, el sistema añade ese token a la secuencia para el siguiente paso.

**Dos medidas de rendimiento de inferencia**

- **[Latencia](#15-latency-ttft-time-to-first-token){.term-link}** Mide cuánto tiempo tarda la respuesta.
- **[Rendimiento](#16-throughput-tokenssec){.term-link}** mide cuántos tokens se generan por segundo.

---

## 14. Fases de prefill y decodificación {#14-prefill-decode-phases}

[Inferencia](#13-inference){.term-link} tiene dos fases:

**Prellenar.** El servidor procesa el prompt disponible y, para un modelo con una caché KV, almacena claves y valores. Con una máscara causal, puede calcular varias posiciones en paralelo. Las entradas largas se pueden procesar en trozos.

**Decodificar.** Después de elegir el primer token, el modelo lo procesa con la caché KV guardada y devuelve las puntuaciones para el siguiente. Esto repite un token a la vez.

!!! analogy "Analogía cotidiana"
    Durante un examen, primero lee la pregunta y resuelve lo que pide. Luego escribes la respuesta. Estos corresponden aproximadamente a prellenar y decodificar.

El diagrama mide [TTFT](#15-latency-ttft-time-to-first-token) desde el envío de una solicitud hasta la recepción del primer token. Incluye colas, transferencia de datos y procesamiento prompt.

```text
petición → cola → prefill → primer token → decodificación → … → token final
|                 K/V de entrada           K/V crece en cada paso
|←             TTFT                    →|
|←                        tiempo hasta completar la respuesta           →|
```

---

## 15. Latencia y tiempo hasta el primer token (TTFT) {#15-latency-ttft-time-to-first-token}

- **Latencia** Aquí está el tiempo transcurrido entre la solicitud y la respuesta completa.
- **TTFT** es el tiempo hasta que llegue el primer token.

**En la práctica.** Medir TTFT para solicitudes cortas y largas, con cachés calientes y frías. Una cola creciente puede hacer que incluso un prompt corto se sienta lento.

---

## 16. Rendimiento en tokens por segundo {#16-throughput-tokenssec}

Distinguir la velocidad vista por un cliente del servidor total rendimiento. Si cada uno de los cuatro clientes recibe 25 tokens en un segundo, el servidor produjo 100 tokens por segundo de salida. Reportar la concurrencia y contar los tokens de entrada y salida por separado cuando se comparan las mediciones.

!!! analogy "Analogía cotidiana"
    Una tienda tiene cuatro registros. Cada uno sirve a un cliente por minuto. La tienda atiende a cuatro clientes por minuto a pesar de que una transacción individual aún toma un minuto.

**Conexión con [cuantificación](#24-quantization-gguf-gptq-awq-exl2).** La cuantificación reduce el almacenamiento de peso. Su efecto de velocidad depende del hardware, el formato y los núcleos informáticos disponibles.

---

## 17. Tamaño de lote y procesamiento continuo por lotes {#17-batch-size-continuous-batching}

**Tamaño del lote** aquí cuenta las solicitudes que el servidor procesa juntos en un paso dado.

Con **dosificación continua**, un servidor puede admitir una nueva solicitud mientras que otros todavía se están ejecutando. Supongamos que hay dos ranuras. La solicitud A finaliza después del paso 2, B da cinco pasos y C está esperando. Un punto marca una ranura inactiva.

```{.text .ascii-diagram role="img" aria-label="En un lote fijo, C espera a que terminen A y B y comienza en el paso 6. Con lotes continuos, C ocupa el lugar de A en el paso 3 mientras B sigue en curso."}
Paso          1 2 3 4 5 6 7 8

Lotes fijos
Posición 1    A A . . . C C C
Posición 2    B B B B B . . .

Procesamiento continuo por lotes
Posición 1    A A C C C . . .
Posición 2    B B B B B . . .
```

Un **Lote asíncrono API** le permite enviar, por ejemplo, registros 10,000 para su clasificación y recuperar las respuestas más tarde. El servidor determina cómo programar el trabajo.

---

## 18. Decodificación especulativa {#18-speculative-decoding}

Un pequeño **proyecto de modelo** rápidamente propone varios tokens candidatos. Un modelo de destino más grande verifica los tokens propuestos juntos en una sola pasada.

!!! analogy "Analogía cotidiana"
    Un asistente redacta una carta. Puede escanear y aprobar fragmentos completo a la vez en lugar de dictar cada palabra. Cuando el borrador sale mal, lo corriges en ese momento.

Con un algoritmo de aceptación y corrección exacto, se conserva la distribución del modelo objetivo. La aceleración depende del costo del borrador y la tasa de aceptación. Si el objetivo rechaza las propuestas con frecuencia, es posible que no haya ganancias. [Leviathan et al., Speculative Decoding](https://arxiv.org/abs/2211.17192)

---

## 19. Búsqueda en haz (beam search) (beams) {#19-beam-search}

Greedy decodificación mantiene una continuación. En cada paso, la búsqueda de haz mantiene a **varias secuencias parciales** con las mejores puntuaciones acumulativas. Estos candidatos se llaman vigas. Es la mejor respuesta entre los sobrevivientes. [Otros métodos de selección de token](#sampling){.term-link}

!!! analogy "Analogía cotidiana"
    En el ajedrez, jugar un solo movimiento se asemeja a comprometerse con una continuación. Mentalmente, explorar de tres a cinco líneas con varios movimientos hacia adelante está más cerca de la búsqueda de haces: mantienes una lista corta de secuencias prometedoras.

Mantener y comparar varios prefijos requiere memoria y computación adicionales. Pruebe si los resultados se adaptan a la traducción o a una conversación abierta sobre ejemplos de la tarea real.

---

## 20. Probabilidad y logaritmo de la probabilidad de un token (log-probability) {#20-token-probability-log-probability}

En cada paso el modelo produce [logits](#logits). La comparación de puntuaciones es suficiente para encontrar el token con la puntuación más alta permitida. Para el muestreo aleatorio, el descodificador obtiene una distribución sobre los candidatos restantes.

**Probabilidad de token** es la probabilidad condicional de un token particular dado el prefijo. Compruebe a qué distribución se refiere el número. En el [experimento de regla-orden](#_13), por ejemplo, las puntuaciones se registraron antes del filtrado.

El **logprob** es el logaritmo de la probabilidad condicional de un token dado su contexto. Con logaritmos naturales, `p = 10⁻⁶` da `ln(p) ≈ −13.82` y `10⁻⁷` da aproximadamente `−16.12`. En base 10 se obtendrían −6 y −7. Comprueba la base antes de comparar valores. Multiplicar las probabilidades de pasos sucesivos equivale a sumar sus logaritmos.

Para un par fijo de tokens A y B, la probabilidad de iniciar la respuesta con ese par es `P(A | input) × P(B | input, A)`. Para requerir que el modelo emita EOS inmediatamente después de B, multiplique por `P(EOS | input, A, B)` también. Un servidor que se detiene en un límite de longitud es un evento diferente.

!!! analogy "Analogía cotidiana"
    Dos mapas pueden dar las mismas distancias en kilómetros y millas. Los números difieren, pero su orden sigue siendo el mismo. Del mismo modo, dentro de una escala logarítmica, el token más probable tiene el logprob más grande.

Una alta probabilidad de la palabra "entregado" le indica una continuación del texto. El registro del servicio de entrega le indica si un pedido en particular fue entregado.

---
