# 11. Cómo funciona la decodificación voraz con GBNF {#11-temperature00-top_k1-grammar}

Una gramática GBNF especifica la forma permitida de una respuesta. En cada paso permite solo continuaciones consistentes con sus reglas. Repasa el diagrama en papel. Para ejecutarlo, usa el [solicitud de muestra y servidor local](#104-json-gbnf).

Supongamos que la gramática permite que `code` sea `red` o `blue`. La puntuación numérica de un token antes de la conversión a una probabilidad se llama logit. Supongamos que el token que comienza `green` tiene el logit más alto. La gramática lo descarta. Greedy decodificación toma el token válido de mayor puntuación.

```text
root ::= "{\"code\":\"" ("red" | "blue") "\"}"
```

Dentro de una cadena, cada nuevo token se comprueba con los caracteres ya emitidos, teniendo en cuenta tokenización. La probabilidad de una palabra entera puede depender de varios pasos. Ni greedy ni el muestreo aleatorio ordinario examinan todo el árbol de respuestas futuras.

```text
ya generado: {"code":"
  ├─ g…  puntos 8 → la gramática lo excluye
  ├─ b…  puntos 6 → mejor opción válida → continuar con blue
  └─ r…  puntos 4 → válido con menos puntos
```

Esta es una etapa ilustrativa en la que cada candidato comienza una palabra con la letra indicada. Completar el JSON aún requiere el resto del valor, una cotización de cierre y un corsé.

En el [Solicitud completa](#104-json-gbnf), la gramática funciona con `temperature = 0` y `top_k = 1`. Reduzca el `n_predict` a 1. Un límite de token puede cortar un prefijo válido antes de que el objeto se cierre, aunque se permita cada token emitido.

En la ejecución CPU grabada (`llama-server`, confirmar `8642541`, `Qwen3.5-4B-Q6_K.gguf`), un límite de 32 produjo `{"code":"blue"}` con `stop_type = eos`. En un límite de 1, la misma solicitud produjo los dos caracteres `{"` con `stop_type = limit`. Un token puede contener varios caracteres.

**Primeros pasos : 5/5** · [Iniciar el curso básico](#i) · [Volver a las rutas de lectura](#-)
