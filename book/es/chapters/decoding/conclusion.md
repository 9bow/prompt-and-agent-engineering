# 14. Conclusiones para la práctica {#14}

1. Para la salida legible por máquina, defina una [Esquema o gramática](#42-json-schema), inspeccione la razón de parada y analice el objeto.
2. Para evaluar el valor seleccionado, comience con una línea de base y compare las etiquetas con las respuestas de referencia. Greedy decodificación funciona con o sin restricciones estructurales.
3. Al ajustar los filtros, considere [orden de etapas](#12-sampler-chain). La temperatura antes de top-P y la temperatura después de top-P pueden producir diferentes conjuntos candidatos.
4. Grabe la versión del modelo, el tiempo de ejecución y la solicitud completa. Con el muestreo aleatorio, repita las comparaciones usando los mismos conjuntos de semillas.

En [Parte 3](#llm) mantenemos la configuración de decodificación fija y reordenamos los bloques prompt. ¿Cambiará la etiqueta seleccionada? Véase [Apéndice A](#appendix-a) para los parámetros individuales.
