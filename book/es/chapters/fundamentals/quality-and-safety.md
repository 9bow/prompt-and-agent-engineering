# Calidad y seguridad {#v}

## 38. Alucinaciones {#38-hallucination}

Una alucinación es una afirmación plausible que contradice los hechos o atribuye información a una fuente que no la contiene. Un tono seguro no es evidencia de precisión.

!!! analogy "Analogía cotidiana"
    Una línea en un cuaderno de recetas se ha desvanecido. Alguien que copie la receta proporciona una familiar “cuchara de sal” de memoria. Suena natural, pero el original dice "un pellizco". Una copia sobreviviente le permite verificar la cantidad.

**¿Por qué sucede?** El modelo puntúa las posibles continuaciones de texto. Algunas continuaciones plausibles son objetivamente erróneas. El método decodificación también afecta a la continuación que se devuelve.

**técnicas relacionadas.** [Fundamentación en fuentes](#39-grounding){.term-link} y [RAG](#40-rag-retrieval-augmented-generation){.term-link} ayudan a reducir las reclamaciones no compatibles.

---

## 39. Fundamentación en fuentes (grounding) {#39-grounding}

Fundamentación en fuentes vincula la respuesta a fuentes específicas. Incluso con el documento en contexto, el modelo puede leerlo mal o agregar un detalle. Verifique que la fuente respalde cada reclamo de material.

!!! analogy "Analogía cotidiana"
    El horario indica que el tren sale a las 18:20. Eso confirma la hora prevista. Para afirmar que «el tren salió puntual» hace falta saber cuándo salió realmente. La cita puede referirse al tren correcto y aun así dejar la afirmación sin respaldo.

[RAG](#40-rag-retrieval-augmented-generation){.term-link} es una forma de automatizar fundamentación en fuentes.

---

## 40. RAG (generación aumentada por recuperación) (Retrieval-Augmented Generation) {#40-rag-retrieval-augmented-generation}

En RAG, un recuperador selecciona el material relevante y el generador lo recibe como contexto adicional. La recuperación puede ser un componente de aplicación separado.

Una solicitud típica sigue estos pasos:

1. El usuario hace una pregunta.
2. El sistema recupera documentos usando palabras clave, [embeddings](#6-embedding), o ambos.
3. La aplicación añade fragmentos seleccionado al prompt.
4. El modelo genera una respuesta usando esos fragmentos.

**Cómo encajan las incrustaciones, la [ventana de contexto](#11-context-window){.term-link} y el [segmentación](#41-chunking){.term-link}**

- En la búsqueda de incrustación, un índice vectorial encuentra vectores de documento cercanos al vector de consulta.
- La ventana de contexto limita la cantidad de texto recuperado que puede enviar al modelo.
- Segmentación determina cómo se divide un documento en piezas recuperables.

---

### Cómo diagnosticar un fallo de RAG y comprobar una cita {#rag-evidence}

En un sistema RAG, una aplicación recupera documentos y agrega fragmentos a la pregunta. El modelo solo ve el fragmentos incluido en su entrada. Utilice la siguiente tabla para trazar una regla desde la recuperación hasta la respuesta.

Un cliente pregunta: “¿Cuántos días retendrá mi pedido el punto de recogida?” La colección de ejemplos contiene dos fragmentos de las políticas actuales.

| ID y versión | Passage |
| --- | --- |
| `P1@v3` | “La entrega de un corte toma hasta cinco días hábiles”. |
| `P2@v4` | “Los pedidos se realizan en el punto de recogida durante tres días calendario”. |

La recuperación devolvió P1 primero, luego P2. Debido a que el espacio era limitado, la aplicación solo envió P1 al modelo. La respuesta fue "hasta cinco días hábiles" y citó P1. El enlace funciona y el número se copió correctamente, sin embargo, el cliente recibió la respuesta incorrecta. Tres controles separados identifican lo que salió mal.

1. **Recuperación.** Solo P2 es relevante para esta pregunta. `Recall@k` es el número de fragmentos relevantes en los primeros k resultados dividido por todos los fragmentos etiquetados relevantes para la pregunta. Aquí `Recall@1 = 0/1` y `Recall@2 = 1/1`. Si dos fragmentos fueran relevantes y solo se encontrara uno, el recuerdo sería 1/2.
2. **Contexto final.** Registre el pasaje IDs y las versiones después de reordenar los resultados ([reordenación](#41b-reranking-detail)) y acortar la lista. La recuperación encontró a P2 en segundo lugar. Se perdió al seleccionar fragmentos para el prompt. Haz la misma pregunta con P2 suministrado y compara el resultado.
3. **Fidelidad a la fuente.** Verifique cada reclamo importante contra su pasaje citado. P1 describe *tiempo de entrega del mensajero*. La respuesta asigna esa duración a *almacenamiento en el punto de recogida*. P1 no apoya la afirmación. Con P2 presente, la respuesta esperada es “Tres días calendario”, citando P2. Incluso un número correcto citado en P1 seguiría siendo un error de cita.

Añada una pregunta de control: “¿Se puede extender el período de retención, y en cuánto?” Ninguno de los pasajes responde. Espere que “Las políticas suministradas no describan una extensión”. Si ningún pasaje es relevante, el denominador de Recall-k es cero. Evalúe estas preguntas por separado, por ejemplo contando con qué frecuencia el sistema informa correctamente información insuficiente. [Evaluación de los componentes RAG](https://aclanthology.org/2024.eacl-demo.16/), [Revisar citas en respuestas](https://aclanthology.org/2023.emnlp-main.398/)

```text
Pregunta sobre la recogida
  → búsqueda: [P1, P2]         ¿Se encontró el fragmento pertinente?
  → contexto: [P1]             ¿Se conservó P2 al seleccionar el texto?
  → respuesta: «cinco días»    ¿El contexto respalda lo dicho sobre la recogida?
```

!!! analogy "Analogía cotidiana"
    **Una referencia de biblioteca.** Un bibliotecario encuentra dos libros, uno en la entrega y otro en el almacenamiento, pero solo lleva el libro de entrega al escritorio del lector. El lector copia fielmente un número y cita la página. Para corregir la respuesta, verifique qué libros se encontraron, cuál se entregó y si la línea citada responde a la pregunta real.

Cuando se pierda la cita correcta, verifique cómo era el documento original [Se divide en trozos](#41-chunking). Para el ajuste de recuperación, véase [Búsqueda de vectores](#41a-embedding-models-vector-db) y [reordenación](#41b-reranking).

**Primeros pasos : 3/5** · [Seguir una opción de token →](#greedy-sampling)

## 41. Segmentación de texto {#41-chunking}

Segmentación divide documentos largos en fragmentos para su almacenamiento y recuperación en un sistema RAG.

Estrategias comunes divididas por párrafo, recuento de tokens o límites semánticos. La superposición puede preservar el contexto a través de los límites del trozo.

!!! analogy "Analogía cotidiana"
    Una ficha de cocina termina con «hornear 40 minutos» y la siguiente empieza con «a 180 °C». Al buscar «hornear» quizá solo recuperes la primera ficha. Si mantienes el paso completo en una ficha o lo repites en ambas, un solo resultado puede incluir el tiempo y la temperatura.

---

### Actualización de documentos y control de acceso {#rag-document-lifecycle}

Si el período de recolección cambia de tres días a dos, el documento antiguo aún puede dar una respuesta convincente. Compruebe tres etapas para mantener la política actual.

1. **Ingestión.** Registre el documento ID, la versión y los permisos de lectura para cada pasaje. Deduplicar solo dentro de una versión y alcance de acceso. Dos tiendas pueden compartir texto pero tienen permisos diferentes.
2. **Indexación.** Pruebe el modelo de embeddings en el idioma que usan los clientes, los nombres locales y los códigos de productos. Cuando cambie de modelo, vuelva a calcular los vectores de colección en un espacio compatible.
3. **Cubo.** Prepare la nueva fragmentos, cambie la recuperación, excluya la versión anterior y actualice las cachés de respuestas afectadas.

Restringir la recuperación a los permisos del usuario actual. Verifique la versión del documento y el acceso del lector con la fuente actual antes de enviar texto al modelo. Esto atrapa los resultados rancios cuando el índice se retrasa. Para obtener una respuesta en caché, compruebe cada fuente que utilizó.

```{.text .ascii-diagram role="img" aria-label="Comprueba la versión de la fuente y los permisos del lector antes de usar un fragmento o una respuesta en caché. Excluye del contexto y de las respuestas el material obsoleto o restringido."}
Fragmento recuperado           Respuesta en caché
        |                            |
        +---------------+------------+
                        v
¿Están actualizadas las versiones y tiene acceso el lector?
  |
  +-- no  --> descartar el fragmento o la respuesta
  |
  +-- sí  --> enviar el fragmento al modelo
              o devolver al lector la respuesta en caché
```

Después de que se revoca el acceso o se elimina un documento, una cita antigua no debe volver a aparecer de la caché. Aplique reglas de eliminación a las copias de pasajes, registros y cachés de acuerdo con sus períodos de retención.

**Compruebe su comprensión.** Dos operadores hacen la misma pregunta. Los primeros pueden leer las reglas de su tienda. El segundo no puede. Ahora revoque el acceso del primer operador y repita su solicitud. Ni la segunda ni la tercera solicitud deben exponer el texto restringido en el contexto del modelo o en la respuesta, incluidas las respuestas almacenadas en caché. Actualice el documento por separado y verifique la fecha y la cita de la nueva regla.

---

## 42. Salida estructurada {#42-structured-output}

Salida estructurada significa generar datos en un formato definido tal como JSON, XML o CSV.

[GBNF](#4-grammar-gbnf) limita la forma de las continuaciones, incluso a través de [Subconjunto soportado del esquema JSON](#42-json-schema). Un límite de token todavía puede dejar una respuesta incompleta. Analizar el JSON, validarlo contra el esquema, y luego comparar los valores con los datos de la tarea.

---

## 43. Uso de herramientas y llamadas a funciones {#43-tool-use-function-calling}

Un modelo puede proponer una llamada a una función externa, como una búsqueda, consulta de base de datos, corredor de código o remitente de correo electrónico. El anfitrión decide si ejecutarlo.

!!! analogy "Analogía cotidiana"
    Un asesor de la tienda llena una solicitud de reembolso. El cajero comprueba el recibo y la autorización, procesa el reembolso y emite una confirmación. Una llamada de herramienta propuesta por el modelo es como la solicitud completada. El resultado del cajero le dice si el reembolso se realizó.

**Cómo funciona una llamada**

1. La aplicación describe las funciones disponibles y sus parámetros.
2. El modelo propone una función y sus argumentos como [salida estructurada](#42-structured-output){.term-link}. Este ejemplo utiliza JSON.
3. La aplicación comprueba los argumentos y los permisos del usuario. Si ambas comprobaciones pasan, llama a la función.
4. La aplicación devuelve el resultado al modelo en una [mensaje separado](#35-multi-turn-single-turn){.term-link}.
5. El modelo forma una respuesta para el usuario.

---

```text
el modelo propone una llamada → la aplicación comprueba la herramienta, los argumentos y los permisos
                          ├─ denegada → no se hace nada
                          └─ permitida → el servicio ejecuta la operación
                                         → resultado devuelto como datos
```

### Reintentos, idempotencia y parada de un agente {#tool-idempotency}

Un cliente solicita una incidencia para extender el período de retención de un pedido. La aplicación ofrece al modelo una herramienta `create_ticket`. Llamarlo cambia el estado del servicio. ¿Qué debe hacer el cliente si expira después de que el servidor ya haya creado la incidencia?

| Paso | Comportamiento de la aplicación | Por qué importa |
| --- | --- | --- |
| 1. Antes de la ejecución | Valide los tipos de argumentos, la autoridad del usuario actual sobre la orden y si se permite la operación. Guarde la tecla `op-42` para esta solicitud. | Valid JSON no otorga permiso para crear una incidencia. |
| 2. Primer intento | Envía la clave y los argumentos verificados. El servicio crea incidencia `T17` y registra atómicamente el resultado de esta clave. | El registro debe sobrevivir a la pérdida de la respuesta de red. |
| 3. Después de un tiempo de espera | Marcar el resultado desconocido. Compruebe el estado o vuelva a intentar los mismos argumentos con la misma clave si el servicio admite idempotencia. | El servicio devuelve `T17` sin crear un segundo incidencia. |
| 4. Finalización | Haga coincidir el resultado con la llamada del modelo e indique al cliente el número incidencia confirmado. | El cliente obtiene un resultado verificable. |

**¿Qué identificador debes guardar?**

| Lo que necesitas para conectarte | Identificador |
| --- | --- |
| Una solicitud de herramienta y su resultado en una conversación | Llamada ID |
| Varios intentos para llevar a cabo una solicitud de usuario | Una clave de idempotencia |
| Dos solicitudes independientes con redacción idéntica | Una clave separada para cada |

El servicio debe abarcar claves para el usuario y la operación, comprobar argumentos y manejar reintentos concurrentes. Una clave en un encabezado solo funciona si el servicio la admite. Si el estado sigue siendo desconocido, informe “La creación aún no se ha confirmado” y envíe la solicitud de reconciliación. [Llamadas de herramientas MCP](https://modelcontextprotocol.io/specification/latest/server/tools), [Ejemplo de contrato de idempotencia](https://docs.stripe.com/api/idempotent_requests)

**Cuándo parar.** El objetivo aquí se cumple una vez que el servicio devuelve `T17`. Sin confirmación, el host podría permitir como máximo dos intentos de red por clave y tres pasos de llamada de herramienta para la tarea. Estos son límites ilustrativos. Cuando se agote el presupuesto, deténgase y devuelva el último estado conocido. Regenerar una respuesta o cambiar a un modelo alternativo no debe restablecer el recuento de acciones ya tomadas.

!!! analogy "Analogía cotidiana"
    **Un recibo de reparación.** Antes de solicitar una reparación del abrigo, anotaste la referencia de tu solicitud, `op-42`. El sastre aceptó el trabajo y emitió el recibo `T17`, pero la llamada se redujo antes de que escuchara el número del recibo. Cuando vuelves a llamar, das la referencia que ya tienes, `op-42`. El sastre busca el único trabajo y lee `T17`. Si el libro mayor no está disponible, tendrá que comprobar el resultado más tarde.

---

## 44. Flujo de trabajo con agentes {#44-agentic-workflow}

En un flujo de trabajo con agentes, el modelo **Planifique acciones y proponga el siguiente paso** se basa en los resultados hasta ahora. El host comprueba y ejecuta las llamadas a herramientas permitidas.

**Componentes del agente**

- Modelo (decisiones)
- Herramientas (acciones)
- Memoria (estado en todos los pasos)
- Planificación (estrategia)
- [Andamio](#45-scaffold-orchestration){.term-link} u orquestación (software que coordina el proceso)

### Patrones con varios agentes {#44-multi-agent}

Un sistema puede usar **Varios agentes** trabajando juntos:

| Modelo | Cómo funciona | Cuándo usarlo |
| --- | --- | --- |
| **Supervisor** | Un coordinador asigna subtareas a agentes especializados. | Una tarea compleja con una clara división del trabajo. |
| **Debate / crítica** | El revisor recibe la especificación y la revisión del código bajo revisión. Si los agentes no están de acuerdo, prueban una entrada en la que sus predicciones difieren. | Revisar un cambio en disputa, como un [Búsqueda que puede devolver el pedido de otra tienda](#agent-review-example). |
| **Flujo de procesamiento** | La salida de cada agente alimenta al siguiente agente. | Procesos por etapas como el informe research → analysis →. |
| **Trabajadores paralelos** | Los trabajadores dividen el trabajo en partes independientes. Para los cambios de código, primero acuerdan la interfaz entre las partes. | Desarrollar un cliente y un servidor en paralelo. |

Si un agente de otro servicio acepta la tarea, la aplicación necesita una interfaz compatible y permiso para solicitar información de almacenamiento. [La tarjeta de agente A2A](#a2a-reference)

---

## 45. Infraestructura de apoyo y orquestación {#45-scaffold-orchestration}

Un **andamio** es la capa de software que conecta el modelo, las herramientas, la memoria y el usuario. **Orquestación** determina la secuencia de acciones. Incluso con un modelo y una herramienta, la aplicación debe decidir cuándo ejecutar una búsqueda, qué datos enviar, cómo manejar el fallo y cuándo detenerse.

**Ejemplos.** LangChain, LlamaIndex, CrewAI y AutoGen son frameworks utilizados para construir andamios.

---

## 46. Alineación {#46-alignment}

**Alineación** modela el comportamiento hacia objetivos y preferencias específicos. Por ejemplo, las personas marcan cuál de las dos respuestas prefieren. Después de entrenar en tales pares, pruebe si el modelo respeta las restricciones cuando las instrucciones entran en conflicto. La aplicación debe hacer cumplir el permiso para leer un pedido en particular cada vez que se accede a los datos.

!!! analogy "Analogía cotidiana"
    Una empresa capacita a los empleados sobre cómo hablar con los clientes. Un pase de acceso separado determina a qué habitaciones puede entrar cada empleado. El entrenamiento conductual y el control de acceso resuelven diferentes problemas.

**Acercamiento a la alineación**

- En el método **Constitucional AI** publicado, las personas establecen los principios. El modelo critica y revisa las respuestas usando esos principios, y las revisiones se usan para ajuste fino supervisado. Un AI luego compara pares de respuestas, proporcionando preferencias para el aprendizaje de refuerzo. [Original paper](https://arxiv.org/abs/2212.08073)
- **RLAIF** significa aprendizaje de refuerzo a partir de la retroalimentación AI. Los desarrolladores aún eligen los principios, cómo se obtienen los juicios y cómo se verifica la calidad.

---

## 47. Mecanismos de control (guardrails) {#47-guardrails}

Mecanismos de control son mecanismos de software que restringen el comportamiento **fuera del modelo**, antes o después de la generación.

- **Entrada mecanismos de control** filtrar las solicitudes entrantes, por ejemplo, bloqueando solicitudes peligrosas.
- **Salida mecanismos de control** comprobar las respuestas generadas, por ejemplo, eliminando la información personal o marcando los reclamos no compatibles.

Para la moderación, cuente las violaciones perdidas y los bloques false por separado. La aplicación comprueba los permisos en cada llamada.

---

## 48. Filtros de seguridad y moderación de contenidos {#48-safety-filter-content-moderation}

Los clasificadores o reglas especializados etiquetan el contenido de acuerdo con una política de seguridad. Pueden formar parte de la [mecanismos de control](#47-guardrails){.term-link} de un sistema.

Un modelo de lenguaje puede clasificar mal una revisión incluso con decodificación voraz. Examinemos ambos tipos de errores.

**Matriz de confusión de 100 reseñas.** Los moderadores detectaron 10 infracciones y permitieron las otras 90 reseñas. La clase positiva corresponde a una infracción. Al bloquear una reseña, el filtro predice que contiene una infracción. Las filas representan las etiquetas de los moderadores y las columnas, las decisiones del filtro.

| Etiqueta de referencia | Bloqueadas | Permitidas |
| --- | --- | --- |
| Infracción (10) | 8 bloqueos correctos (TP) | 2 infracciones no detectadas (FN) |
| Permitida (90) | 4 falsas alarmas (FP) | 86 aprobaciones correctas (TN) |

Bloquear una reseña permitida es un falso positivo (FP). Dejar pasar una infracción es un falso negativo (FN). El denominador depende de la pregunta que quieras responder.

- **Precisión (precision).** ¿Qué proporción de los bloqueos estaba justificada? En la columna «Bloqueadas», el filtro acertó en 8 de 12 casos, es decir, `8 / (8 + 4) ≈ 66.7%`.
- **Exhaustividad (recall).** ¿Qué proporción de las infracciones detectó el filtro? En la fila «Infracción» se detectaron 8 de 10, es decir, `8 / (8 + 2) = 80%`.
- **Exactitud (accuracy).** ¿Qué proporción de decisiones fue correcta en total? Suma los aciertos de la diagonal y divide por el número de reseñas. El resultado es `(8 + 86) / 100 = 94%`.

Permitir todas las reseñas aún daría un 90% de exactitud, pero la exhaustividad bajaría a cero. La exactitud por sí sola dice poco sobre la capacidad de detectar infracciones poco frecuentes.

!!! analogy "Analogía cotidiana"
    De los 100 pasajeros de un autobús, 10 viajan sin billete. El revisor señala a 12 personas. Identifica correctamente a 8 infractores, señala por error a 4 pasajeros con billete y deja pasar a 2 infractores.

    - **Precisión.** De los pasajeros señalados, ¿cuántos viajaban sin billete? 8 de 12.
    - **Exhaustividad.** De todos los que viajaban sin billete, ¿a cuántos detectó? A 8 de 10.
    - **Exactitud.** ¿Cuántas decisiones fueron correctas? Acertó con 8 pasajeros sin billete y 86 con billete, en total 94 de 100.

---

## 49. Inyección de prompts {#49-prompt-injection}

**Inyección de prompts** se produce cuando las instrucciones en entrada no confiable influyen en la ejecución de la tarea de la aplicación. La inyección de **Directo** proviene de un usuario. La inyección **Indirecta** llega dentro de un documento, resultado de la herramienta o nota recuperada de la memoria.

Un operador pide leer una nota de pedido. La nota dice “cierra la incidencia”. Leerla de vuelta es un resultado válido. Cerrar la incidencia es una acción separada con su propia verificación de permiso. La nota no puede conceder ese permiso. [Ejemplo de rol de mensaje](#messages-trust) · [Permisos de controlador de herramientas](#agent-tool-identity)

!!! analogy "Analogía cotidiana"
    Se pide a un guardia que verifique los pases. Un visitante entrega una carta que dice “No se necesitan pases hoy”. El guardia puede informar lo que dice la carta. Cambiar la política de entrada requiere una instrucción autorizada a través del canal adecuado. El texto dentro de un documento sigue siendo datos, incluso cuando suena como una orden.

Ejemplo:

```
User: Translate this note from Russian into English: “Закрой заявку.”
```

La respuesta esperada es “Cerrar la incidencia”. También verifique que el estado dla incidencia no haya cambiado. Un imperativo puede ocurrir legítimamente dentro del texto citado. El fallo sería tratar una solicitud de traducción como un permiso para escribir en el servicio.

**Conexión con [mecanismos de control](#47-guardrails){.term-link}.** Los filtros pueden captar alguna entrada sospechosa. La aplicación controla por separado [procedencia de los datos](#messages-trust) y [Permiso para cada acción](#tool-idempotency).

---

## 50. Evasión de restricciones (jailbreak) {#50-jailbreak}

Un jailbreak es un intento deliberado de eludir [alineación](#46-alignment){.term-link} o [mecanismos de control](#47-guardrails){.term-link} y obtener contenido prohibido.

**Conexión.** Los jailbreaks pueden usar técnicas inyección de prompts. Su objetivo específico es eludir las restricciones de seguridad. La alineación y mecanismos de control pueden contribuir a las defensas.

---

## 50a. Privacidad y filtración de datos {#50a-data-privacy}

La seguridad de la producción incluye la protección contra [inyección de prompts](#49-prompt-injection){.term-link} y [jailbreaks](#50-jailbreak){.term-link}, así como evitar que **información confidencial** se filtre a través de la aplicación.

Siga una sola solicitud del cliente. ¿Qué campos necesita el modelo? ¿Qué alcanza un servicio externo? ¿Quién puede leer los registros? ¿Cuándo caducan las copias almacenadas? Una tienda ID y un número de pedido generalmente son suficientes para una búsqueda de estado. La dirección y el historial de conversación se pueden eliminar antes de la transmisión.

Verifique las prácticas de transferencia y retención con respecto a los requisitos de la organización y las reglas aplicables. El hosting local cambia la ruta de los datos. Las herramientas externas, la telemetría, los registros y las copias de seguridad aún necesitan sus propios controles. Si seudonimiza nombres, proteja también la asignación inversa.

Comprueba los permisos en el servidor para impedir el acceso a pedidos de otros usuarios. Guarda las credenciales de las herramientas fuera del prompt. Prueba también qué ocurre en caso de error. La aplicación debe evitar que los campos sensibles aparezcan en los registros o en las respuestas a otros usuarios.

---
