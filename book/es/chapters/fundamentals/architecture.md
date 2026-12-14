# Parte 1. Cómo funciona un modelo de lenguaje {#i}

## 1. Transformer {#1-transformer}

Un modelo de lenguaje puede continuar un texto añadiendo un [token](#2-token-subword) en cada paso. Imagina que «Snow falls tonight» se divide en tres tokens. A partir de los dos primeros, el modelo puntúa las posibles continuaciones. Cada token ocupa una posición en la secuencia. Durante el entrenamiento se dispone del ejemplo completo. ¿Qué impide que la posición de «falls» vea «tonight»?

En un Transformer autorregresivo, una **máscara causal** permite que cada posición use su propia información y la de las posiciones a su izquierda. Aunque el servidor procese varias posiciones en paralelo, la segunda no puede usar la tercera. Otras arquitecturas, como Mamba, emplean modelos de espacio de estados. [Transformer](https://arxiv.org/abs/1706.03762), [Mamba](https://arxiv.org/abs/2312.00752)

!!! analogy "Analogía cotidiana"
    Imagina que lees una novela de misterio. Si solo dispones de un breve resumen de lo ocurrido, puedes perder de vista una pista del principio. Si puedes volver atrás, puedes relacionar una pista del primer capítulo con un suceso del capítulo veinte. La atención permite a un Transformer consultar posiciones anteriores dentro del contexto disponible.

¿Cómo procesa un token un bloque del decodificador de un Transformer? Cada posición parte de un vector, es decir, una lista de números. La representación inicial de un token es su [embedding](#6-embedding).

1. La [autoatención causal](#8-attention-self-attention) reúne información de la posición actual y de las anteriores.
2. La misma red de propagación hacia delante (FFN) transforma el resultado en cada posición por separado.

Una **conexión residual** suma la entrada de una subcapa a su salida. Sigue las dos rutas que llegan a cada signo `+`. En este bloque la normalización ajusta la escala de los números antes de cada subcapa.

```{.text .ascii-diagram role="img" aria-label="La salida de la atención se suma a la entrada. La FFN recibe la suma normalizada. Su salida se añade a la suma sin normalizar."}
Entrada
  +----------------------+
  v                      |
Normalización            |
  v                      |
Autoatención causal      |
  v                      |
 (+) <-------------------+
  +----------------------+
  v                      |
Normalización            |
  v                      |
 FFN                     |
  v                      |
 (+) <-------------------+
  v
Salida del bloque
```

---

## 2. Token y subpalabra {#2-token-subword}

Un modelo procesa **tokens**, trozos de texto que pueden representar una palabra, parte de una palabra, puntuación o un solo carácter.

Un tokenizador podría dividir la palabra rusa «непредсказуемость» (imprevisibilidad) en `не` + `пред` + `сказ` + `у` + `емость`, o la palabra inglesa «unhappiness» en `un` + `h` + `appiness`. La división depende del tokenizador y puede cortar una raíz o un sufijo. Una palabra breve y frecuente como «the» en inglés o «и» en ruso puede caber en un solo token. Algunos tokenizadores incluyen en ese token el espacio anterior a la palabra.

Cada token en el vocabulario tiene un ID numérico. Cada ocurrencia ocupa una posición en la [ventana de contexto](#11-context-window). El recuento de tokens a menudo determina el [Costo de una solicitud](#56-token-economics).

---

## 3. Tokenizador y tokenización {#3-tokenizer-tokenization}

Un **tokenizador** convierte el texto en una secuencia de identificadores de tokens. Varios modelos pueden compartir tokenizador. Si cambia el vocabulario o las reglas de segmentación, el mismo texto puede producir otra secuencia.

!!! analogy "Analogía cotidiana"
    Dos imprentas establecen la palabra “infeliz” usando sellos. Uno tiene sellos para “un” y “feliz”. El otro tiene “unh” y “appy”. La palabra impresa es idéntica, pero las listas de sellos difieren. Un tokenizador también usa su propio vocabulario y reglas. Un límite puede caer incluso dentro de una parte familiar de la palabra.

Para comparar dos tokenizaciones, dale a tokenizadores la misma cadena, incluidos los espacios y la puntuación. Mire dónde comienza y termina cada pieza en el texto original. Diferentes vocabularios pueden asignar diferentes IDs incluso a piezas idénticas. Para medir la longitud de prompt, cuente los tokens con el tokenizador utilizado por el modelo elegido.

---

## 4. BPE (codificación por pares de bytes) {#4-bpe-byte-pair-encoding}

La codificación por pares de bytes (BPE) es un algoritmo tokenización ampliamente utilizado. Durante el entrenamiento de vocabulario, se fusiona repetidamente pares adyacentes frecuentes de unidades. Las unidades iniciales pueden ser caracteres o bytes. Al codificar una nueva cadena, el tokenizador aplica las reglas de fusión aprendidas en orden de prioridad.

!!! analogy "Analogía cotidiana"
    Un taquigrafía le da al par frecuente “t” y “h” un símbolo. Más tarde, el escritor combina ese símbolo con “e”. Para un nuevo texto el escritor utiliza las abreviaturas aprendidas en el orden establecido.

**En la práctica.** Una secuencia frecuente en los datos de entrenamiento de un tokenizador puede tener su propio token. Para comparar la prosa rusa con el código Python, alimenta ambas cadenas reales al mismo tokenizador y cuenta el IDs resultante. [BPE para palabras raras](https://aclanthology.org/P16-1162/)

---

## 5. Tokens BOS, EOS y PAD {#5-bos-eos-pad-tokens}

Un tokenizador puede reservar tokens especiales:

- **BOS** (comienzo de la secuencia) marca dónde comienza la entrada.
- **EOS** (fin de secuencia) marca el final de una secuencia. Un tiempo de ejecución también puede detenerse en un marcador de fin de giro separado.
- **PAD** (relleno) llena posiciones no utilizadas para que las secuencias en un lote puedan tener la misma longitud.

El conjunto de tokens especiales depende de tokenizador y plantilla de chat. La generación también puede terminar en el límite del token de salida u otra condición de parada, incluso sin EOS.

---

## 6. Embedding (representación vectorial) {#6-embedding}

El **embedding de entrada de un token** es un vector aprendido que se busca mediante el ID del token. Las capas siguientes lo transforman en función del contexto. En la recuperación de documentos, un [modelo de embeddings](#41a-embedding-models) produce un vector para toda una consulta o un fragmento. El entrenamiento y la métrica de similitud determinan en qué medida la cercanía entre vectores refleja el significado que te interesa.

Por ejemplo, [similitud coseno](#41a-embedding-models) compara las direcciones de dos vectores distintos de cero. Una puntuación cercana a 1 significa que apuntan en casi la misma dirección. Dos fragmentos con tales vectores todavía pueden diferir en un detalle importante, tal como un número de pedido.

!!! analogy "Analogía cotidiana"
    Cada producto tiene una descripción. Para comparar dos cestas de la compra, necesita una descripción de cada cesta en su conjunto. Un catálogo de artículos individuales por sí solo no puede decirle si las cestas sirven para el mismo propósito.

---

## 7. Codificación posicional {#7-positional-encoding}

El orden del token cambia de significado. El Transformer original añade vectores posicionales a las incrustaciones de entrada. Otras arquitecturas codifican la posición directamente en el cálculo de la atención.

**Ampliación.** El [siguiente sección](#8-attention-self-attention) introduce dos vectores. Una consulta Q describe lo que busca la posición actual, y una clave K se compara con esa consulta. RoPE gira estos vectores de acuerdo con la posición. La configuración de escalado para textos largos depende del modelo. [RoFormer](https://arxiv.org/abs/2104.09864)

---

## 8. Atención y autoatención {#8-attention-self-attention}

**Atención** asigna pesos a las posiciones disponibles. Un mayor peso da a los datos de esa posición una mayor contribución al resultado. En autoatención las posiciones pertenecen a la misma secuencia.

“Anna fue a la tienda. Ella compró leche”, la representación de “ella” puede recurrir al nombre anterior “Anna”.

**Cómo combinar dos vectores en uno.** Imagina una cabeza de atención en la posición 2. Puede ver la posición 1 y la suya propia. La máscara causal oculta las posiciones futuras. Cada posición visible ofrece dos vectores. La cabeza usa la **clave K** para decidir qué peso asignar a esa posición. El **valor V** aporta los datos que entran en el resultado.

!!! analogy "Analogía cotidiana"
    Mezclas dos pistas. Tu petición (**Q**) es «que destaque la voz». Las etiquetas (**K**) te ayudan a elegir los pesos, por ejemplo ¾ para la voz y ¼ para la guitarra. Lo que multiplicas por esos pesos y sumas son las señales de audio (**V**).

Compara la **consulta Q** de la posición 2 con cada clave. Primero divide la consulta por la raíz cuadrada del número de coordenadas de la clave. Aquí son dos, así que el divisor es √2. Supongamos que `Q₂ / √2 = (ln 3, 0)`. Hemos elegido ln 3 para simplificar el cálculo, ya que `exp(ln 3) = 3`.

Cada puntuación es un producto escalar. Multiplica las coordenadas correspondientes de la consulta ya escalada y de la clave. Luego suma los productos.

| # | Clave K | Valor V | Puntuación | Peso |
| --- | --- | --- | --- | --- |
| 1 | (1, 0) | (4, 0) | ln 3 × 1 + 0 × 0 = ln 3 | 3/4 |
| 2 | (0, 1) | (0, 8) | ln 3 × 0 + 0 × 1 = 0 | 1/4 |

¿De dónde sale la última columna? [Softmax](#softmax) calcula las exponenciales de las puntuaciones, aquí 3 y 1, y divide cada una por su suma, 4. En el diagrama `sqrt(2)` representa √2 y `x` indica la multiplicación de cada V por su peso. Suma los resultados coordenada a coordenada.

```{.text .ascii-diagram role="img" aria-label="Q2 escalada da ln 3 y 0 al compararla con K1 y K2. Tras softmax, tres cuartos de V1 más un cuarto de V2 dan (3, 2)."}
                 Q2 / sqrt(2)
                  /        \
          comparar K1     comparar K2
                  |          |
                ln 3         0
                  |          |
                  v          v
               [    softmax     ]
                  |          |
                 3/4        1/4
                  |          |
V1 = (4, 0) ----> x          x <---- V2 = (0, 8)
                  |          |
                (3, 0)    (0, 2)
                  |          |
                  +--> (+) <-+
                        |
                        v
                      (3, 2)
```

`¾ × (4, 0) + ¼ × (0, 8) = (3, 0) + (0, 2) = (3, 2)`

Al comparar Q con las claves K hemos obtenido los pesos. Las coordenadas proceden de V. En el [paso siguiente](#10-kv-cache), esos mismos valores recibirán pesos distintos.

---

## 9. Atención multicabeza {#9-multi-head-attention}

En el estándar atención multicabeza, cada cabeza aprende sus propias transformaciones (proyecciones) del vector de entrada a Q, K y V. Las cabezas calculan la atención en paralelo y la capa combina sus salidas. Una cabeza puede desarrollar un patrón, como atender a la palabra anterior, sin que se le haya asignado un trabajo específico como revisar la gramática.

!!! analogy "Analogía cotidiana"
    Las fotografías de una tabla desde varios ángulos revelan detalles que una vista podría ocultar. Lo que puedes distinguir depende del ángulo.

**Conexión con el [Caché KV](#10-kv-cache).** En atención multicabeza ordinario, cada cabezal de consulta tiene sus propios cabezales K y V. La atención de consulta agrupada (GQA) comparte un par K/V entre varios cabezales de consulta. Atención multi-consulta (MQA) utiliza uno de estos pares por capa. [Ainslie et al., GQA](https://arxiv.org/abs/2305.13245)

---

## 10. Caché KV {#10-kv-cache}

Una capa de atención almacena las claves (K) y los valores (V) que ya calculó para las posiciones anteriores. En el paso siguiente, la nueva consulta puede utilizar esos datos junto con los de la posición actual. Así se evita volver a calcular las claves y los valores anteriores. La organización de la caché y la precisión numérica dependen de la implementación.

El procesamiento inicial de la entrada se llama *prefill*. Tras elegir el primer token de salida, cada paso de *decodificación* procesa el token recién añadido para puntuar los candidatos al siguiente. [Las dos fases en el tiempo](#14-prefill-decode-phases)

**Añade un tercer token** al [ejemplo de dos posiciones](#8-attention-self-attention). Lee de la caché los dos primeros pares de K y V. Para la nueva posición se calculan `Q₃ / √2 = (0, ln 2)`, `K₃ = (0, 0)` y `V₃ = (4, 4)`. Guarda el tercer par de K y V en la caché.

Compara la nueva consulta con las tres claves. Las puntuaciones son `0, ln 2, 0` y sus exponenciales, `1, 2, 1`. Al dividir por la suma, 4, se obtienen los pesos `¼, ½, ¼`.

```{.text .ascii-diagram role="img" aria-label="El paso 3 reutiliza dos pares de claves y valores y añade un tercero. Q3 produce tres pesos nuevos. La caché KV no guarda los pesos de Q2."}
Posición         1           2           3

Pesos de Q2     3/4         1/4
Caché paso 2  [K1, V1]    [K2, V2]
                 |           |       par nuevo
                 v           v           v
Caché paso 3  [K1, V1]    [K2, V2]    [K3, V3]
Pesos de Q3     1/4         1/2         1/4
```

`¼ × (4, 0) + ½ × (0, 8) + ¼ × (4, 4) = (2, 5)`

El peso de la posición 1 pasó de ¾ a ¼, aunque su clave y su valor seguían iguales. La caché evitó recalcular dos pares K y V. Aun así hubo que comparar la nueva consulta con sus claves. [Cómo funciona la caché KV](https://huggingface.co/docs/transformers/cache_explanation)

!!! analogy "Analogía cotidiana"
    Añades una pista de batería y ahora quieres que destaque la guitarra. Conservas las grabaciones de voz y guitarra y sus etiquetas. Ajustas los pesos de las tres pistas a ¼, ½ y ¼, respectivamente. El peso de la voz baja de ¾ a ¼ aunque la grabación siga intacta.

**En la práctica.** Con total atención, la memoria caché KV crece con el número de posiciones almacenadas en caché, capas y cabezas K/V, la dimensión vectorial y el número de bytes por elemento. La inferencia GPU a menudo mantiene la caché en la memoria GPU. La inferencia CPU utiliza el sistema RAM.

### FlashAttention y PagedAttention {#10a-flash-paged-attention}

Estas optimizaciones abordan diferentes costes de procesamiento de secuencias largas.

- **FlashAtención** calcula la atención exacta en bloques, reduciendo el tráfico hacia y desde la memoria GPU. Su aceleración depende de la longitud de la secuencia, el hardware y la implementación. [Dao et al., FlashAttention](https://arxiv.org/abs/2205.14135)
- **PagedAtención** almacena la memoria caché KV en bloques asignados a medida que crece una secuencia. Esto reduce el desperdicio de memoria al servir solicitudes de diferentes longitudes y permite reutilizar bloques compartidos. [Kwon et al., PagedAttention](https://arxiv.org/abs/2309.06180)

!!! analogy "Analogía cotidiana"
    Un cocinero trae suficientes ingredientes para varias porciones de la despensa y los prepara en lotes. FlashAttention también trabaja en bloques para reducir las transferencias de datos. Para PagedAttention, imagine un almacén que asigna contenedores idénticos a medida que crece una orden. Su último contenedor puede estar solo parcialmente lleno. Una vez que el pedido se envía, otros pedidos pueden usar sus contenedores.

**En la práctica.** La configuración del modelo y el tiempo de ejecución determinan la longitud admitida. Para medir un beneficio, registre el uso de la memoria, el tiempo hasta el primer token y rendimiento en las longitudes de solicitud y la concurrencia que espera.

---

## 11. Ventana de contexto {#11-context-window}

El **ventana de contexto** es la longitud de secuencia máxima, medida en tokens, disponible para el modelo a la vez. El prompt y la respuesta generada ocupan espacio.

!!! analogy "Analogía cotidiana"
    Una hoja tiene 40 líneas. El enunciado y tus apuntes ocupan 32. Si la solución debe caber en la misma hoja, quedan 8 líneas. Cada línea adicional de apuntes deja una menos para la respuesta. Lo mismo ocurre cuando la entrada y la salida comparten una ventana.

Estos ejemplos provienen de la biblioteca de Ollama ordenada por popularidad. Cada etiqueta se actualizó entre el 11 de noviembre y el 11 de diciembre de 2026. Los tamaños de las ventanas utilizan las cifras publicadas para esas etiquetas. [Biblioteca de Ollama](https://ollama.com/library?sort=popular)

| Ollama modelo tag | Ventana de contexto anunciado (tokens) |
| --- | --- |
| [`qwen3.8:27b-dflash2-nvfp4`](https://ollama.com/library/qwen3.8/tags) | 256K |
| [`qwen4:35b-a3b`](https://ollama.com/library/qwen4/tags) | 1M |
| [`inkling-2-mini:26b-a5b`](https://ollama.com/library/inkling-2-mini/tags) | 1M |
| [`medgemma2:e4b`](https://ollama.com/library/medgemma2/tags) | 128K |
| [`medgemma2:26b`](https://ollama.com/library/medgemma2/tags) | 256K |
| [`molmo3:4b`](https://ollama.com/library/molmo3/tags) | 16K |

Una variante de MedGemma 2 tiene el doble de la ventana de contexto de la otra. Cuando se ejecute localmente, también verifique cuántos tokens asignó Ollama en su máquina. Carga el modelo y ejecuta `ollama ps`. La columna `CONTEXT` muestra la ventana para esa ejecución. Por ejemplo, si lee 32,768, una solicitud de token 40,000 ya excede la ventana incluso si la tarjeta modelo enumera 256K. [Cómo Ollama asigna el contexto](https://docs.ollama.com/context-length)

**¿Qué pasa si la entrada es demasiado larga?** Depende de la interfaz. Por ejemplo, en la API Responses de OpenAI, con `truncation=disabled` una entrada demasiado larga provoca un error 400. Con `auto` el servicio puede descartar elementos anteriores de la conversación. Cuenta la entrada con la plantilla incluida y deja espacio para la respuesta. [Parámetro de truncamiento](https://developers.openai.com/api/reference/python/resources/responses/methods/create)

---

## 12. Perplejidad {#12-perplexity}

La perplejidad indica hasta qué punto un texto sorprende al modelo. Cuanto menor es, mejor ha predicho el modelo los tokens de ese texto en conjunto.

!!! analogy "Analogía cotidiana"
    Intenta predecir las palabras de una receta familiar a medida que las descubres de una en una. Después de la "temporada", podría esperar "sabor". Una frase inusual es más sorprendente. Perplejidad resume cuán predecibles eran los tokens para el modelo en todo el texto. Incluso una receta con las cantidades mezcladas puede sonar predecible.

**¿Por qué usar la media geométrica?** Supón que cada palabra de «Snow falls tonight» es un token. Los dos modelos reciben «Snow». ¿Cuál asigna mayor probabilidad a la continuación «falls tonight»?

| Magnitud | Modelo A | Modelo B |
| --- | --- | --- |
| Probabilidad de «falls» después de «Snow» | 0.50 | 0.30 |
| Probabilidad de «tonight» después de «Snow falls» | 0.125 | 0.30 |
| Media aritmética | 0.3125 | 0.30 |
| Probabilidad de la continuación completa | 0.50 × 0.125 = 0.0625 | 0.30 × 0.30 = 0.09 |

La media aritmética de A es mayor. Sin embargo, B asigna más probabilidad a la continuación completa, porque las probabilidades condicionales de tokens sucesivos se multiplican.

¿Qué probabilidad idéntica podríamos asignar a ambos tokens para obtener el mismo producto? Para A es `√0.0625 = 0.25` y para B, `√0.09 = 0.30`. Esta es la **media geométrica**. Para n tokens, se calcula la raíz enésima del producto.

La perplejidad es el inverso de esa media. Para A vale `1 / 0.25 = 4` y para B, `1 / 0.30 ≈ 3.33`. En el [ejemplo de entrenamiento](#pretraining-next-token) obtendremos el mismo 4 para A mediante la pérdida media.

Para comparar las perplejidades por token directamente, utilice el mismo texto y tokenización. Una división diferente puede cambiar tanto el número de factores como el grado de la raíz.

**Conexión con [Mirostat](#72-mirostat).** Si la sorpresa media de los tokens observados es H bits, perplejidad es 2 elevado a la potencia H. La precisión de los hechos requiere su propia evaluación.

---
