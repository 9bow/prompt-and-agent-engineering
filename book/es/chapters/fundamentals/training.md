# Entrenamiento y adaptación de un modelo {#iii}

Para una primera lectura, concéntrate en [La tarea que un modelo aprende durante el entrenamiento](#pretraining-next-token) y [Cómo los ejemplos de instrucciones cambian sus respuestas](#21-instruction-tuning-instruction-following). Luego pasa a [Definir tu propia tarea](#task-acceptance). Los métodos de adaptación a continuación son útiles al elegir o ajuste fino un modelo.

## Aprender a predecir el siguiente token (pérdida, loss) {#pretraining-next-token}

Durante la **preentrenamiento** autorregresiva, un modelo aprende a continuar con el texto. El texto en sí proporciona los tokens de destino, una forma de *Aprendizaje auto-supervisado*. Supongamos que “Snow falls tonight” es exactamente tres tokens. El **entradas** para pérdidas informáticas son los dos primeros tokens ("Snow", "falls"). Los **objetivos** son los tokens que los siguen ("falls", "tonight"). Las probabilidades a continuación son ilustrativas.

| Texto visible en esta posición | Siguiente token real | Probabilidad asignada | Pérdida en bits |
| --- | --- | --- | --- |
| Snow | falls | 1/2 | −log₂(1/2) = 1 |
| Snow falls | tonight | 1/8 | −log₂(1/8) = 3 |

Incluso si el modelo hubiera preferido “derretimientos” en la primera posición, ve el prefijo true “Snow falls” en la segunda posición de entrenamiento. Este es *El forzamiento docente*. Un máscara causal permite que ambas posiciones se calculen en una pasada sin mirar hacia adelante en el siguiente token.

Con un token objetivo conocido, la pérdida en una posición es `−log p`, donde `p` es la probabilidad asignada a ese token. Una probabilidad más baja da una pérdida mayor. Esto es entropía cruzada para un objetivo conocido, o probabilidad logarítmica negativa (NLL). Durante el entrenamiento, el optimizador utiliza el gradiente de pérdida para ajustar los pesos del modelo.

**De la pérdida a [perplejidad](#12-perplexity).** Con logaritmos base-2 la pérdida media en la tabla es `(1 + 3) / 2 = 2` bits. Elevar 2 a ese poder da 4. Con los logaritmos naturales la pérdida media es `ln 4` nats. La operación inversa da el mismo resultado, `exp(ln 4) = 4`. [Modelado de lenguaje causal](https://huggingface.co/docs/transformers/tasks/language_modeling), [calcular perplejidad](https://huggingface.co/docs/transformers/perplexity)

**¿Qué cambia en SFT y generación?** El ajuste fino supervisado puede usar pares de respuesta instruction-reference. Después de “Nombrar la precipitación en ‘Snow falls tonight,’” la respuesta objetivo podría ser “nieve”. En la capacitación de solo finalización, los tokens de pregunta proporcionan contexto mientras que la pérdida se calcula en los tokens de respuesta. En el tiempo de inferencia ordinario, no hay un objetivo de referencia o actualización de peso. El decodificador selecciona un nuevo token, que se une al prefijo para el siguiente paso. [Modos SFT](https://huggingface.co/docs/trl/sft_trainer)

```text
posición             1                  2
entrada              Snow               falls
prefijo visible      Snow               Snow falls
objetivo del corpus  falls              tonight
pérdida              −log₂ P(falls)     −log₂ P(tonight)   (según el prefijo)
```

!!! analogy "Analogía cotidiana"
    **Una tira de papel que cubre un ejercicio de dictado.** Un estudiante ve “Nieve” y apuesta por posibles continuaciones. El maestro revela la palabra real, “falls”. Cuanto menor sea la apuesta, mayor será la pérdida. Para la siguiente apuesta, el estudiante ve "Snow falls". Al escribir una historia de forma independiente, el estudiante continúa con las palabras que ellos mismos han escrito.

---

## 21. Ajuste y seguimiento de instrucciones {#21-instruction-tuning-instruction-following}

Un modelo base aprende a continuar con el texto. Una pregunta puede obtener una respuesta, otra pregunta en una lista o alguna otra continuación plausible. **Afinación de instrucciones** es un entrenamiento adicional que enseña al modelo a seguir instrucciones.

**Por ingeniería de prompts.** Con un modelo de chat afinado, utilice el formato de mensaje que vio durante el entrenamiento. [Aplicando un plantilla de chat](#30-prompt-template-chat-template)

---

## 22. RLHF, DPO y PPO {#22-rlhf-dpo-ppo}

Supongamos que dos respuestas abordan la misma pregunta. Un revisor prefiere el que indica la política de devolución del producto correctamente. Dicho par de preferencias puede usarse de diferentes maneras.

- En la **RLHF** clásica, las comparaciones humanas entrenan un modelo de recompensa. Obtiene nuevas respuestas, y un algoritmo de aprendizaje de refuerzo como **PPO** actualiza el modelo que las produce.
- **DPO** ajusta directamente la fuerza con que la política favorece la respuesta elegida sobre la rechazada, en relación con un modelo de referencia. Los pares de preferencias etiquetados son suficientes para este objetivo, sin un modelo de recompensa separado o un bucle RL que genere nuevas respuestas. [DPO paper](https://arxiv.org/abs/2305.18290)

!!! analogy "Analogía cotidiana"
    Podría entrenar a un juez sobre las preferencias de los comensales y luego hacer que el juez marque nuevos platos. O puede mostrar los pares de recetas de cocina e indicar cuál prefieren los comensales cada vez. Ambos enfoques dependen de lo que los comensales valoran.

El ajuste de preferencias cambia las respuestas y rechazos típicos. Una solicitud individual puede producir un error.

---

## 23. Ajuste fino, LoRA y QLoRA {#23-fine-tuning-lora-qlora}

**Ajuste fino** es una formación adicional sobre datos especializados.

- **ajuste fino completo** actualiza todos los pesos de modelo base entrenables. Todos los pesos, gradientes, estado del optimizador y cálculos intermedios necesitan memoria. Un modelo pequeño puede caber en un dispositivo. Para uno grande, los requisitos del dispositivo dependen del tamaño, la precisión, las longitudes de secuencia y la memoria disponible.
- **LoRA (adaptación de bajo rango)** entrena actualizaciones de bajo rango para capas seleccionadas mientras congela los pesos base. El tamaño del adaptador depende del rango, el recuento de capas y las dimensiones de la matriz.
- **QLoRA** entrena adaptadores en la parte superior de pesos cuantificados congelados. Sus autores demostraron el entrenamiento de adaptadores para un modelo de 65 mil millones de parámetros en un GB GPU 48. Los requisitos también dependen de la longitud de la secuencia y del tamaño del lote. [Dettmers et al., QLoRA](https://arxiv.org/abs/2305.14314)

En una capa lineal con LoRA, la misma entrada `x` sigue dos trayectorias. La matriz base `W` permanece congelada. Actualizaciones de entrenamiento `A` y `B`. Para simplificar, ajuste la escala del adaptador a 1. La desactivación de un adaptador separado deja solo el camino superior.

```{.text .ascii-diagram role="img" aria-label="Una rama aplica la matriz fija W a la entrada. La otra aplica primero A y luego B. La capa suma los dos resultados."}
           +--> W (fija) ------> W x ------+
           |                               |
Entrada x -+                               +--> (+) --> salida
           |                               |
           +--> A --> B -------> B (A x) --+
                matrices entrenables
```

!!! analogy "Analogía cotidiana"
    Sobre un plano de la ciudad colocas una lámina transparente con desvíos temporales. La ruta a la estación cambia aunque el plano siga intacto. Un desvío obsoleto puede incluso alargar el trayecto. Un adaptador LoRA también puede empeorar el resultado de una tarea conocida sin modificar los pesos de base.

Primero defina las respuestas y comprobaciones esperadas. Proporcione una fuente actual si falta información. Si el modelo malinterpreta el formato, aclarar la instrucción y dar ejemplos. Cuando el mismo error persiste en casos representativos, considere probar ajuste fino. Las instrucciones y los ejemplos en contexto siguen siendo útiles después de la adaptación.

---

## 24. Cuantización (GGUF, GPTQ, AWQ, EXL2) {#24-quantization-gguf-gptq-awq-exl2}

La cuantificación reduce la precisión de las representaciones numéricas, como los pesos del modelo, para ahorrar memoria y acelerar potencialmente la inferencia.

| Formato o método | Finalidad |
| --- | --- |
| GGUF | Un contenedor para pesos y metadatos. Los tensores pueden tener diferentes tipos, incluyendo F16 y tipos cuantificados. |
| GPTQ | Cuantificación del peso después del entrenamiento con una aproximación del error |
| AWQ | Cuantificación de peso informada por estadísticas de activación |
| EXL2 | Formato ExLlamaV2 con tasas de bits flexibles |

Las etiquetas como Q8, Q5 y Q4 se refieren a familias de esquemas con diferente precisión. El tamaño real y la velocidad también dependen de los factores de escala, la mezcla de tipos de tensor y los núcleos informáticos disponibles.

!!! analogy "Analogía cotidiana"
    Redondear las longitudes de la tabla al centímetro más cercano hace que una lista de materiales sea más simple. Esa precisión puede ser suficiente para un estante, pero deja una articulación que no encaja. Compruebe el trabajo real para el que se utilizarán las mediciones.

Compare las versiones originales y cuantificadas en entradas idénticas, especialmente código y tareas que requieren valores exactos. Medir la memoria y la latencia en el hardware de destino.

---

## 25. Destilación {#25-distillation}

En la destilación, un estudiante aprende a reproducir el comportamiento de un modelo de maestro. La destilación clásica utiliza la distribución de probabilidad del profesor. En la destilación a nivel de secuencia, el estudiante entrena en respuestas completas generadas por el maestro. Este último requiere solo pares prompt - respuestas. [Kim y Rush, destilación de conocimiento a nivel de secuencia](https://aclanthology.org/D16-1139/)

!!! analogy "Analogía cotidiana"
    El profesor elige la respuesta A. Con esa letra, el alumno no sabe cuánto dudó el profesor entre A y B. Tanto un reparto del 51% y el 49% como uno del 99% y el 1% sitúan a A en primer lugar, pero valoran de forma muy distinta la alternativa B.

---

## 26. Mezcla de expertos (MoE) {#26-mixture-of-experts-moe}

En una arquitectura de mezcla de expertos, el modelo contiene varias subredes de expertos, pero solo un subconjunto está activo para cada token en una capa de expertos. Esto soporta un gran recuento total de parámetros con un menor coste de cálculo por token.

!!! analogy "Analogía cotidiana"
    Un hospital grande tiene muchos especialistas. Cada paciente visita los dos o tres que necesita. El hospital tiene una amplia experiencia, pero un pequeño equipo maneja cada caso.

En Mixtral 8× 7B, el router en cada capa de MoE selecciona dos de ocho expertos para cada token. Las capas compartidas también funcionan. El recuento de parámetros activos, la memoria necesaria para todos los pesos y la latencia medida son cantidades distintas. [Arquitectura mixtral](https://arxiv.org/abs/2401.04088)

---

## 27. Olvido catastrófico {#27-catastrophic-forgetting}

Cuando el entrenamiento en nuevos datos degrada las capacidades aprendidas anteriormente, el modelo exhibe **El olvido catastrófico**. Esto es importante durante el [ajuste fino](#23-fine-tuning-lora-qlora){.term-link}.

**Lo que cambia [LoRA](#23-fine-tuning-lora-qlora).** Los pesos base permanecen fijos durante el entrenamiento del adaptador. Un adaptador activo cambia la salida de la capa, por lo que las habilidades anteriores pueden deteriorarse. Si el adaptador está separado y el modelo base no cambia, la desactivación restaura el modelo original. [Experimentos sobre el olvido con LoRA](https://arxiv.org/abs/2405.09673)

Compare el modelo con y sin el adaptador en dos conjuntos de validación. Utilice uno para la nueva tarea de clasificar incidencias y el otro para la habilidad anterior de extraer números de pedido. Si la extracción empeora, agregue otros ejemplos de esa tarea al entrenamiento y vuelva a ejecutar la comparación en los mismos conjuntos de validación. Reserve ejemplos separados de ambas tareas para el [Evaluación final](#eval-paired-holdout).

---

## 28. Sobreajuste y subajuste {#28-overfitting-underfitting}

- **Sobreajuste.** El modelo funciona bien en ejemplos de entrenamiento, pero notablemente peor en ejemplos no vistos de la misma distribución.
- **Subajuste.** El modelo ha aprendido muy poco del patrón subyacente y las luchas, incluso en los ejemplos de entrenamiento.

!!! analogy "Analogía cotidiana"
    Un estudiante reconoce las preguntas de práctica memorizadas, pero lucha cuando son reformuladas. Esta brecha entre tareas familiares y nuevas se asemeja a sobreajuste. Si incluso las preguntas familiares son difíciles, verifique cuánto material ha aprendido el estudiante.

**Diferenciar sobreajuste de un cambio en los datos.** Supongamos que un modelo [afinado](#23-fine-tuning-lora-qlora) en corto incidencias en ruso comete errores en la producción. Primero pruébelo en una muestra independiente de incidencias similar con la misma configuración. Una gran brecha en el rendimiento del entrenamiento sugiere sobreajuste. Si le va bien en la nueva muestra, pero falla principalmente en incidencias bilingue largo, verifique cómo ha cambiado la combinación de solicitudes. Ambos problemas pueden ocurrir juntos. [Condiciones para comparar conjuntos de datos](https://developers.google.com/machine-learning/crash-course/overfitting/overfitting)

---

## 29. Pruebas de referencia como MMLU, HumanEval y GSM8K (saturación, benchmark saturation) {#29-benchmark-mmlu-humaneval-gsm8k}

Las pruebas estandarizadas miden diferentes capacidades del modelo:

| Prueba de referencia | Qué mide |
| --- | --- |
| MMLU | Conocimiento en 57 materias, desde la física hasta la ley |
| HumanEval | Generación de código Python |
| GSM8K | Problemas verbales de matemáticas en la escuela primaria |
| HellaSwag | Finalización de sentido común |
| ARC | Razonamiento científico |
| TruthfulQA | La veracidad en las preguntas que invitan a conceptos erróneos comunes |

**En la práctica.** Un prueba de referencia da una amplia indicación de capacidad. Una puntuación MMLU más alta no le indica qué modelo genera JSON válido de manera más confiable en las entradas *su*. Pruebe con sus propios datos.

**pruebas de referencia adicional usado en 2024-2025**

| Prueba de referencia | Qué mide |
| --- | --- |
| GPQA | Preguntas de posgrado en física, química y biología |
| MATH / AMC | Desafiando la competencia matemática |
| Banco SWE | Solución de problemas reales de los repositorios GitHub |
| LiveBench | Actualiza las tareas para reducir la superposición con los datos de entrenamiento |
| Chatbot Arena | Recopila las preferencias de los participantes sobre las respuestas a su prompts |
| IFEval | Cumplimiento de las instrucciones verificables |
| BigCodeBench | Generación de código mediante bibliotecas y APIs |

**Saturación prueba de referencia.** Si casi todos los candidatos resuelven 99 de 100 tareas, las puntuaciones totales ofrecen poca ayuda para elegir un modelo. Inspeccione qué tareas pierde cada modelo y agregue ejemplos difíciles de su servicio. No hay umbral 90% universal. El tamaño de la muestra, la variación en las puntuaciones y las diferencias que importan para su tarea cuentan.

**Contaminación de datos.** Una tarea vista durante el entrenamiento puede inflar la capacidad aparente para resolver nuevas tareas. Nuevas preguntas reducen este riesgo. Los usuarios de la arena pueden seguir haciendo preguntas familiares. Para su propio sistema, mantenga un conjunto conjunto reservado separado y supervise la superposición con los datos de ajuste. [LiveBench](https://arxiv.org/abs/2406.19314), [Chatbot Arena](https://arxiv.org/abs/2403.04132)

---

## 29a. Cómo influyen los datos de entrenamiento en el modelo {#29a-training-data}

Los datos de entrenamiento influyen en qué idiomas, hechos, estilos de resolución de problemas y sesgos reproduce un modelo. Una respuesta específica también depende de la arquitectura, el objetivo de entrenamiento, el ajuste de preferencias, el contexto disponible y decodificación.

**Términos para saber**

- Un **Corte del conocimiento** establece un límite de tiempo para el conocimiento de entrenamiento. No implica un conocimiento completo de eventos anteriores. Un hecho actual todavía puede alcanzar el modelo en el prompt o desde una fuente externa.
- Un **Impuesto tokenización** es el espacio de contexto adicional que un tokenizador particular usa para texto comparable. Compara los recuentos de tokens para las traducciones de los mismos mensajes. Los resultados dependen del lenguaje, corpus y tokenizador. El recuento de tokens por sí solo no mide la calidad de la respuesta.
- **Contaminación de datos** ocurre cuando los ejemplos de prueba [prueba de referencia](#29-benchmark-mmlu-humaneval-gsm8k) entran en el conjunto de entrenamiento. Esta superposición puede inflar las estimaciones de rendimiento en nuevas tareas. Una coincidencia por sí sola no puede establecer si el modelo recordó una respuesta almacenada.
- **Sesgo de datos.** Si determinados puntos de vista políticos, contextos culturales o estilos de escritura dominan el material de entrenamiento, un modelo puede reproducir sus patrones. Esos patrones reflejan los datos y el proceso de capacitación.

**En la práctica**

- Compare prompts en sus idiomas de trabajo en las mismas tareas. Registrar la longitud de entrada, los errores y el costo.
- Para conocer los hechos actuales, proporcione una fuente fechada y verifique la respuesta en su contra. Un error no establece si el modelo vio el hecho durante el entrenamiento.

Un corpus mayor no garantiza que una respuesta específica sea true. Datos fundamentales en los que el usuario confía en una fuente disponible y comprueba que respalda la conclusión. [Fundamentación en fuentes respuestas en evidencia](#39-grounding)

---
