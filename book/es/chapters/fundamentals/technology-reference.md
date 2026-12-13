# Consulta sobre recuperación de documentos y protocolos {#technology-reference}

Si una respuesta no está de acuerdo con un documento, comience por [Comprobar la citación](#rag-evidence). Esta referencia apoya las siguientes dos decisiones: cómo configurar la recuperación y cómo conectar la observabilidad o un servicio externo.

## 41a. Modelos de embeddings y bases de datos vectoriales {#41a-embedding-models-vector-db}

[RAG](#40-rag-retrieval-augmented-generation) puede usar la búsqueda léxica, la búsqueda vectorial o ambas. Para la recuperación con [vectores](#6-embedding) denso, elija cómo codificar documentos y consultas, dónde almacenar los vectores y cómo medir la similitud.

### Modelos de embeddings {#41a-embedding-models}

Una recuperación modelo de embeddings aprende a colocar consultas relacionadas y fragmentos cerca una de la otra en el espacio vectorial. Muchos sistemas utilizan un modelo separado para este paso.

Las dimensiones a continuación provienen de tarjetas modelo verificadas el 10 de diciembre de 2026. Los vectores con el mismo número de coordenadas todavía pueden pertenecer a espacios incompatibles. Al cambiar de modelo, compruebe que los codificadores de consulta y de documentos son compatibles y mida Recall-k en consultas con fragmentos relevante conocido.

| Modelo | Dimensiones | Detalles |
| --- | ---: | --- |
| `text-embedding-3-small` / `text-embedding-3-large` | 1,536 / 3,072 por defecto | El API admite incrustaciones más cortas para estos modelos. [OpenAI documentation](https://developers.openai.com/api/docs/guides/embeddings) |
| `voyage-3` | 1,024 | Recuperación multilingue. [Documentación Voyage AI](https://docs.voyageai.com/docs/embeddings) |
| `BAAI/bge-m3` | 1,024 | También soporta representaciones de recuperación distintas a su vector denso. [Tarjeta modelo BGE-M3](https://huggingface.co/BAAI/bge-m3) |
| `intfloat/e5-mistral-7b-instruct` | 4,096 | Dar formato a la consulta de búsqueda con una instrucción que describe la tarea. [Tarjeta modelo E5-Mistral](https://huggingface.co/intfloat/e5-mistral-7b-instruct) |
| `embed-multilingual-v3.0` | 1,024 | La variante `light` de la misma generación tiene 384 dimensiones. [Referencia coherente](https://docs.cohere.com/docs/cohere-embed) |

**Métricas de similitud**

- **Similitud del coseno** es el coseno del ángulo entre dos vectores distintos de cero y se encuentra en [− 1, 1]. Los vectores unitarios (1, 0) y (− 1, 0) tienen similarity −1. La normalización de la longitud deja la dirección sin cambios.
- **Producto punto** toma en cuenta tanto la dirección como la longitud. Para vectores unitarios es igual a similitud de coseno. Compruebe si su servicio de búsqueda informa de similitud en bruto, distancia o una puntuación transformada.
- **Distancia euclidiana** es la distancia ordinaria entre los puntos. Los valores más pequeños significan puntos más cercanos.

**En la práctica.** Al comparar modelos de incrustación, mida la frecuencia con la que aparece el pasaje requerido en los resultados top k para sus consultas. Si la recuperación lo encuentra pero el prompt lo omite, compruebe el [selección de pasaje](#rag-evidence) posterior.

### Bases de datos vectoriales {#41a-vector-db}

La búsqueda vectorial encuentra los vecinos más cercanos (*nearest neighbor*). Por ejemplo, puede recuperar los diez fragmentos cuyos vectores están más cerca del vector de la pregunta. Se puede usar una biblioteca de índices, una base de datos especializada o una extensión de una base de datos existente. PostgreSQL con pgvector permite buscar por similitud y comprobar a la vez la igualdad de campos.

| Tienda o biblioteca | Tipo | Características |
| --- | --- | --- |
| FAISS | Librería de índices vectoriales | Guarde y cargue los índices CPU con `write_index` y `read_index`. Mueva los índices GPU al CPU antes de escribirlos. La aplicación proporciona acceso al servidor y transacciones. [Documentación FAISS](https://github.com/facebookresearch/faiss/wiki/Index-IO%2C-cloning-and-hyper-parameter-tuning) |
| Croma | Base de datos incrustable | Una opción sencilla para prototipos y pequeños proyectos |
| Pinecona | Servicio en la nube | Servicio gestionado que gestiona la administración y el escalado |
| Qdrant | Servidor de código abierto | Implementado en Rust, con filtrado y énfasis en el rendimiento |
| Weaviate | Servidor de código abierto | Integraciones modelo de embeddings y búsqueda híbrida |
| pgvector | Extensión PostgreSQL | Puede usar su base de datos PostgreSQL existente |

**Ejemplo de [RAG](#40-rag-retrieval-augmented-generation) con vectores densos.** Dividir documentos en [fragmentos](#41-chunking), codificarlos e indexar los vectores. Codifique la consulta en un espacio compatible, recupere fragmentos cercanos y seleccione el contexto para el modelo.

---

## Reordenación y búsqueda híbrida {#41b-reranking}

Si la fragmentos irrelevante tiene un alto rango o la recuperación pierde códigos de producto, compare dos cambios: reordenación los candidatos recuperados y agregar la búsqueda de palabras clave.

### Reordenación (reranking) {#41b-reranking-detail}

Después de la recuperación inicial, un **reranker** puntúa el candidato fragmentos de nuevo en el contexto de la consulta.

- Un **bi-encoder** calcula vectores de consulta y documento por separado. Pueden prepararse vectores de documento durante la indexación.
- Un **encoder cruzado** procesa la consulta junto con cada candidato. Esto puede mejorar la clasificación, pero cuesta un cálculo adicional por par.

!!! analogy "Analogía cotidiana"
    Un primer asistente selecciona rápidamente 20 artículos del catálogo por tema. Un experto luego lee esos 20 con su pregunta real en mente y elige los cinco mejores partidos. El asistente se asemeja a un bi-codificador retriever y el experto a un cross-codificador reranger.

**Ejemplos de rerankers** Incluyen Cohere Rerank, BGE Reranker, Jina Rerank y Voyage Rerank.

Por ejemplo, un reclasificador podría elegir cinco fragmentos de 50 candidatos. No puede recuperar un pasaje relevante que falte de los 50 originales. Mide la calidad de los mejores resultados y añade latencia en consultas reales.

### Búsqueda híbrida {#41b-hybrid-search}

La búsqueda híbrida combina resultados vectoriales y léxicos. Por ejemplo, BM25 clasifica los documentos haciendo coincidir los términos, teniendo en cuenta las frecuencias de los términos y la longitud del documento. La igualdad de campo exacta es un control separado.

| Método de búsqueda | Dosis | Limitaciones |
| --- | --- | --- |
| **Semántica (incrustación)** | Sinónimos, paráfrasis y significados similares | Pueden faltar coincidencias exactas, términos raros y números de documento |
| **Léxico (BM25)** | Coincidencia de términos, nombres y códigos raros en el índice | Puede faltar parafrases. El analizador determina cómo se dividen los códigos en términos |
| **Híbrido** | Combina clasificaciones basadas en palabras y significado | Requiere una regla de combinación de clasificación. Medir el beneficio en solicitudes reales. |

**Ejemplo.** Encuentre el producto `ZX-81` en un catálogo que también contenga `ZX-18`. Para una búsqueda exacta, normalice ambos códigos de la misma manera y compare todo el campo. En la búsqueda de texto completo, el [analizador](https://www.elastic.co/docs/reference/text-analysis/analysis-standard-analyzer) puede dividir `ZX-81` en `zx` y `81`. Comparar la posición del producto correcto bajo búsqueda exacta, léxica y vectorial.

**En la práctica.** Medir el recuerdo del candidato antes de reordenación y la calidad de resultado superior después. Un reranker solo puede promover un pasaje que le fue dado.

---

## Contenido de una tarjeta de agente A2A {#a2a-reference}

**A2A (Agente2Agente)** Es un protocolo abierto para la comunicación entre agentes. Por ejemplo, el soporte podría pedirle a un agente de recolección que encuentre el período de espera de una orden. En A2A 1.0, un `Agent Card` describe capacidades y lista `supportedInterfaces`. Cada interfaz especifica su dirección, enlace de protocolo y versión. El cliente elige una interfaz compatible. Incluso cuando se verifica la firma de la tarjeta, el servicio debe autorizar por separado el acceso a la tarea de la tienda en particular. [Cambios en A2A 1.0](https://a2a-protocol.org/latest/whats-new-v1/)

Busque en `skills` las tareas que ofrece el agente. Para comprobar si hay respuestas de transmisión, vea si la tarjeta declara `capabilities.streaming = true`. [Campos de tarjeta de agente](https://a2a-protocol.org/latest/specification/)

!!! analogy "Analogía cotidiana"
    Un directorio muestra la dirección y los servicios de un contador de recolección, para que pueda encontrar la ventana correcta. Para recoger un paquete en particular, todavía necesita un código ID o de recogida.

## Qué campos examinar en una traza de OpenTelemetry {#otel-reference}

**Leer una traza de agente en OpenTelemetry.** Elija una solicitud de operador. Sigue el paso del agente, la llamada del modelo y la llamada de la herramienta dentro de ese seguimiento.

| Campo | Qué comprobar |
| --- | --- |
| `span_id` | ¿Qué llamada individual está inspeccionando? |
| `gen_ai.operation.name` | ¿Qué operación se realizó? Busca `chat` para un modelo de chat o `execute_tool` para una herramienta. |
| `gen_ai.usage.input_tokens` | Si está disponible, ¿el recuento coincide con el informe de uso del modelo? |

Registra la versión de convenciones utilizada por tu biblioteca. Inspeccione los datos exportados para confirmar que las llamadas están vinculadas y que las credenciales y los datos del cliente están ausentes. [Convenciones de OpenTelemetry GenAI](https://github.com/open-telemetry/semantic-conventions-genai/blob/main/docs/gen-ai/gen-ai-spans.md)

Abra el intervalo de búsqueda en el árbol de rastreo. Sus tiempos de inicio y fin dan su duración. Su referencia principal le lleva a la llamada que inició la búsqueda. Si solo ha exportado registros, encuentre el tramo en la misma traza cuyo `span_id` coincida con el ID principal del tramo de búsqueda. [Ejemplo de tramos de padres e hijos](https://opentelemetry.io/docs/concepts/signals/traces/#traces)

!!! analogy "Analogía cotidiana"
    La orden de trabajo de un mecánico enumera “diagnósticos, 10:00-10:20” y una entrada separada para “comprobación de batería, 10:03-10:08, parte de los diagnósticos”. La segunda entrada le dice cuánto tiempo tomó el control y a qué trabajo pertenecía. Su propio número de entrada le ayuda a encontrarlo en el registro.
