<details markdown="1" open>
<summary>Cómo elegir un modelo</summary>

- [Artificial Analysis · Models][artificial-analysis-models] - Compara calidad, coste y velocidad para decidir qué modelos probar con tus propios datos.
- [Text Arena][text-arena] - ¿Qué respuestas prefiere la gente al comparar dos modelos sin saber cuál es cuál? Fíjate en el número de votos y en los intervalos de las puntuaciones.
- [Stanford HELM Capabilities][stanford-helm-capabilities] - Compara los resultados por escenario. Abre cada prompt para ver qué puntuación obtuvo el modelo en ese caso.
- [LiveBench][livebench] - Compara los resultados de tareas prácticas, como corregir un programa o preparar un informe. Comprueba qué versión del conjunto de tareas se utilizó.
- [Epoch Capabilities Index][epoch-capabilities-index] - Observa cómo varía el rendimiento global en varias pruebas y con qué precisión se pueden distinguir dos resultados cercanos.
- [Vals Index][vals-index] - Compara la exactitud, el coste y el tiempo que requiere cada tarea profesional. Puedes consultar los resultados por categoría.

</details>

<details markdown="1" open>
<summary>Programación y trabajo en repositorios</summary>

- [Artificial Analysis · Coding Agents][artificial-analysis-coding-agents] - Compara cómo resuelve un mismo modelo las tareas con distintos clientes de agentes. La tabla desglosa el coste por tarea.
- [SWE-bench][swe-bench] - ¿Qué porcentaje de las tareas de repositorios reales se completó? Abre Bash Only para comparar los modelos en las mismas condiciones.
- [SWE-Bench Pro V2][swe-bench-pro] - Compara los resultados en el conjunto público actualizado de tareas de repositorios, evaluadas con un protocolo común. Antes de compararlos con cifras anteriores, comprueba la versión del conjunto.
- [SWE-bench-Live][swe-bench-live] - Examina cómo se resolvieron las incidencias recopiladas en GitHub. Comprueba qué muestra de tareas recibió cada agente.
- [Terminal-Bench][terminal-bench] - ¿Qué combinación de modelo y agente consigue un resultado verificable en la terminal? ¿Cuánto cuesta?
- [LiveCodeBench][livecodebench] - Compara los problemas de programación resueltos al primer intento, separados por nivel de dificultad.
- [Aider Polyglot][aider-polyglot] - Observa cómo editan código los modelos con Aider en ejercicios de seis lenguajes, entre ellos Python, Go y Rust.
- [WebDev Arena][webdev-arena] - Averigua cuál de dos interfaces web generadas prefieren los usuarios.

</details>

<details markdown="1" open>
<summary>Agentes y herramientas</summary>

- [Berkeley Function Calling Leaderboard][berkeley-function-calling-leaderboard] - ¿El modelo elige la función adecuada y le pasa los argumentos correctos? Las puntuaciones distinguen entre llamadas aisladas y conversaciones de varios pasos.
- [MCP Atlas][mcp-atlas] - Comprueba cómo elige y combina el modelo las herramientas que ofrecen distintos servidores MCP.
- [τ-bench][tau-bench] - ¿Puede el agente de soporte aclarar la petición del cliente, llamar a la API adecuada y cumplir las normas del servicio?
- [OSWorld][osworld] - Compara agentes que trabajan con aplicaciones a través de la interfaz gráfica del escritorio.
- [WebArena][webarena] - Compara las acciones de los agentes en tareas que puedes reproducir en un navegador, por ejemplo, en una tienda en línea.
- [METR · Time Horizons][metr-time-horizons] - Archivo de mediciones. ¿Qué duración tienen las tareas que un agente resuelve con una probabilidad del 50 % o del 80 %? La duración se mide por el tiempo que necesitaría una persona. Comprueba la fecha de la medición y qué modelos se evaluaron.

</details>

<details markdown="1" open>
<summary>Instrucciones, contexto y búsqueda de documentos</summary>

- [MultiChallenge][multichallenge] - ¿Sigue el modelo las instrucciones del principio de la conversación cuando el usuario aporta nuevos detalles en mensajes posteriores?
- [JSONSchemaBench][jsonschemabench] - Compara la capacidad de los modelos para ajustarse a un esquema JSON Schema sin imponer restricciones durante la generación.
- [LongBench v2][longbench-v2] - ¿Qué modelos localizan datos en documentos extensos o combinan información de varias fuentes?
- [MTEB · Embedding Leaderboard][mteb-embedding-leaderboard] - Elige un modelo de embeddings para buscar en tu base de conocimiento. Empieza por filtrar los resultados por idioma y por tarea de recuperación.
- [FACTS Grounding][facts-grounding] - Comprueba si la documentación proporcionada respalda las afirmaciones de una respuesta extensa.
- [AA-Omniscience][aa-omniscience] - Compara cuándo acierta el modelo, cuándo admite que no sabe la respuesta y cuándo se equivoca con seguridad.
- [DeepResearch Bench][deepresearch-bench] - Compara la calidad de los informes de investigación de los agentes y la exactitud de las referencias que citan para justificar sus conclusiones.

</details>

<details markdown="1" open>
<summary>Modelos para tareas en ruso</summary>

- [MERA Text][mera-text] - Compara los resultados en ruso por competencia, incluido el razonamiento y la comprensión del contexto cultural.
- [LLM Arena RU][llm-arena-ru] - Consulta qué respuestas en ruso prefirieron los participantes en una votación a ciegas y cuántos votos recibió cada modelo.
- [MERA Code][mera-code] - Compara cómo generan los modelos código, pruebas y cambios de código con comentarios en ruso.

</details>

<details markdown="1" open>
<summary>Precio, velocidad y popularidad</summary>

- [Artificial Analysis · API Providers][artificial-analysis-api-providers] - Varios proveedores pueden ofrecer el mismo modelo. Compara los precios y los tiempos de respuesta antes de elegir.
- [MLPerf Inference · Datacenter][mlperf-inference-datacenter] - ¿Con qué rapidez procesa el servidor una carga determinada? Comprueba el modelo, la configuración y las condiciones de la medición.
- [OpenRouter Rankings][openrouter-rankings] - Consulta la popularidad de los modelos según el número de tokens procesados en OpenRouter. La cifra refleja el uso dentro de ese servicio.

</details>

<details markdown="1" open>
<summary>SQL, imágenes y otras tareas</summary>

- [BIRD · Text-to-SQL][bird-text-to-sql] - Compara cómo convierten los modelos una petición en lenguaje natural en una consulta SQL. La métrica principal se basa en el resultado de ejecutar la consulta.
- [Spider 2.0][spider-2-0] - Observa cómo resuelven los agentes tareas de análisis que exigen interpretar esquemas de bases de datos extensos y tener en cuenta el dialecto de SQL.
- [Vision Arena][vision-arena] - Compara las puntuaciones que dan los usuarios a las respuestas sobre imágenes.
- [ARC Prize][arc-prize] - Evalúa cómo detecta el sistema patrones y aprende a resolver problemas nuevos. Elige la misma versión de ARC-AGI para la comparación.
- [Hugging Face · Find a Leaderboard][hugging-face-find-a-leaderboard] - Busca en el catálogo de la comunidad de Hugging Face una clasificación sobre lenguaje, código, visión o audio.

</details>
