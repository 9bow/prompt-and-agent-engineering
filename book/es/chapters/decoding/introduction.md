# Parte 2. Parámetros de decodificación en `llama.cpp` {#llamacpp}

Para los cálculos, piensa en el [logit](#logits) como la puntuación de un token candidato antes de convertirla en probabilidad. Las probabilidades resultantes suman uno. Solo necesitas instalar `llama-server` y descargar un archivo de modelo si quieres reproducir las solicitudes del [apartado 10](#10).

Antes de seleccionar un token, el decodificador puede ajustar las puntuaciones y filtrar los candidatos. Consulta [cómo elige un token](#3-greedy-vs-sampling), [cómo la temperatura y los filtros afectan la elección](#21-temperature), [por qué el texto se repite](#51-repeat-penalty) y [qué detiene la generación](#6). El [ejemplo JSON](#11-temperature00-top_k1-grammar) muestra cómo un prefijo válido puede terminar abruptamente antes de la llave de cierre. Para comparar las configuraciones, utiliza una [comparación por pares](#133-ab).

Los valores predeterminados de esta guía se comprobaron en el código fuente de llama.cpp, en el commit `7de1119`. El [experimento sobre el orden de los bloques del prompt](#2) se hizo con otra versión del servidor, identificada por `8642541`. Para saber qué valores se aplican en tu instalación, compara los que muestra `llama-server --help` con los parámetros que especificaste al iniciar el servidor.
