# 1. Cómo elige el decodificador el siguiente token {#1}

## 1.1 Un paso de generación {#11}

En cada paso de la generación, el modelo devuelve **[logits](#logits){.term-link}**, es decir, una puntuación para cada uno de los posibles siguientes tokens. Tres operaciones determinan cómo se convierten esas puntuaciones en una elección.

1. Ajusta las puntuaciones de los tokens según la configuración. Por ejemplo, aplica una penalización por repetición.
2. Si se aplican las reglas de [grammar](#4-grammar-gbnf), solo se deben conservar aquellos tokens que puedan continuar con la parte ya dada de la respuesta, de acuerdo con las reglas de esta gramática.
3. Selecciona el siguiente token, inclúyelo en la historia de los tokens y verifica si ha llegado el momento de completar el proceso de generación (por ejemplo, si se ha alcanzado el límite en el número de tokens de respuesta).

**Cómo funciona la máscara.** Supongamos que en este punto del número de pedido la gramática solo admite dígitos. La máscara excluye las demás continuaciones y el decodificador elige entre las permitidas. Las etapas que necesitan probabilidades las obtienen mediante softmax.

**¿Por qué es necesario elegir un token antes de verificar la gramática?** La lista anterior describe qué tipo de token se puede generar. Esta condición se puede verificar de dos maneras. La primera forma de hacerlo es aplicar una máscara a todas las opciones de inmediato. La segunda método, que se muestra a continuación, permite ahorrar en los procedimientos de verificación. En el archivo de ejemplo llama.cpp, se puede seleccionar primero un candidato y verificar únicamente ese candidato.

Si la gramática solo admite dígitos y el muestreador propone una letra, esa letra queda fuera de la respuesta. El muestreador recupera las puntuaciones originales del mismo paso, aplica la máscara a todo el conjunto y vuelve a elegir. [Cómo se implementan el muestreo y la repetición del paso](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/sampling.cpp)

```text
logits → filtros habituales y selección ─┐
       ↘ vía de Mirostat y selección ────┴→ candidato → comprobar gramática
                                                       ├─ válido → aceptar
                                                       └─ excluido → aplicar máscara
                                                                     y repetir el muestreo
```

En ambos casos, solo el token permitido se añade al texto. Mientras continúa el proceso de selección, el prefijo de la respuesta se mantiene sin cambios.

## 1.2 Orden de las operaciones en una cadena de muestreadores {#12-sampler-chain}

En el commit `7de1119` de llama.cpp, los candidatos se procesan en el orden que se muestra a continuación. Los nombres de las etapas corresponden a los valores del parámetro `--samplers`.

```text
penalties → dry → top_n_sigma → top_k → typ_p → top_p → min_p → xtc → temperature
```

[Top-N-Sigma](#top-n-sigma) utiliza distribuciones logit. `typ_p` representa el método de muestreo típico. Algunas etapas permanecen sin cambios, con valores estándar; por ejemplo, DRY con un factor cero. La aplicación puede cambiar el orden de estas etapas, y los parámetros del modelo pueden redefinirse. Mirostat selecciona una rama separada. [Orden y valores por defecto](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/common.h#L235-L284)

**¿Por qué importa el orden de aplicación de la temperatura y los filtros?** Dividir todos los logits por una temperatura positiva T conserva su orden. En igualdad de condiciones, [top-K](#22-top-k) mantiene los mismos candidatos. En cambio, [top-P](#23-top-p-nucleus-sampling) depende de la probabilidad acumulada. Al descartar candidatos, se normalizan de nuevo las probabilidades de los tokens restantes para que sumen 1.

Supón que, con T = 1, dos tokens tienen probabilidades de 0,60 y 0,40. Fija el umbral de top-P en 0,70 y compara los dos órdenes de aplicación.

| Primer paso | Segundo paso | Candidatos que aún quedan |
| --- | --- | --- |
| En T = 0.25, las probabilidades son aproximadamente 0.835 y 0.165. | El primer token por sí solo alcanza el umbral del 0.70. | Un token |
| Cuando top-P = 0.70, ambos tokens son necesarios. Esto se debe a que 0.60 < 0.70. | T = 0.25 cambia las probabilidades de los tokens que ya han sido seleccionados. | Dos tokens |

**¿Por qué al reducir la temperatura a 0.** 25, la probabilidad del primer token aumenta de 0.60 a 0.835? El cálculo depende de los números con los cuales se comienza. Ambas aproximaciones asumen una temperatura positiva T y un conjunto fijo de candidatos.

- Si tienes los **logits**, divide cada uno entre T y aplica softmax.
- Si conoces las probabilidades para **T = 1**, eleva cada una a la potencia `1/T`. Después, divide cada resultado entre la suma de todos ellos.

¿Por qué coinciden los resultados? Para cada logit z se cumple `exp(z / T) = exp(z)^(1/T)`. Las probabilidades originales tienen un denominador común. Al elevarlas a la misma potencia, el factor que aporta el denominador sigue siendo común y se cancela al normalizar.

En T = 0.25, el exponente es `1 / 0.25 = 4`. La probabilidad del token más probable ahora es `0.6⁴ / (0.6⁴ + 0.4⁴) ≈ 0.835`. Esto deja como probabilidad para el otro token `1 − 0.835 = 0.165`.

---
