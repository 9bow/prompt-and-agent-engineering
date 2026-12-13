# Mapa de parámetros de decodificación {#vi-params}

Este mapa sirve de referencia. Para empezar, lee la [introducción a la decodificación](#llamacpp). Cuando conozcas los filtros, vuelve aquí para buscar un término o comprobar el [orden de ejecución en llama.cpp](#12-sampler-chain).

**Grupos de parámetros.** Los bloques agrupan los ajustes por su función. Su posición en el mapa no determina el orden de ejecución. El sesgo de logits (`logit_bias`) suma un valor al logit del token cuyo ID se indica. La penalización DRY depende de la longitud de la secuencia repetida. Una gramática excluye las continuaciones no válidas y la decodificación voraz elige el token permitido con mayor puntuación.

!!! map-legend ""
    - **Transformaciones de logits**{.logit-mod}
    - **Restricción estructural**{.struct}
    - **Distribución**{.dist}
    - **Filtrado de candidatos**{.filter}
    - **Penalizaciones por repetición**{.penalty}
    - **Control**{.ctrl}

!!! decoding-stage "Puntuaciones originales"
    - [`logits` Logits (vector de puntuaciones)](#logits){.logit-mod}

!!! decoding-stage "Sesgos y penalizaciones"
    - [`mod` Sesgo de logits](#71-logit-bias){.logit-mod}
    - [`pen` Penalización por repetición](#51-repeat-penalty){.penalty}
    - [`pen` Penalización por presencia](#53-presence-penalty){.penalty}
    - [`pen` Penalización por frecuencia](#54-frequency-penalty){.penalty}

!!! decoding-stage "Comprobación de validez"
    - [`gram` Gramática GBNF](#4-grammar-gbnf){.struct}
    - [`gram` JSON Schema](#42-json-schema){.struct}

!!! decoding-stage "Probabilidades"
    - [`prob` Softmax (logits → P)](#softmax){.dist}

!!! decoding-stage "Etapas de la cadena normal después de las penalizaciones"
    - [`pen` DRY](#73-dry-dont-repeat-yourself){.penalty}
    - [`filt` Top-N-Sigma](#top-n-sigma){.filter}
    - [`filt` Top-K](#22-top-k){.filter}
    - [`filt` Typical](#25-typical-sampling-locally-typical-sampling){.filter}
    - [`filt` Top-P](#23-top-p-nucleus-sampling){.filter}
    - [`filt` Min-P](#24-min-p){.filter}
    - [`filt` XTC](#27-xtc-exclude-top-choices){.filter}
    - [`dist` Temperatura](#21-temperature){.dist}

!!! decoding-stage "Selección del token"
    - [`ctrl` Voraz (argmax)](#greedy){.ctrl}
    - [`ctrl` Semilla](#seed){.ctrl}
    - [`alt` Mirostat (rama alternativa)](#72-mirostat){.ctrl}

!!! decoding-stage "Parada"
    - [`stop` Token EOS](#5-bos-eos-pad-tokens){.ctrl}
    - [`stop` Secuencias de parada](#-_1){.ctrl}
    - [`stop` max_tokens / n_predict](#36-token-limit-rate-limit){.ctrl}

La gramática comprueba si el token elegido está permitido e interviene en el nuevo muestreo si hace falta. Las etapas que necesitan probabilidades usan softmax. [Un ejemplo en el que importa el orden](#12-sampler-chain)

### Interacción entre los parámetros {#decoding-interactions}

La tabla compara la cadena normal del muestreador común con su rama Mirostat. Los colores señalan restricciones compatibles y combinaciones sensibles al orden o al efecto acumulado de los filtros. En la rama independiente, [Mirostat v2](#mirostat-v1-vs-v2) se aplica después de la temperatura. Filtra los tokens con un umbral de información propia y actualiza ese umbral tras cada selección.

|  | [Temp.](#21-temperature){.term-link} | [Top-K](#22-top-k){.term-link} | [Top-P](#23-top-p-nucleus-sampling){.term-link} | [Min-P](#24-min-p){.term-link} | [Gramática](#4-grammar-gbnf){.term-link} | [Pen. repetición](#51-repeat-penalty){.term-link} | [Mirostat](#72-mirostat){.term-link} |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **[Temperatura](#21-temperature){.term-link}** | — {.rel-cell-neutral} | Con T > 0 se mantiene el orden {.rel-cell-neutral} | El orden importa {.rel-cell-conflict} | El orden importa {.rel-cell-conflict} | T = 0 es válido {.rel-cell-synergy} | La penalización cambia las puntuaciones {.rel-cell-neutral} | T antes de Mirostat {.rel-cell-neutral} |
| **[Top-K](#22-top-k){.term-link}** | Con T > 0 se mantiene el orden {.rel-cell-neutral} | — {.rel-cell-neutral} | Dos umbrales {.rel-cell-conflict} | Dos umbrales {.rel-cell-conflict} | k = 1 es válido {.rel-cell-synergy} | Puede cambiar el primer puesto {.rel-cell-neutral} | Se omite Top-K {.rel-cell-neutral} |
| **[Top-P](#23-top-p-nucleus-sampling){.term-link}** | El orden importa {.rel-cell-conflict} | Dos umbrales {.rel-cell-conflict} | — {.rel-cell-neutral} | Dos umbrales {.rel-cell-conflict} | Compatible {.rel-cell-synergy} | Cambia la masa de probabilidad {.rel-cell-neutral} | Se omite Top-P {.rel-cell-neutral} |
| **[Min-P](#24-min-p){.term-link}** | El orden importa {.rel-cell-conflict} | Dos umbrales {.rel-cell-conflict} | Dos umbrales {.rel-cell-conflict} | — {.rel-cell-neutral} | Compatible {.rel-cell-synergy} | Cambia el umbral {.rel-cell-neutral} | Se omite Min-P {.rel-cell-neutral} |
| **[Gramática](#4-grammar-gbnf){.term-link}** | T = 0 es válido {.rel-cell-synergy} | k = 1 es válido {.rel-cell-synergy} | Compatible {.rel-cell-synergy} | Compatible {.rel-cell-synergy} | — {.rel-cell-neutral} | Elegir entre candidatos válidos {.rel-cell-neutral} | Compatible {.rel-cell-synergy} |
| **[Penalización por repetición](#51-repeat-penalty){.term-link}** | La penalización cambia las puntuaciones {.rel-cell-neutral} | Puede cambiar el primer puesto {.rel-cell-neutral} | Cambia la masa de probabilidad {.rel-cell-neutral} | Cambia el umbral {.rel-cell-neutral} | Elegir entre candidatos válidos {.rel-cell-neutral} | — {.rel-cell-neutral} | Se omiten las penalizaciones {.rel-cell-neutral} |
| **[Mirostat](#72-mirostat){.term-link}** | T antes de Mirostat {.rel-cell-neutral} | Se omite Top-K {.rel-cell-neutral} | Se omite Top-P {.rel-cell-neutral} | Se omite Min-P {.rel-cell-neutral} | Compatible {.rel-cell-synergy} | Se omiten las penalizaciones {.rel-cell-neutral} | — {.rel-cell-neutral} |

Una penalización aplicada antes de top-K puede cambiar el primer puesto incluso con k = 1. Si hay una gramática, la decodificación voraz elige una continuación válida. [Ejemplo con GBNF](#11-temperature00-top_k1-grammar)

---
