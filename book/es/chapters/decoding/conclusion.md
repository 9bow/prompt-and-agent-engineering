# 14. Qué comprobar después de ajustar el decodificador {#14}

1. Si el programa va a leer la respuesta, define un [esquema o una gramática](#42-json-schema), comprueba por qué se detuvo la generación y analiza el objeto devuelto.
2. Para clasificar entradas, empieza con la configuración básica. Compara las etiquetas del modelo con las de referencia, por ejemplo, las decisiones que ya hayan tomado los moderadores. Puedes usar decodificación voraz con o sin restricciones de formato.
3. Al configurar los filtros, ten en cuenta el [orden de las etapas](#12-sampler-chain). Ajustar la temperatura antes de top-P puede dejar un conjunto de candidatos distinto del que obtendrías al ajustarla después.
4. Para comparar configuraciones de decodificación, guarda las versiones del modelo y del programa que lo ejecuta, junto con la solicitud completa y todos los parámetros de generación. Si usas muestreo aleatorio, repite las pruebas con las mismas semillas en cada configuración.

En la [tercera parte](#llm) mantendremos fijos los parámetros de decodificación y cambiaremos el orden de los bloques del prompt. ¿Cambiará la etiqueta que elige el modelo? Puedes consultar los detalles de cada parámetro en el [apéndice A](#appendix-a).
