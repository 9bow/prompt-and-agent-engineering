# 3. Decodificación voraz y muestreo aleatorio {#3-greedy-vs-sampling}

## Modo voraz {#greedy}

```
temperature = 0.0
# o bien
top_k = 1
```

En la cadena ordinaria, cualquiera de los ajustes selecciona un líder entre los candidatos que sobreviven máscaras y transformaciones. Si cambia el orden de filtrado, compruebe qué etapa selecciona el máximo.

!!! analogy "Analogía cotidiana"
    En cada cruce, un navegante elige el tramo más corto de la carretera. Esas opciones locales pueden sumar un largo desvío. El mejor token en este paso tampoco necesita conducir a la mejor respuesta completa.

### Ventajas {#_6}

- Una línea base conveniente para comparar prompts.
- Con puntuaciones fijas y un máximo único, la elección es independiente del `seed`, el valor inicial para el generador de números aleatorios.

### Limitaciones {#_7}

- Puede repetir una frase inútil o seleccionar la etiqueta incorrecta.
- Si las ejecuciones difieren, compare las versiones en tiempo de ejecución y las puntuaciones en la primera divergencia. Compruebe si hubo un máximo único.
- Con [GBNF](#4-grammar-gbnf), la gramática restringe la elección. La calidad de los valores dentro del formato necesita una verificación separada.

### Semilla {#seed}

| Parámetro | Tipo | Valor predeterminado |
| --- | --- | --- |
| `seed` | int | -1 (aleatorio) |

Un `seed` fijo inicializa el proceso de selección aleatoria. Para la reproducibilidad, también registre el modelo, la plantilla, la compilación del software, el hardware y los ajustes de procesamiento por lotes. El argmax puro no utiliza sorteo aleatorio.

!!! analogy "Analogía cotidiana"
    Una semilla es como un número de reparto en un juego de cartas. Con el mismo procedimiento de barajar y repartir 42, todos pueden jugar la misma mano. Una semilla elegida al azar da un trato fresco.

La versión `llama.cpp`, el backend (CPU, CUDA, Metal) y el tamaño del lote pueden afectar la reproducibilidad incluso con el mismo `seed`.

---
