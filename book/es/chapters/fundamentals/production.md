# Modelos en producción {#vi-modern}

Para una primera lectura, comience con la [Comparación de dos versiones prompt](#eval-paired-holdout). Las secciones restantes son útiles al elegir un modelo y lanzar una aplicación.

## 51. Modelos y tokens de razonamiento {#51-reasoning-models}

Un modelo de razonamiento puede gastar tokens adicionales en trabajo intermedio antes de su respuesta final. Si esos tokens están disponibles depende de la interfaz. En el modo de pensamiento, por ejemplo, el DeepSeek API devuelve `reasoning_content` y `content` por separado. Otro APIs puede exponer solo la respuesta o un breve resumen de razonamiento. [Modo de pensamiento DeepSeek API](https://api-docs.deepseek.com/guides/thinking_mode/), [reasoning in the OpenAI API](https://developers.openai.com/api/docs/guides/reasoning/)

Esta distinción es importante para la aplicación. Si un usuario solicita JSON, analice el campo de respuesta final. Al medir la latencia, incluya el tiempo hasta que ese campo comience a llegar.

### Presupuesto y controles de razonamiento {#51-thinking-budget}

Algunas interfaces especifican un presupuesto de token, otras ofrecen niveles de esfuerzo o un interruptor de modo. Los valores admitidos, su significado y su facturación dependen del modelo en particular. El cero no es un ajuste universal para deshabilitar el razonamiento.

| Qué variar | Qué medir |
| --- | --- |
| Un presupuesto apoyado más pequeño y más grande | Precisión en las mismas tareas, tiempo de respuesta y uso de tokens |
| Modo encendido y apagado, cuando ambos están disponibles | Fracción de tareas resueltas, latencia y respuestas incompletas |
| Límite de token de salida | Si queda suficiente espacio después de los tokens intermedios para entregar la respuesta final |

### Cuándo usar un modelo de razonamiento {#51-when-reasoning}

| Tarea | Cómo comparar modos |
| --- | --- |
| Matemáticas y código | Verifique el resultado final mediante cálculos o pruebas. Compara el costo por tarea resuelta. |
| Planificación | Especifique las restricciones por adelantado y verifique que el plan propuesto las cumpla. |
| Extracción y clasificación | Comience con el modo más simple. Compruebe los fallos y ejemplos ambiguos para ver si se justifica la latencia adicional. |

Especifique las entradas, la tarea y un resultado verificable. Una explicación larga puede diferir del cálculo que realmente produjo la respuesta. A menudo es más útil solicitar un resultado intermedio en particular que puede verificar, como una fórmula o una cita de un documento.

---

## 52. Modelos multimodales {#52-multimodal}

Un modelo multimodal puede funcionar con **Más de un tipo de entrada**, como texto e imágenes. Las entradas que puede aceptar directamente dependen del modelo y la interfaz. Al cargar un PDF, la aplicación puede enviar imágenes de página, texto extraído o ambos al modelo.

### Cómo se convierten las imágenes en entradas del modelo {#52-image-tokens}

Un modelo recibe representaciones numéricas de una imagen. Un modelo puede tener en cuenta una cuadrícula de parches, otro para azulejos redimensionados a un nivel de detalle particular. Incluso la misma captura de pantalla puede incurrir en diferentes costos. [Examples for OpenAI models](https://developers.openai.com/api/docs/guides/images-vision)

Para estimar el costo de leer las etiquetas, comience con una foto y una pregunta sobre su letra pequeña. Compara los niveles de detalle soportados por la versión de tu modelo. Registre las dimensiones de entrada, el uso real de API y si el modelo lee el código del producto correctamente. Eso te da una estimación para esta cámara y tarea.

!!! analogy "Analogía cotidiana"
    Un plano amplio puede mostrar el color de una caja. Para leer su número de serie es posible que necesite un primer plano de la etiqueta. El costo de procesamiento depende de cómo el servicio maneje la imagen. Elija un nivel de detalle en el que el número sea legible.

### Prompts para tareas multimodales {#52-multimodal-prompting}

Cuando se trabaja con modelos de visión:

- **Especifique dónde buscar.** “Extraer la tabla en la esquina superior derecha de la imagen” da más dirección que “extraer los datos”.
- **Describa qué buscar.** “Esta captura de pantalla contiene un error de código. Encontrar la línea afectada” dirige la atención al código en lugar de a la interfaz circundante.
- **Especifique la tarea en texto.** La misma etiqueta puede proporcionar un código de producto, precio o fecha de vencimiento. Nombre el campo y defina el resultado para el texto ilegible.
- **Tener en cuenta las limitaciones.** Los modelos de visión pueden leer mal texto pequeño, confundir dígitos u contar mal objetos. Para tareas OCR con objetivos de precisión exigentes, pruebe herramientas OCR especializadas.

Antes de procesar un lote, mida las imágenes representativas en las dimensiones previstas, el nivel de detalle y la versión del modelo. Utilice estas medidas para [Estimación del costo](#56-token-economics).

### Más allá del texto y las imágenes. Audio y vídeo {#52-audio-video}

Un servicio puede aceptar audio directamente o transcribirlo y pasar texto al modelo. Para el vídeo, la duración, el muestreo de fotogramas, la resolución y la pista de audio todo importa. El modelo no puede ver un evento que ocurre completamente entre los fotogramas muestreados.

Compruebe las unidades de facturación para la versión exacta y comparar la estimación con el uso de una solicitud real. Grabar la versión del modelo, la fecha y los ajustes de muestreo. No hay conversión universal de minutos de audio o video a tokens de texto.

---

## 53. Evaluación (evals) {#53-evals}

**Evals** evaluar sistemáticamente prompts y modelar el comportamiento en un conjunto de casos de prueba. [Pruebas de referencia](#29-benchmark-mmlu-humaneval-gsm8k){.term-link} caracteriza modelos en tareas estandarizadas. Los Eval pueden apuntar a *su sistema particular* y *El trabajo que sus usuarios necesitan hacer*.

Probar los mismos registros antes y después de un cambio prompt revela qué clases mejoraron y cuáles retrocedieron. Guarde los resultados esperados, la revisión de la evaluación y ejemplos de desacuerdos.

### Datos reservados y comparación pareada de prompts {#eval-paired-holdout}

Supongamos que está eligiendo el orden de bloques para un clasificador incidencia de soporte. Utilice un **conjunto de desarrollo** para inspeccionar errores, editar instrucciones y seleccionar ejemplos. Reserva un **Prueba conjunto reservado** hasta que hayas elegido las variantes finales y el criterio de éxito. Mantenga los mensajes de un cliente sobre una incidencia, junto con casi duplicados, en la misma división. De lo contrario, un prompt puede verse bien en casos que ya ha estudiado. Para estimar el rendimiento en incidencias futuro, espere un período de tiempo posterior.

Ejecute el mismo **conjunto de regresión** antes de cada versión y agregue casos a medida que descubra fallas. Por ejemplo, agregue la incidencia de ayer donde el modelo mezcló dos tiendas. Vale la pena revisar cada cambio. Una vez que el equipo ha examinado estos fallos y revisado el prompt en respuesta, esos ejemplos son familiares. Utilice incidencias nunca antes visto para la estimación final.

```{.text .ascii-diagram role="img" aria-label="Revisa el prompt con datos de desarrollo y repite las pruebas de regresión. Fija las variantes y el criterio antes de comparar ambas en las mismas incidencias del conjunto reservado."}
Agrupar las incidencias muy similares antes de dividir los datos
  |
  +--> Desarrollo: ajustar el prompt  <---+
  |          |                            |
  |          v                            |
  |    ¿Pasa la regresión? --------- no --+
  |          |
  |          v sí
  |    Fijar los prompts A y B y el criterio de éxito
  |          |
  v          v
Reserva --> comparar A y B con las mismas incidencias
```

**Comparación pareada.** Ejecute ambas versiones en los mismos registros con el mismo modelo y configuración. Decide de antemano cómo contar las respuestas no analizables. Aquí cuentan como errores. Los siguientes números ilustran 100 registros independientes. Cada registro contribuye a exactamente una fila. Para encontrar el total de una versión, agregue las filas donde estaba bien.

| Resultado en el mismo registro | Registros | Cambio en las respuestas correctas |
| --- | ---: | ---: |
| Ambos a la derecha | 70 | 0 |
| Ambos equivocados | 10 | 0 |
| Nueva versión fija una respuesta | 15 | +15 |
| La nueva versión introdujo un error | 5 | −5 |

La versión anterior tenía 75 correcto y la nueva 85 correcto. La precisión aumentó de 75% a 85%, una ganancia de **10 puntos porcentuales**. Para la moderación, examine los cinco nuevos errores por separado. Un aumento en las aprobaciones de false puede violar un [criterio de aceptación](#task-acceptance) incluso cuando la precisión promedio mejora.

**Primeros pasos : 2/5** · [Rastrear el pasaje perdido →](#rag-evidence)

### Cómo evaluar la propia evaluación {#eval-verifier-quality}

Una puntuación alta es significativa solo si las pruebas distinguen el comportamiento prometido de algo que simplemente se asemeja a él. Muestra las soluciones aceptadas y rechazadas, escribe lo que la tarea prometió y comprueba cada solución contra la promesa independientemente de la puntuación. Busca dos modos de falla. Una implementación correcta puede haber sido rechazada debido a una restricción no declarada en sus componentes internos. Una prueba rota puede haber pasado porque todas las pruebas fallaron la misma combinación de entrada. [Un número de pedido en dos tiendas](#agent-independent-verification)

Esto también se aplica al pruebas de referencia público. En una auditoría de la parte pública de SWE-bench Pro (731 tareas), los autores estimaron que alrededor de 30% de las tareas eran problemáticas, citando cuestiones como pruebas demasiado estrictas y requisitos difíciles de inferir de la declaración de la tarea. Esa estimación se aplica al conjunto de datos estudiado. Para su propia suite, examine casos específicos y registre las especificaciones, pruebas y versiones del entorno. Si solo cambia el verificador, vuelva a puntuar las soluciones guardadas e informe qué puntuaciones se han movido y por qué. [SWE-bench Auditoría profesional](https://openai.com/index/separating-signal-from-noise-coding-evaluations/)

!!! analogy "Analogía cotidiana"
    Si una báscula da un peso inesperado para un paquete, compruebe la báscula y el paquete. Prueba con pesas conocidas, incluidas dos juntas: la báscula podría funcionar para una carga ligera y fallar para una más pesada. En una suite de evaluación, las implementaciones con comportamiento conocido juegan el papel de esos pesos.

Las respuestas de referencia y un análisis de discrepancias son suficientes para esta comparación. Si una decisión de liberación depende del tamaño de la ganancia, [estimar la incertidumbre](#eval-statistics). Para respuestas abiertas, dale al juez [criterios de puntuación explícitos](#53-eval-rubrics).

### Tipos de evaluación {#53-eval-types}

| Tipo | Método | Cuándo usarlo | Ejemplo cotidiano |
| --- | --- | --- | --- |
| **Coincidencia exacta** | Requiere igualdad con la referencia | Clasificación, extracción de hechos | Una prueba de opción múltiple cuya respuesta correcta es B |
| **NLP métricas** (BLEU, ROUGE, token F1) | Comparar palabras o secuencias simbólicas con una referencia | Resumen, traducción, extracción | “Se permiten devoluciones” y “No se permiten devoluciones” comparten varias palabras a pesar de los significados opuestos. |
| **Ejecución de código** | Ejecutar código generado contra pruebas | Generación de código | Un programa debe pasar sus pruebas unitarias |
| **LLM-como-juez** | Otro modelo evalúa la respuesta | Preguntas abiertas, calidad de escritura | Un editor revisa la historia de un reportero |
| **Evaluación humana** | Las personas evalúan las respuestas | Validación final y casos en disputa | Un grupo focal prueba un producto |

### Un modelo de lenguaje como juez {#53-llm-as-judge}

Para evaluar la respuesta de un modelo, puede dar Chat GPT o Claude la pregunta original, la respuesta y los criterios de evaluación. Pida al juez que aplique esos criterios y explique su calificación. También puede utilizar este enfoque para comparar las respuestas del mismo modelo en diferentes prompts.

**Escollos**

- **Sesgo de longitud.** Los jueces modelo pueden preferir respuestas más largas y detalladas, incluso cuando una respuesta más corta es mejor.
- **Sesgo de posición.** Un juez puede favorecer la primera o segunda respuesta independientemente de la calidad. A través de un conjunto de pares, aleatorizar cuya respuesta aparece primero. Si la liberación depende de una comparación particular, presente ese par en ambos órdenes. Pida a una persona que lo revise si el ganador cambia.
- **Autopreferencia.** Un juez puede favorecer las respuestas generadas por un modelo de su propia familia.

!!! analogy "Analogía cotidiana"
    Un catador prefiere el primero de dos tés. Intercambias las tazas y vuelve a elegir la primera. Ahora ha ganado el otro té. Antes de cambiar de proveedor, conviene comprobar cuánto influye el orden de presentación.

### Cómo construir un proceso de evaluación {#53-eval-practice}

1. **Recoger ejemplos etiquetados** con las respuestas esperadas. Incluya casos comunes y límite, entradas vacías y tipos de fallas críticas. Elija el tamaño de la muestra de acuerdo con la precisión que necesita y la frecuencia de casos raros.
2. **Definir métricas.** ¿Qué importa para esta tarea: precisión, memoria, estilo o velocidad?
3. **Automatiza la ejecución.** Escribe un script que procese los ejemplos y calcule las métricas. Conserva los resultados.
4. **Guarde los resultados de referencia.** Después de cambiar el prompt o modelo, vuelva a ejecutar los mismos casos y compare las respuestas en pares.
5. **Mantener los fracasos confirmados** en un conjunto de regresión. Después de ajustar una solución en un caso conocido, compruebe la generalización en ejemplos separados.

## 54. Lost in the Middle {#54-lost-in-middle}

En *Perdido en el medio*, los investigadores cambiaron la posición de un documento relevante en cuestión respondiendo y de un par clave-valor en recuperación. Para varios modelos, la precisión cayó cuando la información necesaria apareció en medio de una entrada larga. El efecto varía según la tarea y el modelo. Estas mediciones describen la precisión de la respuesta. No establecen un mecanismo causal a nivel de cabezas de atención individual. [Liu et al., Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/)

**Probando su propio proceso RAG.** Tome una pregunta con una respuesta conocida y un conjunto de documentos donde solo uno la contiene. Mueva ese documento al principio, medio y final, manteniendo la pregunta en el mismo lugar. Repita para varias preguntas y longitudes de contexto. Compruebe que cada variante cabe en la ventana y, a continuación, compare la precisión por posición. Donde poner una instrucción de clasificador necesita un [Experimento separado](#2).

---

## 55. Encadenamiento de prompts y descomposición de tareas {#55-prompt-chaining}

El encadenamiento prompt divide una tarea compleja en **una secuencia de pasos más simples**, cada una manejada por una llamada de modelo separada. La salida de uno se convierte en entrada para el siguiente.

!!! analogy "Analogía cotidiana"
    Una persona mide una ventana para cortinas, otra corta la tela y una tercera la dobla. Si la primera persona intercambia altura y anchura, el resto puede hacer su trabajo perfectamente y aún así producir cortinas que no encajan. Verificar las mediciones antes de cortar ahorra trabajo, pero lleva tiempo.

¿Qué pasos separados le dan

- **Un resultado intermedio a comprobar.** Por ejemplo, compare los números extraídos con la fuente antes de escribir un resumen.
- **Compruebe cada paso por separado.** Si el paso 3 produce un resultado incorrecto, compruebe su entrada contra el valor esperado. Si el error vino de arriba, vuelva a la primera discrepancia. Arréglalo y vuelve a ejecutar toda la cadena.
- **Elección de modelos.** Utilice un modelo menos costoso para las etapas simples y uno más fuerte para las etapas difíciles.
- **Validación entre pasos.** Compruebe el formato, la calidad o la seguridad antes de enviar el resultado.

### Patrones habituales {#55-patterns}

| Modelo | Cómo funciona | Ejemplo |
| --- | --- | --- |
| **Cadena secuencial** | Los pasos se ejecutan en orden | Extraer data → classify → componer una respuesta |
| **Cadena condicional** | Un resultado determina el siguiente paso | Detectar language → translate si Russian → classify |
| **Cadena paralela** | Ejecute pasos independientes simultáneamente, luego combine los resultados | Análisis de sentimientos + informe de entidad extraction → final |
| **Cadena iterativa** | Repita un paso con comentarios | Generate → check → regenerar si es necesario |

### Map-reduce para documentos largos {#55-map-reduce}

Si un documento excede la [ventana de contexto](#11-context-window){.term-link}, una opción es reducir el mapa:

1. **Dividir:** Divide el documento en trozos que se ajusten.
2. **Mapa:** procesar cada fragmento en una llamada separada, potencialmente en paralelo.
3. **Reducir:** agregar los resultados intermedios con un prompt final.

```text
capítulos → resumir cada uno y citar las cláusulas → ¿caben los resúmenes juntos?
                                                ├─ sí  → responder y cotejar con el original
                                                └─ no  → resumir por grupos y repetir
```

!!! analogy "Analogía cotidiana"
    Para contar las menciones de “presupuesto” en un informe de 500 páginas, dé a cada lector un conjunto diferente de páginas y haga que cuenten las menciones en esas páginas (mapa). A continuación, agregue los recuentos (reducir). Los lectores pueden trabajar en paralelo. Si también necesita explicar un rebasamiento, el paso final tiene que conectar explicaciones de diferentes capítulos.

Incluso los resúmenes de capítulos pueden no caber en una sola solicitud de un libro grande. Combínalos en niveles, reservando espacio para cada resultado. Si un contrato establece una regla al principio y una excepción en un apéndice, los resúmenes independientes pueden perder esa relación. Conservar las referencias de origen, las preguntas de prueba que abarcan fragmentos y el presupuesto para el tiempo y las llamadas.

---

## 56. Coste de los tokens {#56-token-economics}

Los costos de la aplicación dependen de las tasas, la longitud de entrada y respuesta, los hits de caché y las llamadas repetidas. Una comparación útil es el costo por tarea completada con éxito.

### Cómo controlar el coste {#56-cost-optimization}

Calcule los cargos de entrada y salida por separado utilizando las tasas del modelo elegido. Si los tokens de entrada o razonamiento en caché se contabilizan por separado, use el desglose de uso del API.

| Qué cambiar | Lo que afecta el costo | Qué más comprobar |
| --- | --- | --- |
| Cachear el prefijo compartido | Parte de la entrada puede usar una tasa diferente | Tasa de aciertos de caché |
| Modelo o modo de procesamiento | Precio por unidad de trabajo | Precisión y reintentos |
| Lote asíncrono | El servicio puede cobrar una tarifa diferente | Tiempo hasta la finalización |
| Prompt y longitud de la respuesta | Número de tokens facturables | Si la información requerida sobrevive |
| Formato de respuesta | Las claves y la sintaxis agregan tokens, pero los campos cortos pueden reemplazar la prosa larga | Cuenta de tokens para el mismo contenido |
| Límite de generación | Límites de uso para una llamada | Truncamientos y el costo de los reintentos |

**Antes de empezar.** Utilice `llama-tokenize` de llama.cpp y [Archivo modelo Q6_K](#prompt-order-reproduction). En el directorio de modelos, ejecute `llama-tokenize -m Qwen3.5-4B-Q6_K.gguf --no-bos --ids -p 'Approved'`. En un shell `sh`, repita el comando con `'{"status":"Approved"}'` como último argumento. Comparar las longitudes de las listas ID. No se necesita ningún servidor.

**Contando el ejemplo.** Para un solo estado, el Qwen3.5-4B tokenizador de `Qwen3.5-4B-Q6_K.gguf` cuenta con un token para `Approved` y cinco para `{"status":"Approved"}`. Estos recuentos excluyen el plantilla de chat. Aquí la clave y la sintaxis añaden cuatro tokens. Un conjunto compacto de campos podría usar menos tokens que una explicación multilínea.

**Estimación del costo de una solicitud**

```
Coste = (input_tokens × input_price) + (output_tokens × output_price)

Tarifas ficticias para este ejemplo (por millón de tokens)
  Entrada: $2.50 / 1M tokens
  Salida: $10.00 / 1M tokens

  Un prompt de 2000 tokens y una respuesta de 500 tokens
  = (2000 × $0.0000025) + (500 × $0.000010) = $0.005 + $0.005 = $0.01

  10 000 peticiones al día = $100 al día = $3000 en 30 días
```

Compare el costo por caso resuelto cuando [modelos de conmutación](#57-model-selection), [Dividir una solicitud en pasos](#55-prompt-chaining) o [Almacenamiento en caché del prefijo](#37-prompt-caching). Medir la precisión de nuevo para cada variante.

---

## 57. Cómo elegir un modelo para cada tarea {#57-model-selection}

El uso del modelo más capaz para cada solicitud puede agregar costo y latencia sin mejorar la calidad de la tarea. Elija el modelo midiendo las compensaciones que importan a su aplicación.

### Criterios para tomar una decisión {#57-decision-framework}

| Qué comparar | Cómo comparar los modelos candidatos |
| --- | --- |
| Calidad | Utilice las mismas solicitudes, respuestas de referencia y criterios de aceptación. Inspeccione los errores por categoría de tarea. |
| Coste | Para un API, cuente el costo por tarea completada, incluidos los reintentos. Para inferencias locales, tenga en cuenta el hardware, la utilización y el mantenimiento. |
| Latencia | Mide el tiempo hasta el primer token y completa la respuesta en longitudes y carga objetivo. |
| Privacidad y disponibilidad | Rastrear datos a través de servicios y registros. Compruebe las cuotas API o la disponibilidad de cómputo local. |
| Adaptación | Compruebe las herramientas compatibles con la versión exacta: instrucciones, adaptadores, ajuste fino y llamadas a herramientas. |

**Probando una cascada**

1. Comience con un modelo rápido y económico.
2. Mida la calidad de la tarea con [evals](#53-evals){.term-link}.
3. Si la calidad falls corto, probar un modelo más capaz.
4. Los sistemas de producción a menudo usan **enrutamiento**: envía solicitudes más simples a un modelo pequeño y solicitudes más difíciles a uno más grande.

---

## 58. Versionado y ciclo de vida de los prompts {#58-prompt-versioning}

Trata a un prompt de producción como un código. Evoluciona, y un cambio puede introducir regresiones. Las versiones le permiten retroceder, identificar la edición que causó un problema, ejecutar comparaciones A/B y coordinar el trabajo en un equipo.

### Registros de prompts e integración con CI/CD {#58-prompt-registry}

Un **Registro prompt** almacena prompts centralmente junto con metadatos:

- **Versión:** v1.0, v1.1, v2.0, y así sucesivamente.
- **Autor y fecha:** ¿Quién lo cambió y cuándo?
- **Cambiar registro:** ¿Qué cambió y por qué?
- **Resultados de Eval:** métricas de calidad para cada versión.
- **Modelo:** el modelo para el que fue diseñado el prompt.

**Usar evals en una versión.** Ejecutar una comparación pareada en el [conjunto de regresión de liberación](#eval-paired-holdout) para cada candidato prompt. Defina el cambio de precisión permitido y la tasa máxima de error crítico de antemano. Por ejemplo, una divulgación confirmada de los bloques de pedidos de otra tienda se libera incluso si la precisión promedio mejora. Tener en cuenta la incertidumbre y el tamaño de la muestra: no ver errores en diez solicitudes dice poco sobre un fallo raro. Guarde las versiones, los nuevos ejemplos de error y el motivo de la decisión. Después de CI, continúe con [Controles sobre el tráfico real](#production-rollout).

!!! analogy "Analogía cotidiana"
    Antes de colocar una pieza, un trabajador de la fábrica verifica su diámetro con un medidor. Una parte de gran tamaño se deja de lado. Una grieta dentro del metal todavía puede deslizarse. Las evaluaciones prompt antes de un despliegue detectan los tipos de fallas que cubren sus controles.

Un nombre de modelo puede ser un alias móvil o una instantánea específica. Registre la revisión real devuelta cuando esté disponible. Antes de cambiar, compare las configuraciones antiguas y nuevas en los mismos ejemplos para errores, latencia y costo.

**Herramientas.** Los ejemplos incluyen PromptLayer, LangSmith, Braintrust o Git además de sus propios scripts de evaluación.

---

## 59. Gestión de errores y estrategias alternativas {#59-error-handling}

Un cliente ve "No se puede recuperar el estado del pedido". Para decidir qué hacer a continuación, la aplicación debe saber dónde falló la solicitud y si el servicio ya realizó la operación.

### Cuándo reintentar y qué decirle al usuario {#59-retry-patterns}

| ¿Qué pasó? | Lo que hace la aplicación |
| --- | --- |
| El servicio temporalmente tarifas limitadas peticiones | Honor `Retry-After` cuando se suministra. Aumente el retraso entre intentos y agregue jitter para que los clientes no regresen todos a la vez. Limitar tanto el número de intentos como la espera total. |
| Cuota pagada agotada, clave inválida o acceso denegado | Finaliza la solicitud con un mensaje claro. Volver a intentar bajo las mismas condiciones no arreglará la causa. Para algunos APIs, inspeccione el cuerpo de una respuesta 429 para distinguir causas. |
| Tiempo de espera después de enviar un comando | Una lectura se puede volver a intentar dentro del presupuesto. Antes de repetir una escritura, compruebe el resultado de la operación por ID o use la clave de idempotentencia del servicio. [Ejemplo incidencia](#tool-idempotency) |
| Respuesta truncada o no válida para el esquema | Inspecciona la razón de parada y valida el objeto. Un intento de regeneración limitada puede corregir un error de formato. |
| Respuesta plausible, cuestionable estado del pedido | Verifique el almacén, el número y el estado contra el sistema de registro. Un regex comprueba el formato de número. El acuerdo entre los modelos no puede establecer que el orden existe. Si la fuente no está disponible. |
| Modelo de rechazo | Devuelve la respuesta especificada del producto. Si la tarea es realmente ambigua, pida una aclaración. Una negativa justificada termina esta rama. |
| Servicio primario no disponible | Utilice un respaldo probado solo si está aprobado para los datos y las operaciones y admite el contrato requerido. De lo contrario, informe la falta de disponibilidad temporal. |

---

### Observabilidad después del lanzamiento {#observability-trace}

Un modelo dio el período de retención incorrecto para una orden de recolección. Un **trace** conecta las etapas de una solicitud a través de un `trace_id` común. Cada etapa (span) tiene su propio `span_id`. Su `parent_span_id` identifica la etapa que lo llamó. El ejemplo utiliza el IDs abreviado y ficticio.

| trace_id | span_id | parent_span_id | ms |
| --- | --- | --- | ---: |
| ex-42 | s1 | — | 360 |
| ex-42 | s2 | s1 | 35 |
| ex-42 | s3 | s1 | 310 |
| ex-42 | s4 | s1 | 8 |

Span `s1` cubre toda la solicitud. Los tres niños apuntan a ello. El más largo es el `s3`. Sus 310 ms ya están incluidos en los 360 ms del padre. Para encontrar la causa de la respuesta incorrecta, inspeccione los detalles de cada etapa.

- **s2. Recuperar políticas.** La herramienta `lookup_policy` encontró `P1@v3` y `P2@v4` en el índice `i7`. Solo `P1@v3` llegó al prompt.
- **s3. Generación.** Prompt `pickup-v3`, revisión del modelo `m2`, 260 tokens de entrada y 18 de salida. Primer token después de 140 ms, finalización normal.
- **s4. Validar respuesta.** El esquema pasó. La fuente `P1@v3` da los tiempos de entrega del servicio de mensajería, pero la solicitud se refiere a la recogida. Enviado para revisión.

El modelo completado dentro del límite. El pasaje relevante `P2@v4` fue encontrado pero desapareció mientras se ensamblaba el contexto. Utilice la traza para reproducir la selección de documentos en datos anónimos y [Verifica la respuesta con la fuente](#rag-evidence). Un HTTP 200 por sí solo no podría mostrar esto. En la producción, también récord de intento IDs para reintentos. Mantener solo los atributos necesarios y definir quién puede leer las huellas y cuánto tiempo se guardan. [Trazas, métricas y registros en OpenTelemetry](https://opentelemetry.io/docs/concepts/observability-primer/)

**A través de muchas solicitudes.** Un mayor tiempo de percentil 95 hasta el primer token (p95 TTFT) significa latencia aumentada en el límite del 5% más lento de las solicitudes. Una fracción creciente de respuestas detenidas por el límite de token señala un problema de finalización. Una fracción descendente soportada por la fuente en una muestra etiquetada señala un problema de calidad. Estas medidas tienen diferentes denominadores y causas. Compáralos antes y después de la versión por modelo, prompt y versión de índice.

!!! analogy "Analogía cotidiana"
    **Un número de seguimiento de paquetes.** Para un paquete, puede ver qué depósito lo aceptó, a dónde fue y dónde se mezcló una dirección. Eso es un rastro. En los paquetes, puede contar las entregas tardías y los destinatarios incorrectos. Un camión más rápido no reparará un paquete entregado a tiempo en la dirección equivocada.

Si recopila estos rastros con OpenTelemetry, [comparar los campos de modelo y herramienta con las convenciones de GenAI](#otel-reference).

### Despliegue de cambios y criterios para revertirlos {#production-rollout}

Suponga que una nueva versión responde preguntas de estado de orden. En un **despliegue de sombra**, recibe copias de las solicitudes autorizadas, mientras que los clientes aún ven la respuesta de la versión actual. La sombra lee datos con notificaciones y escribe deshabilitado. Compare ambas respuestas con el registro de la misma tienda y el número tal como estaba en el momento de la solicitud.

En un **despliegue canario**, la nueva versión sirve a una pequeña cantidad preseleccionada de solicitudes reales. Acordar primero los criterios de parada y las observaciones mínimas. La divulgación confirmada del estado de otra tienda, por ejemplo, detiene el lanzamiento inmediatamente. Para el costo y la latencia, espere suficientes solicitudes comparables. Realice un seguimiento de p95 y p99 para obtener el primer token y la respuesta completa, la fracción de estados verificados y el costo por solicitud exitosa. Tenga en cuenta los cambios en la proporción de solicitudes largas.

Si se activa un criterio de parada, enruta el tráfico de vuelta a una combinación compatible conocida de prompt, modelo e índice. Repita las solicitudes de control para confirmar que se han recuperado tanto las respuestas correctas como el rendimiento del servicio.

Si el agente solicitó un soporte incidencia durante el canario, verifique esa operación por separado. Busque su clave de operación en el registro y compárela con el sistema de soporte. Si la respuesta se perdió, mantenga la operación pendiente de reconciliación hasta que se confirme su resultado. Cierra una incidencia existente solo si las reglas del servicio lo permiten y tienes los permisos necesarios. [Recuperando una operación por su clave](#agent-recovery)

---

## 60. MCP (Model Context Protocol) {#60-mcp}

MCP (Model Context Protocol) define cómo una aplicación intercambia mensajes con servidores. Un cliente puede leer un **recursos** como un documento, proporcionar argumentos a un **plantilla de prompt**, o llamar a un **herramienta** como la búsqueda de calendario.

### Arquitectura de MCP {#60-mcp-architecture}

- **Anfitrión:** una aplicación como IDE o cliente de chat. Crea clientes, administra permisos y determina qué herramientas y datos están disponibles para el modelo.
- **Cliente:** el componente host que intercambia mensajes con un servidor. Cada solicitud lleva la versión del protocolo y las capacidades del cliente compatibles.
- **Servidor:** proporciona capacidades anunciadas, como herramientas o recursos. Un servidor puede servir a clientes de varios hosts.

```text
Usuario → Host (IDE o chat) ↔ modelo
                 ├── Cliente A ↔ Servidor A (documentos)
                 └── Cliente B ↔ Servidor B (calendario)
```

Por ejemplo, el modelo propone una búsqueda de calendario. El host comprueba el permiso y envía la solicitud al servidor de calendario a través del cliente B. El servidor responde, y el host decide cuánto del resultado pasar al modelo. En la especificación MCP del 28 de julio de 2026, las solicitudes son autónomas. Un servidor puede anunciar sus capacidades en respuesta a `server/discover`. [Arquitectura en la especificación MCP actual](https://modelcontextprotocol.io/specification/latest/architecture)

**Por qué esto es importante para ingeniería de prompts**

- **Operaciones estándar.** Un cliente puede descubrir e invocar herramientas a través de operaciones comunes. Cada servidor todavía necesita un controlador que convierta una solicitud de herramienta en una operación en su servicio.
- **Ecosistema.** Los servidores MCP existentes se conectan a bases de datos, GitHub, Slack, Google Drive y sistemas de archivos, entre otros servicios.
- **Descripciones de herramientas.** El host selecciona las herramientas disponibles y convierte las descripciones del servidor MCP al formato de llamada de herramientas del modelo. El [prompt de sistema](#31-system-prompt) guía cuando el modelo propone una llamada. La aplicación comprueba el permiso para ejecutarlo.

El propietario de la integración decide qué autoridad utiliza una llamada, cómo se verifican los permisos y qué sucede en caso de fallo. Prueba de carga y recuperación contra el servicio seleccionado. [Permisos para una búsqueda de pedidos](#agent-tool-identity)

---
