# Mapa conceptual de los parámetros de decodificación {#vi-params}

Utiliza este mapa como referencia. Si tienes poca experiencia en el área de muestreo, empieza leyendo [cómo funciona el descodificado](#llamacpp). Una vez que comprenda los filtros, vuelve a leer sobre un término o consulte [el orden de las operaciones en llama.cpp](#12-sampler-chain).

**Grupos de parámetros.** El mapa agrupa los ajustes según su propósito. Su posición en el mapa no indica el orden en el que el decodificador los aplica. El sesgo logit (`logit_bias`) añade una desviación al valor logit correspondiente a un determinado ID de token. La penalidad DRY depende de la longitud de una secuencia repetida. Las reglas gramaticales excluyen las continuaciones inválidas. Con decodificación gula, el token que tenga la puntuación más alta se lleva el premio.

!!! map-legend ""
    - **Ajustar los logits**{.logit-mod}
    - **Filtro estructural**{.struct}
    - **Distribución**{.dist}
    - **Filtrando candidatos**{.filter}
    - **Penalización por repetición**{.penalty}
    - **Monitorización**{.ctrl}

!!! decoding-stage "Puntuaciones iniciales"
    - [`logits` Logits (vector de puntuaciones)](#logits){.logit-mod}

!!! decoding-stage "Sesgos y penalizaciones"
    - [`mod` Sesgo de logits](#71-logit-bias){.logit-mod}
    - [`pen` Penalización por repetición](#51-repeat-penalty){.penalty}
    - [`pen` Penalización por presencia](#53-presence-penalty){.penalty}
    - [`pen` Penalización por frecuencia](#54-frequency-penalty){.penalty}

!!! decoding-stage "Qué tokens se pueden elegir"
    - [`gram` Gramática GBNF](#4-grammar-gbnf){.struct}
    - [`gram` JSON Schema](#42-json-schema){.struct}

!!! decoding-stage "Probabilidades"
    - [`prob` Softmax (logits → P)](#softmax){.dist}

!!! decoding-stage "Etapas habituales del muestreo tras aplicar las penalizaciones"
    - [`pen` DRY](#73-dry-dont-repeat-yourself){.penalty}
    - [`filt` Top-N-Sigma](#top-n-sigma){.filter}
    - [`filt` Top-K](#22-top-k){.filter}
    - [`filt` Typical](#25-typical-sampling-locally-typical-sampling){.filter}
    - [`filt` Top-P](#23-top-p-nucleus-sampling){.filter}
    - [`filt` Min-P](#24-min-p){.filter}
    - [`filt` XTC](#27-xtc-exclude-top-choices){.filter}
    - [`dist` Temperatura](#21-temperature){.dist}

!!! decoding-stage "Selección del token"
    - [`ctrl` Decodificación voraz (argmax)](#greedy){.ctrl}
    - [`ctrl` Semilla](#seed){.ctrl}
    - [`alt` Mirostat (alternativa)](#72-mirostat){.ctrl}

!!! decoding-stage "Fin de la generación"
    - [`stop` Token EOS](#5-bos-eos-pad-tokens){.ctrl}
    - [`stop` Secuencias de parada](#-_1){.ctrl}
    - [`stop` max_tokens / n_predict](#36-token-limit-rate-limit){.ctrl}

La gramática comprueba la validez del token seleccionado. Si es necesario, participa en el remuestreo. Softmax utiliza etapas que requieren probabilidades. [Ejemplo del impacto del orden](#12-sampler-chain)

### Cómo interactúan los parámetros de decodificación en llama.cpp {#decoding-interactions}

La tabla muestra la cadena estándar de muestreo y la rama separada de Mirostat. Los colores resaltan las restricciones estructurales compatibles, así como las combinaciones en las que el orden o el efecto combinado de varios filtros son importantes. En la rama separada, [Mirostat v2](#mirostat-v1-vs-v2) se ejecuta después del escalado de temperatura. Filtra los tokens utilizando un umbral de información y actualiza ese umbral después de cada selección.

|  | [Temp.](#21-temperature){.term-link} | [Top-K](#22-top-k){.term-link} | [Top-P](#23-top-p-nucleus-sampling){.term-link} | [Min-P](#24-min-p){.term-link} | [Gramática](#4-grammar-gbnf){.term-link} | [Pen. por rep.](#51-repeat-penalty){.term-link} | [Mirostat](#72-mirostat){.term-link} |
| --- | --- | --- | --- | --- | --- | --- | --- |
| **[Temperatura](#21-temperature){.term-link}** | - {.rel-cell-neutral} | El rango se conserva para T > 0. {.rel-cell-neutral} | El orden es importante. {.rel-cell-conflict} | El orden es importante. {.rel-cell-conflict} | T = 0 también es válido. {.rel-cell-synergy} | La penalización cambia los resultados. {.rel-cell-neutral} | Aplica la temperatura antes de Mirostat. {.rel-cell-neutral} |
| **[Top-K](#22-top-k){.term-link}** | El rango se conserva para T > 0. {.rel-cell-neutral} | - {.rel-cell-neutral} | Dos límites {.rel-cell-conflict} | Dos límites {.rel-cell-conflict} | k = 1 también es válido. {.rel-cell-synergy} | La penalidad puede determinar qué token será el líder. {.rel-cell-neutral} | Esta rama omite top-K {.rel-cell-neutral} |
| **[Top-P](#23-top-p-nucleus-sampling){.term-link}** | El orden es importante. {.rel-cell-conflict} | Dos límites {.rel-cell-conflict} | - {.rel-cell-neutral} | Dos límites {.rel-cell-conflict} | Compatible {.rel-cell-synergy} | Los cambios en la masa de probabilidad {.rel-cell-neutral} | Esta rama omite top-P {.rel-cell-neutral} |
| **[Min-P](#24-min-p){.term-link}** | El orden es importante. {.rel-cell-conflict} | Dos límites {.rel-cell-conflict} | Dos límites {.rel-cell-conflict} | - {.rel-cell-neutral} | Compatible {.rel-cell-synergy} | El umbral cambia. {.rel-cell-neutral} | Esta rama omite min-P {.rel-cell-neutral} |
| **[Gramática](#4-grammar-gbnf){.term-link}** | T = 0 también es válido. {.rel-cell-synergy} | k = 1 también es válido. {.rel-cell-synergy} | Compatible {.rel-cell-synergy} | Compatible {.rel-cell-synergy} | - {.rel-cell-neutral} | Elige entre los candidatos válidos. {.rel-cell-neutral} | Compatible {.rel-cell-synergy} |
| **[Penalización por repetición](#51-repeat-penalty){.term-link}** | Cambian las puntuaciones {.rel-cell-neutral} | Puede cambiar el primer puesto {.rel-cell-neutral} | Cambia la probabilidad acumulada {.rel-cell-neutral} | Puede cambiar el umbral {.rel-cell-neutral} | Se elige entre los tokens permitidos {.rel-cell-neutral} | - {.rel-cell-neutral} | Esta rama omite las penalizaciones {.rel-cell-neutral} |
| **[Mirostat](#72-mirostat){.term-link}** | Aplica la temperatura antes de Mirostat. {.rel-cell-neutral} | Esta rama omite top-K {.rel-cell-neutral} | Esta rama omite top-P {.rel-cell-neutral} | Esta rama omite min-P {.rel-cell-neutral} | Compatible {.rel-cell-synergy} | Esta rama omite las penalidades. {.rel-cell-neutral} | - {.rel-cell-neutral} |

Por ejemplo, si se aplica una penalidad por la repetición antes de los Top-K, esto puede cambiar el orden de los tokens según sus puntuaciones. Esto, a su vez, puede afectar la elección hecha incluso cuando k = 1. Si la estructura está limitada por reglas gramaticales, el decodificador gulares elegirá una continuación permitida. [Ejemplo con GBNF](#11-temperature00-top_k1-grammar)

---
