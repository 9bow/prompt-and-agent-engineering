# Apéndice. Mapa de conceptos {#vi}

Elige un término o una tarea para ir a la sección correspondiente.

!!! map-legend ""
    - **Arquitectura**{.cat-arch}
    - **Entrenamiento**{.cat-train}
    - **Ingeniería de prompts**{.cat-prompt}
    - **Generación**{.cat-gen}
    - **Calidad y seguridad**{.cat-quality}
    - **RAG y datos**{.cat-rag}
    - **Capacidades de los modelos actuales**{.cat-modern}
    - **Prácticas en producción**{.cat-prod}

!!! concept-group cat-arch "Arquitectura del modelo"
    - [1. Transformer](#1-transformer)
    - [2. Token y subpalabra](#2-token-subword)
    - [3. Tokenizador y tokenización](#3-tokenizer-tokenization)
    - [4. BPE (codificación por pares de bytes)](#4-bpe-byte-pair-encoding)
    - [5. Tokens BOS, EOS y PAD](#5-bos-eos-pad-tokens)
    - [6. Embedding (representación vectorial)](#6-embedding)
    - [7. Codificación posicional](#7-positional-encoding)
    - [8. Atención y autoatención](#8-attention-self-attention)
    - [9. Atención multicabeza](#9-multi-head-attention)
    - [10. Caché KV](#10-kv-cache)
    - [11. Ventana de contexto](#11-context-window)
    - [12. Perplejidad](#12-perplexity)
    - [Logits](#logits)

!!! concept-group cat-gen "Generación e inferencia"
    - [13. Inferencia](#13-inference)
    - [14. Fases de prefill y decodificación](#14-prefill-decode-phases)
    - [15. Latencia y tiempo hasta el primer token (TTFT)](#15-latency-ttft-time-to-first-token)
    - [16. Rendimiento en tokens por segundo](#16-throughput-tokenssec)
    - [17. Tamaño de lote y procesamiento continuo por lotes](#17-batch-size-continuous-batching)
    - [18. Decodificación especulativa](#18-speculative-decoding)
    - [19. Búsqueda en haz (beam search) (beams)](#19-beam-search)
    - [20. Probabilidad y logaritmo de la probabilidad de un token (log-probability)](#20-token-probability-log-probability)
    - [Cómo elegir el siguiente token](#sampling)

!!! concept-group cat-train "Entrenamiento y adaptación"
    - [Aprender a predecir el siguiente token (pérdida, loss)](#pretraining-next-token)
    - [21. Ajuste y seguimiento de instrucciones](#21-instruction-tuning-instruction-following)
    - [22. RLHF, DPO y PPO](#22-rlhf-dpo-ppo)
    - [23. Ajuste fino, LoRA y QLoRA](#23-fine-tuning-lora-qlora)
    - [24. Cuantización (GGUF, GPTQ, AWQ, EXL2)](#24-quantization-gguf-gptq-awq-exl2)
    - [25. Destilación](#25-distillation)
    - [26. Mezcla de expertos (MoE)](#26-mixture-of-experts-moe)
    - [27. Olvido catastrófico](#27-catastrophic-forgetting)
    - [28. Sobreajuste y subajuste](#28-overfitting-underfitting)
    - [29. Pruebas de referencia como MMLU, HumanEval y GSM8K (saturación, benchmark saturation)](#29-benchmark-mmlu-humaneval-gsm8k)
    - [29a. Cómo influyen los datos de entrenamiento en el modelo](#29a-training-data)

!!! concept-group cat-prompt "Ingeniería de prompts en la práctica"
    - [De una petición a una tarea verificable](#task-acceptance)
    - [Roles de los mensajes y límites de confianza](#messages-trust)
    - [30. Plantillas de prompts y de chat](#30-prompt-template-chat-template)
    - [31. Prompt de sistema](#31-system-prompt)
    - [32. Pocos ejemplos, ninguno o uno (few-shot, zero-shot, one-shot)](#32-few-shot-zero-shot-one-shot)
    - [33. Aprendizaje en contexto (ICL)](#33-in-context-learning-icl)
    - [34. Cadena de pensamiento (CoT)](#34-chain-of-thought-cot)
    - [34a. Otras técnicas de prompting](#34a-advanced-prompting)
    - [35. Conversaciones de uno o varios turnos](#35-multi-turn-single-turn)
    - [35a. Gestión del contexto en conversaciones largas](#35a-context-management)
    - [36. Límites de tokens y de frecuencia de solicitudes](#36-token-limit-rate-limit)
    - [37. Caché de prompts](#37-prompt-caching)

!!! concept-group cat-quality "Calidad y seguridad"
    - [38. Alucinaciones](#38-hallucination)
    - [39. Fundamentación en fuentes (grounding)](#39-grounding)
    - [42. Salida estructurada](#42-structured-output)
    - [Reintentos, idempotencia y parada de un agente](#tool-idempotency)
    - [43. Uso de herramientas y llamadas a funciones](#43-tool-use-function-calling)
    - [44. Flujo de trabajo con agentes](#44-agentic-workflow)
    - [45. Infraestructura de apoyo y orquestación](#45-scaffold-orchestration)
    - [46. Alineación](#46-alignment)
    - [47. Mecanismos de control (guardrails)](#47-guardrails)
    - [48. Filtros de seguridad y moderación de contenidos](#48-safety-filter-content-moderation)
    - [49. Inyección de prompts](#49-prompt-injection)
    - [50. Evasión de restricciones (jailbreak)](#50-jailbreak)
    - [50a. Privacidad y filtración de datos](#50a-data-privacy)

!!! concept-group cat-rag "RAG y datos"
    - [Cómo diagnosticar un fallo de RAG y comprobar una cita](#rag-evidence)
    - [40. RAG (generación aumentada por recuperación) (Retrieval-Augmented Generation)](#40-rag-retrieval-augmented-generation)
    - [41. Segmentación de texto](#41-chunking)
    - [41a. Modelos de embeddings y bases de datos vectoriales](#41a-embedding-models-vector-db)
    - [Reordenación y búsqueda híbrida](#41b-reranking)
    - [Actualización de documentos y control de acceso](#rag-document-lifecycle)
    - [11. Ventana de contexto](#11-context-window)
    - [54. Lost in the Middle](#54-lost-in-middle)

!!! concept-group cat-modern "Capacidades de los modelos actuales"
    - [51. Modelos y tokens de razonamiento](#51-reasoning-models)
    - [52. Modelos multimodales](#52-multimodal)
    - [60. MCP (Model Context Protocol)](#60-mcp)

!!! concept-group cat-prod "Prácticas en producción"
    - [Cómo evaluar la propia evaluación](#eval-verifier-quality)
    - [Datos reservados y comparación pareada de prompts](#eval-paired-holdout)
    - [Calibración de la confianza y derivación a una persona](#calibration-abstention)
    - [Observabilidad después del lanzamiento](#observability-trace)
    - [53. Evaluación (evals)](#53-evals)
    - [55. Encadenamiento de prompts y descomposición de tareas](#55-prompt-chaining)
    - [56. Coste de los tokens](#56-token-economics)
    - [57. Cómo elegir un modelo para cada tarea](#57-model-selection)
    - [58. Versionado y ciclo de vida de los prompts](#58-prompt-versioning)
    - [59. Gestión de errores y estrategias alternativas](#59-error-handling)
    - [Despliegue de cambios y criterios para revertirlos](#production-rollout)

!!! concept-group cat-prod "Desarrollo de software con agentes"
    - [Cómo trabaja un agente en un repositorio](#agent-loop)
    - [Cuando el agente sigue editando y el fallo persiste](#agent-debug-hypotheses)
    - [Por dónde empezar una tarea](#agent-methods)
    - [Desarrollo guiado por especificaciones](#agent-spec)
    - [Cuándo pedir un plan antes de modificar el código](#agent-research-plan)
    - [Presupuesto de tokens y espacio de contexto](#agent-context)
    - [Cuándo convertir una comprobación en una habilidad](#agent-skills)
    - [Qué verificar antes de actualizar una habilidad](#agent-skill-provenance)
    - [Qué necesita el agente en su directorio de trabajo](#agent-harness)
    - [Cómo convertir una comprobación manual en una prueba](#agent-script-workshop)
    - [De los scripts temporales del agente al harness del proyecto](#agent-harness-growth)
    - [Harness de API, harness de UI y otras formas de probar una aplicación](#agent-harness-interfaces)
    - [Cómo saber si el harness ahorra tokens](#agent-harness-cost)
    - [¿Ha servido cambiar las instrucciones o la habilidad?](#agent-workflow-eval)
    - [Dónde colocar AGENTS.md y qué escribir en él](#agent-repo-instructions)
    - [Estructura del proyecto y registros del trabajo del agente](#agent-project-records)
    - [Cuándo empezar el siguiente incremento y cuándo detenerse](#agent-entropy-routine)
    - [Cómo verificar que el código está en desuso antes de borrarlo](#agent-dead-code)
    - [¿Qué acciones puede ejecutar el agente?](#agent-action-permissions)
    - [Cómo decide el servicio qué pedidos se pueden consultar](#agent-tool-identity)
    - [Comparación de dos herramientas de búsqueda de pedidos](#agent-tool-evals)
    - [Cómo retomar el trabajo si el agente deja de estar disponible](#agent-execution)
    - [Un registro en Markdown por sesión](#agent-work-journal)
    - [Cómo retomar el trabajo](#agent-resume-journal)
    - [Cómo entregar un cambio en varias sesiones](#agent-multi-session)
    - [Cuando la ejecución se interrumpe antes de recibir la respuesta](#agent-recovery)
    - [Cómo verificar un cambio desde el punto de vista del usuario](#agent-acceptance)
    - [Cómo poner a prueba las propias comprobaciones de aceptación](#agent-independent-verification)
    - [Cómo controlar la entropía del código](#agent-code-entropy)
    - [Revisión independiente basada en riesgos](#agent-cross-review)
    - [Delegar una pregunta de investigación en un subagente](#agent-delegate-research)

Retoma el ejemplo práctico en la [conclusión del libro](#book-conclusion).

---
