# Parte 2. Parámetros de decodificación en `llama.cpp` {#llamacpp}

Para los cálculos, recuerda que un [logit](#logits) es la puntuación de un token antes de convertirla en probabilidad y que las probabilidades suman uno. Solo hace falta un entorno local para ejecutar las [solicitudes del apartado 10](#10).

Antes de elegir un token, el decodificador puede modificar las puntuaciones y filtrar los candidatos. Estudia [cómo elige](#3-greedy-vs-sampling), [cómo influyen la temperatura y los filtros](#21-temperature), [por qué hay repeticiones](#51-repeat-penalty) y [cuándo se detiene la generación](#6). El [ejemplo con JSON](#11-temperature00-top_k1-grammar) muestra que la generación puede terminar con un prefijo válido antes de cerrar el objeto. Para comparar configuraciones, usa la [comparación pareada](#133-ab).

Los valores predeterminados de la guía se comprobaron con la revisión `7de1119`. El [experimento sobre el orden del prompt](#2) indica la revisión del servidor que se utilizó, `8642541`. En tu instalación, compara la salida de `--help` con la configuración activa del servidor.
