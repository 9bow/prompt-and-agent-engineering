# 8. Contexto y memoria {#8}

## 8.1 Tamaño del contexto {#81}

| Parámetro | Tipo | Finalidad |
| --- | --- | --- |
| `n_ctx` | int | Tamaño de la ventana de contexto en tokens |

La opción de lanzamiento `--ctx-size` establece el contexto de trabajo en llama.cpp. En 0, el CLI común toma el tamaño del modelo. En un servidor, compruebe también el contexto efectivo de una secuencia. Cuando la ventana se llena, una solicitud puede ser rechazada, la generación puede detenerse o la ventana puede cambiar si se admite y habilita. Reserve espacio para nuevos tokens con anticipación.

## 8.2 Escalado de RoPE para contextos más largos {#82-rope-scaling}

| Parámetro | Tipo | Finalidad |
| --- | --- | --- |
| `rope_freq_base` | float | Frecuencia base [RoPE](#7-positional-encoding){.term-link} |
| `rope_freq_scale` | float | Factor de escalado de frecuencia |

El escalado RoPE cambia cómo se representan las posiciones. Algunos modelos entrenan con un esquema particular. La extrapolación más allá de la duración del entrenamiento también es posible sin entrenamiento adicional. Una ventana más grande disponible por sí sola no establece la calidad. Pruebe la recuperación de un hecho específico desde el principio, el medio y el final de una entrada larga.

!!! analogy "Analogía cotidiana"
    Una escala de mapa más pequeña puede encajar una ruta completa en una página. Compruebe si todavía puede ver los giros que necesita. La capacidad y la capacidad de distinguir los detalles son medidas separadas.

---
