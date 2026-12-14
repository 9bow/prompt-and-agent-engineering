# De los logits a las probabilidades {#logits-softmax}

## Logits {#logits}

Tras aplicar la [atención](#8-attention-self-attention) y las demás transformaciones, el modelo usa la representación de la última posición para calcular los **logits**, una puntuación por cada token del vocabulario.

Un vocabulario de 32 000 tokens da lugar a 32 000 puntuaciones. Pueden ser negativas. Por ejemplo, si son −1 y −4, el modelo favorece al primer token.

!!! analogy "Analogía cotidiana"
    Un jurado ha anotado tres puntuaciones, 9.5, 3.2 y −1.7. Está claro quién va primero. Para elegir al ganador por sorteo en función de las puntuaciones, hay que convertirlas antes en probabilidades.

[Softmax](#softmax) convierte los logits finitos en probabilidades que suman 1 y conserva el orden de los candidatos. Durante la generación, la [temperatura](#21-temperature), el [sesgo de logits](#71-logit-bias) y la [penalización por repetición](#51-repeat-penalty) pueden modificar los propios logits. El [orden de las operaciones](#12-sampler-chain) depende de la configuración.

## Softmax {#softmax}

Softmax convierte los [logits](#logits){.term-link} finitos en **probabilidades** positivas cuya suma es 1.

```
P(token_i) = exp(logit_i) / Σ exp(logit_j)
```

A mayor logit, mayor probabilidad. La diferencia entre dos logits determina el cociente de sus probabilidades. Sumar 7 a todos los logits multiplica el numerador y cada término del denominador por el mismo factor, `exp(7)`. Ese factor se cancela y las probabilidades se mantienen.

!!! analogy "Analogía cotidiana"
    Ana tiene tres boletos para un sorteo y Bruno tiene uno. Si duplicas los boletos de cada uno, sus probabilidades siguen siendo ¾ y ¼. La **exponencial** de cada puntuación equivale al número de boletos. Sumar la misma cantidad a todos los logits multiplica el número de boletos de cada participante por el mismo factor.

Cuando T > 0, se divide cada puntuación por la temperatura T. Si los candidatos son los mismos, T < 1 acentúa la ventaja de los primeros y T > 1 aplana la distribución. Al acercarse T a cero, la probabilidad se concentra en los máximos. En la decodificación normal de llama.cpp, T = 0 activa la selección voraz.

En la cadena llama.cpp predeterminada, la temperatura viene después de top-P. Moviéndolo antes de que el filtro pueda cambiar qué tokens sobreviven. [Ejemplo numérico](#12-sampler-chain)

```text
texto → tokenizador → ID → vectores → capas → logits de la siguiente posición
                                                       ↓
                              restricciones y ajustes de la puntuación
                                      ├─ voraz → candidato de mayor puntuación
                                      └─ muestreo → distribución → sorteo
                                                       ↓
                            ID elegido → más texto → siguiente paso
```

Para la decodificación voraz basta con comparar puntuaciones, ya que softmax conserva su orden. El muestreo aleatorio necesita probabilidades. Para ver el orden de los filtros y cuándo se recalculan las probabilidades, consulta la [cadena de muestreo del entorno de ejecución](#12-sampler-chain).
