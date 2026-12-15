# 11. Cómo funciona la decodificación voraz con GBNF {#11-temperature00-top_k1-grammar}

Una gramática GBNF restringe la forma de una respuesta. En cada paso, el decodificador solo considera aquellos tokens que pueden extender el prefijo existente, sin violar la gramática. Puedes trazar el diagrama en papel. Para ejecutar el experimento, necesitarás un [muestreo de solicitud y un servidor local](#104-json-gbnf).

Supongamos que, de acuerdo con la gramática, `code` puede ser `red` o `blue`. La puntuación numérica de un token antes de que se convierta en una probabilidad se llama logit. Supongamos que el valor más alto de logit es para el token `green`. La gramática excluirá este token. Un algoritmo voraz elegirá el token con el valor logit más alto entre los tokens permitidos.

```text
root ::= "{\"code\":\"" ("red" | "blue") "\"}"
```

Lee la regla `root` de izquierda a derecha. Primero, es necesario escribir `{"code":"`, luego elegir `red` o `blue`, y finalmente añadir `"}`. El símbolo `|` separa las opciones. Los caracteres `\"` dentro de la regla indican que el guion cerrado debe incluirse en el resultado. Por lo tanto, el resultado sería `{"code":"blue"}`.

En una sola línea, se verifica la elegibilidad cada vez que se añade un token, teniendo en cuenta los símbolos ya asignados y los procesos de tokenización. La probabilidad de seleccionar una palabra completa puede depender de varios factores. Tanto la selección voraz como el muestreo aleatorio ordinario no examinan todo el árbol de respuestas posibles.

```text
salida hasta ahora: {"code":"
  ├─ g…  8 puntos → la gramática lo excluye
  ├─ b…  6 puntos → mejor opción permitida → continuar con blue
  └─ r…  4 puntos → permitido, con menor puntuación
```

En este paso del ejemplo, cada uno de los tres candidatos aporta la primera letra de una palabra. Para completar el objeto JSON aún hacen falta el resto del valor, las comillas de cierre y la llave de cierre.

En la [solicitud final](#104-json-gbnf), esta gramática funciona con `temperature = 0` y `top_k = 1`. Para probarlo, reduzca `n_predict` a 1. Es posible que el límite limite el prefijo permitido antes de cerrar el objeto, aunque todos los tokens emitidos son permitidos.

En una ejecución de referencia en CPU (`llama-server`, commit `8642541`, `Qwen3.5-4B-Q6_K.gguf`), con un límite de 32 tokens se obtuvo `{"code":"blue"}` y `stop_type = eos`. Con un límite de 1 token, la misma solicitud solo produjo dos caracteres, `{"`, y terminó con `stop_type = limit`. Un token puede contener varios caracteres.

**Recorrido rápido · 5/5** · [Empieza el curso básico](#i) · [Vuelve a las rutas de lectura](#-)
