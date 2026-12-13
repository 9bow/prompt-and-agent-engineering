# Cómo elegir el siguiente token {#sampling}

[logits](#logits) clasifica a los candidatos. El muestreo aleatorio necesita probabilidades, que [softmax](#softmax) puede calcular después del filtrado.

## Decodificación voraz y muestreo aleatorio {#greedy-sampling}

Un token es un trozo de texto, como una palabra, parte de una palabra o un signo de puntuación. En cada paso, el modelo asigna puntuaciones a posibles continuaciones. Un filtro puede excluir a algunos candidatos. El decodificador selecciona el siguiente token de entre los que quedan.

**Decodificación voraz** toma el token con la puntuación final más alta. Con puntajes fijos y un solo líder, la elección es inequívoca. En textos largos esto puede llevar a la repetición.

**Muestreo aleatorio** dibuja un token según las probabilidades finales.

!!! analogy "Analogía cotidiana"
    Dos platos permanecen en el menú. Si sus probabilidades finales son 0.8 y 0.2, un sorteo aleatorio sirve ocasionalmente al segundo. Con esas mismas puntuaciones, greedy siempre sirve a la primera.

**Primeros pasos : 4/5** · [Descubre por qué el JSON fue cortado →](#11-temperature00-top_k1-grammar)

## Cómo afectan los filtros a la elección {#sampling_1}

Cada filtro funciona en los candidatos que sobrevivieron a las etapas anteriores.

- **[Temperatura](#21-temperature){.term-link}** cambia la forma en que los líderes se destacan.
- **[Top-K](#22-top-k){.term-link}** retiene como máximo los tokens K mejor clasificados.
- **[Top-P](#23-top-p-nucleus-sampling){.term-link}** mantiene el comienzo de la lista de probabilidad clasificada hasta que cubre la masa p, como 0.95.
- **[Min-P](#24-min-p){.term-link}** excluye tokens cuya probabilidad es demasiado pequeña en relación con el líder.
- **[Penalización por repetición](#51-repeat-penalty){.term-link}** penaliza tokens que ya han aparecido.

A continuación, [comparar dos órdenes de filtro](#91) o [Empezar a escribir un prompt](#task-acceptance).
