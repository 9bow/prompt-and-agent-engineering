# 8. Longitud del contexto y uso de memoria {#8}

## 8.1 Cómo configurar la ventana de contexto en llama.cpp {#81}

| Parámetro | Tipo | Finalidad |
| --- | --- | --- |
| `n_ctx` | int | Tamaño de la ventana de contexto en tokens |

En llama.cpp, `--ctx-size` fija el tamaño de la ventana de contexto en tokens. Con el valor 0, la interfaz de línea de comandos toma el tamaño indicado por el modelo. Si usas un servidor, comprueba también cuánto espacio se asigna a cada secuencia. Cuando se supera ese límite, el servidor puede rechazar la solicitud, detener la generación o, si lo admite y está configurado para ello, descartar parte del contexto inicial y desplazar la ventana. Reserva espacio para los tokens de la respuesta.

## 8.2 Cómo ampliar la ventana de contexto con el escalado de RoPE {#82-rope-scaling}

| Parámetro | Tipo | Finalidad |
| --- | --- | --- |
| `rope_freq_base` | float | Frecuencia base de [RoPE](#7-positional-encoding){.term-link} |
| `rope_freq_scale` | float | Factor de escalado de frecuencia |

El escalado de RoPE modifica la forma de codificar la posición de cada token. Algunos modelos ya se entrenaron con un método de escalado concreto. En otros se aplica al ejecutar el modelo para procesar secuencias más largas que las del entrenamiento. Que el texto quepa en una ventana más amplia no garantiza que el modelo aproveche toda la información. Comprueba si recupera el mismo dato al situarlo al principio, en el medio y al final de una entrada larga.

!!! analogy "Analogía cotidiana"
    Si reduces la escala de un mapa, la ruta entera cabe en una página. ¿Sigues distinguiendo cada giro? Que todo quepa y que puedas identificar los detalles son dos cosas que se comprueban por separado.

---
