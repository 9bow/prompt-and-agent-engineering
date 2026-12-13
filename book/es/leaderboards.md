<details markdown="1" open>
<summary>Elegir un modelo</summary>

- [Artificial Analysis · Models][artificial-analysis-models] — Compare la calidad del modelo, el precio y la velocidad con los candidatos seleccionados para sus propias pruebas.
- [Text Arena][text-arena] — Ver cuál de las dos respuestas anónimas prefiere la gente. Compruebe el recuento de votos y los intervalos de incertidumbre.
- [Stanford HELM Capabilities][stanford-helm-capabilities] — Compara los puntajes por escenario e inspecciona el prompts individual para ver qué le valió a un modelo su puntaje.
- [LiveBench][livebench] — Compare modelos en entregables como correcciones de errores e informes de investigación. Coincide con la versión prueba de referencia al comparar las puntuaciones.
- [Epoch Capabilities Index][epoch-capabilities-index] — Realice un seguimiento de las capacidades del modelo en múltiples pruebas de referencia y vea la incertidumbre en torno a las puntuaciones cercanas.
- [Vals Index][vals-index] — Compare la precisión, el costo y la duración de las tareas profesionales, luego inspeccione el pruebas de referencia individual detrás del índice.

</details>

<details markdown="1">
<summary>Codificación y trabajo de repositorio</summary>

- [Artificial Analysis · Coding Agents][artificial-analysis-coding-agents] — Vea cómo funciona el mismo modelo en diferentes agente de programación entornos de trabajo y compare el costo por tarea.
- [SWE-bench][swe-bench] — Ver la proporción de problemas reales de repositorio resueltos. Seleccione Bash Solo para comparar modelos en el mismo entorno de agente.
- [SWE-Bench Pro][swe-bench-pro] — Compare los resultados de un conjunto público actualizado de tareas de repositorio bajo un protocolo de evaluación fijo.
- [SWE-bench-Live][swe-bench-live] — Inspeccionar correcciones en las tareas recopiladas de GitHub. Compruebe en qué división se evaluó cada agente.
- [Terminal-Bench][terminal-bench] — Compare los pares modelo-agente en las tareas de terminal verificadas, incluyendo la tasa de finalización y el costo.
- [LiveCodeBench][livecodebench] — Compare el primer intento de éxito en problemas de programación, desglosado por dificultad.
- [Aider Polyglot][aider-polyglot] — Vea cómo los modelos editan código a través de Aider en ejercicios en seis idiomas, incluidos Python, Go y Rust.
- [WebDev Arena][webdev-arena] — Vea cuál de las dos interfaces web generadas prefieren los usuarios.

</details>

<details markdown="1">
<summary>Agentes y herramientas</summary>

- [Berkeley Function Calling Leaderboard][berkeley-function-calling-leaderboard] — ¿El modelo llama a la función correcta con los argumentos correctos? Inspeccione las puntuaciones de un solo giro y de varios giros por separado.
- [MCP Atlas][mcp-atlas] — Vea cómo un modelo selecciona y combina herramientas expuestas por servidores MCP para completar una tarea.
- [τ-bench][tau-bench] — ¿Puede un agente de soporte aclarar una solicitud del cliente, usar la API correcta y seguir la política de servicio?
- [OSWorld][osworld] — Compara los agentes que realizan tareas a través de un escritorio y sus aplicaciones.
- [WebArena][webarena] — Compare los agentes del navegador en tareas reproducibles del sitio web, como flujos de trabajo de compras.
- [METR · Time Horizons][metr-time-horizons] — Compare las longitudes de tarea en las que se estima que un agente sucede a 50% o 80% del tiempo. La duración de la tarea se mide en tiempo de trabajo humano.

</details>

<details markdown="1">
<summary>Instrucciones, contexto y recuperación de documentos</summary>

- [MultiChallenge][multichallenge] — ¿Conserva un modelo una instrucción temprana a medida que el usuario agrega detalles en turnos posteriores?
- [JSONSchemaBench][jsonschemabench] — Compare qué tan bien los modelos producen JSON compatible con el esquema por sí mismos, sin decodificación restringido.
- [LongBench v2][longbench-v2] — Vea qué modelos pueden responder preguntas sobre documentos largos o combinar pruebas en todas las fuentes.
- [MTEB · Embedding Leaderboard][mteb-embedding-leaderboard] — Elija un modelo de embeddings para la búsqueda en la base de conocimiento. Comience con su idioma y las tareas de recuperación.
- [FACTS Grounding][facts-grounding] — Vea qué tan bien las afirmaciones en la respuesta de formulario largo de un modelo están respaldadas por el documento suministrado.
- [AA-Omniscience][aa-omniscience] — Compare las respuestas correctas, las admisiones de incertidumbre y las respuestas incorrectas a las preguntas de conocimiento.
- [DeepResearch Bench][deepresearch-bench] — Compare la calidad de los informes de investigación y la exactitud de las citas que respaldan sus conclusiones.

</details>

<details markdown="1">
<summary>Modelos para tareas en ruso</summary>

- [MERA Text][mera-text] — Compare modelos sobre tareas en ruso, con resultados separados para el razonamiento y la familiaridad con el contexto cultural local.
- [LLM Arena RU][llm-arena-ru] — Vea qué respuestas en ruso prefieren los votantes en comparaciones ciegas y cuántos votos recibió cada modelo.
- [MERA Code][mera-code] — Compare la generación de código, las pruebas unitarias y los comentarios de revisión en ruso sobre los cambios de código.

</details>

<details markdown="1">
<summary>Coste, velocidad y uso</summary>

- [Artificial Analysis · API Providers][artificial-analysis-api-providers] — Diferentes proveedores pueden servir el mismo modelo. Compare sus precios y la latencia antes de que comience la respuesta.
- [MLPerf Inference · Datacenter][mlperf-inference-datacenter] — Comparar el servidor rendimiento y la latencia bajo una carga de trabajo especificada. Coincidir con el modelo y el escenario de prueba.
- [OpenRouter Rankings][openrouter-rankings] — Explore la popularidad del modelo por el número de tokens procesados a través de OpenRouter. El ranking mide el uso en esta plataforma.

</details>

<details markdown="1">
<summary>SQL, visión y otras tareas</summary>

- [BIRD · Text-to-SQL][bird-text-to-sql] — Compare los sistemas que traducen una solicitud en lenguaje natural a SQL. La precisión de ejecución comprueba el resultado de la consulta.
- [Spider 2.0][spider-2-0] — Vea cómo los agentes manejan flujos de trabajo analíticos que requieren navegar por un esquema grande y trabajar con un dialecto SQL específico.
- [Vision Arena][vision-arena] — Compare las preferencias del usuario para las respuestas del modelo a las preguntas sobre las imágenes.
- [ARC Prize][arc-prize] — Vea cómo los sistemas infieren patrones y se adaptan a tareas desconocidas. Seleccione la misma versión ARC-AGI al comparar los resultados.
- [Hugging Face · Find a Leaderboard][hugging-face-find-a-leaderboard] — Encuentre clasificaciones más especializadas para lenguaje, código, visión o audio en el directorio de la comunidad Hugging Face.

</details>
