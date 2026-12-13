# Cómo usar este libro {#-}

**Primeros pasos para ingenieros sin experiencia en aprendizaje automático.** Empieza con cinco ejemplos breves. Basta con saber leer tablas y JSON. Todos los datos están aquí. Antes de leer cada explicación, intenta predecir el resultado.

1. [Clasifica cuatro reseñas](#task-acceptance). ¿Qué parte del texto expresa la opinión del autor sobre el producto?
2. [Compara dos prompts en 100 casos](#eval-paired-holdout). ¿Cuántos errores corrigió la nueva versión y cuántos introdujo?
3. [Encuentra el fragmento perdido P2](#rag-evidence). ¿Cómo puede una cita exacta llevar a una respuesta incorrecta?
4. [Sigue la selección de un token](#greedy-sampling). ¿Puede ganar el segundo candidato?
5. [Examina un objeto JSON incompleto](#11-temperature00-top_k1-grammar). ¿Por qué un prefijo válido no garantiza que la respuesta esté completa?

El **curso básico** reúne los capítulos esenciales para una primera lectura. Después de los cinco ejemplos, empieza por [el funcionamiento de un modelo](#i). Cuando llegues a un capítulo opcional, pulsa «Continuar el curso básico» para saltar al siguiente capítulo obligatorio. Deja los capítulos de **ampliación** para una segunda lectura y usa los de **consulta** cuando los necesites. La barra de progreso indica cuántos temas has completado en todo el libro y en el curso básico.

**Tiempo estimado.** Reserva de 9 a 17 horas para el curso básico con las pruebas de conocimientos, o de 13 a 24 horas para el libro entero, incluidos los capítulos de ampliación y consulta. Añade de 4 a 8 horas para ejecutar los ejemplos. Son estimaciones por idioma basadas en el volumen de material. La configuración del entorno y la descarga de modelos pueden llevar más tiempo.

**Si ya tienes una tarea en mente**, elige una de estas rutas.

| Qué quieres hacer | Ruta de lectura |
| --- | --- |
| Asignar una tarea al modelo y comprobar su respuesta | [Define el criterio de éxito](#task-acceptance), [comprueba qué cabe en el contexto](#11-context-window) y [compara dos prompts con los mismos datos](#eval-paired-holdout). Para respuestas basadas en documentos, [verifica la cita](#rag-evidence). |
| Controlar la generación | Estudia la [selección de tokens](#greedy-sampling), la [temperatura](#21-temperature) y las [condiciones de parada](#6). Usa JSON para [comprobar qué garantiza una gramática](#11-temperature00-top_k1-grammar). |
| Elegir cómo formular un prompt | Decide [si necesitas un modelo](#1-llm), [compara distintos órdenes de los bloques](#2) y prueba la [plantilla](#11_1) y la [lista de verificación](#14-). |
| Preparar un proyecto para el desarrollo con agentes | Revisa la [estructura del proyecto](#agent-project-records). Documenta las [reglas en `AGENTS.md`](#agent-repo-instructions) y la [ruta de lectura para una nueva sesión](#agent-session-warmup). |
| Crear y verificar el entorno de trabajo del agente (harness) | Prepara [datos y comandos](#agent-harness), [limita los permisos](#agent-action-permissions) y [repite la comprobación en otra sesión](#agent-harness-levels). |
| Convertir los scripts del agente en un harness reutilizable | [Extrae operaciones comunes](#agent-harness-growth), [combina las pruebas de API e interfaz de usuario](#agent-harness-interfaces) y [mide el ahorro de tokens](#agent-harness-cost). |
| Pedir al agente que corrija un error | [Reproduce el fallo de A-17](#agent-first-observation), [documenta los requisitos](#agent-spec-example) y [automatiza la comprobación](#agent-script-parity). |
| Entregar una funcionalidad por etapas | [Elige un escenario](#agent-feature-milestones), [comprueba qué ve el usuario](#agent-order-criteria) y decide [si conviene iniciar el siguiente incremento](#agent-entropy-routine). |
| Estabilizar un cambio y preservar la arquitectura | [Busca reglas duplicadas](#agent-entropy-signals), [comprueba los límites entre módulos](#agent-review-example) y [resuelve las discrepancias](#agent-entropy-refactor). |
| Comprobar si las pruebas detectan un defecto | [Introduce un fallo conocido en una copia](#agent-independent-verification), [añade la prueba que falta](#agent-regression-suite) y [verifica la independencia de los resultados esperados](#agent-verifier-audit). |
| Organizar una revisión independiente | [Entrega la misma revisión del código a todos](#agent-review-input), [reparte los riesgos que hay que investigar](#agent-review-example) y [verifica las correcciones antes de integrar los cambios](#agent-review-decision). |
| Retomar el trabajo en otra sesión | [Guarda un registro de trabajo](#agent-work-journal), [reproduce el último resultado](#agent-resume-journal) y [vuelve al plan de desarrollo](#agent-next-milestone). |

Si encuentras un término desconocido, abre el [mapa de conceptos](#vi). Cada término enlaza con la sección que lo explica. Para buscar un parámetro de generación concreto, consulta la [referencia de decodificación](#appendix-a).

Para empezar a programar, crea una carpeta vacía y resuelve el ejercicio del [pedido A-17](#agent-development) con Python 3. En el [experimento sobre el orden de los bloques del prompt](#prompt-order-reproduction) puedes preparar las entradas antes de iniciar el servidor local del modelo.

Expresiones como «el modelo sabe» o «el modelo elige» describen el comportamiento observable ante una entrada concreta. Los experimentos conservan las instrucciones originales porque traducir un prompt cambia el experimento. Si tu aplicación funciona en español, repite la comparación con instrucciones en español y los mismos registros.
