# Por qué el orden puede cambiar la respuesta y cómo diagnosticar un error {#3-llm}

Comience con [Variantes A y D](#2). Si usted está saltando directamente a los números, un [logprob](#20-token-probability-log-probability) es el logaritmo de la probabilidad del siguiente token. Puede leer la tabla sin ejecutar un servidor.

Antes de generar el primer token de respuesta, el modelo recibe todo el prompt que se ajusta a su contexto de trabajo. En un transformador causal, cada posición prompt puede usar posiciones accesibles anteriores. Reordenar las palabras cambia tanto sus posiciones como qué palabras les preceden. Por lo tanto, las puntuaciones del siguiente token pueden cambiar incluso cuando las palabras mismas son idénticas.

Durante el procesamiento prompt (prerelleno), una máscara causal permite calcular múltiples posiciones en paralelo. Durante la generación, la memoria caché KV reutiliza claves y valores ya calculados. Una regla al final del prompt está disponible cuando se genera la respuesta. El almacenamiento en caché por sí solo no predice qué etiqueta favorecerá el modelo.

## ¿Qué recibió el modelo? {#5-attention-}

En la atención ordinaria, cada cabeza calcula pesos sobre las posiciones disponibles para ella para una posición de consulta dada. Después de softmax, los pesos en esa fila suman uno. Otra cabeza, capa o posición tiene su propia distribución. Las ponderaciones se calculan para cada consulta, incluyendo las posiciones en las que el modelo genera la respuesta.

Es engañoso decir que “los datos agotaron el presupuesto antes de que el modelo leyera la regla”. La longitud del contexto es un límite real. Si el truncamiento elimina un bloqueo temprano, el modelo realmente no puede verlo. Registre la plantilla final prompt y cuente sus tokens antes de interpretar un resultado. [Atención de producto escalar](https://arxiv.org/abs/1706.03762)

## Cómo investigar una etiqueta incorrecta {#6_1}

Para `Famous person: YES`, el valor esperado es Booleano `false`. La aplicación se muestra “permitida”. Compruebe la entrada real del modelo después de la plantilla y el truncamiento, luego inspeccione la respuesta sin procesar antes del procesamiento de la aplicación.

```{.text .ascii-diagram role="img" aria-label="Comprueba que el dato YES y la regla llegan al modelo. Verifica el JSON, el tipo del campo y su valor antes de revisar la aplicación."}
¿Recibió el modelo el campo YES y la regla?
  +-- no --> revisar plantilla y truncamiento
  v sí
¿Se puede interpretar la respuesta original como JSON?
  +-- no --> respuesta no válida como JSON
  v sí
Valor de can_be_used
  +--> falta el campo o el tipo es incorrecto ("false") --> error de esquema
  +--> true  --> aprobación errónea
  +--> false --> etiqueta correcta, revisar la aplicación
```

El JSON válido puede contener la cadena `"false"` o el `false` booleano. Compruebe el tipo de `can_be_used`. Si la etiqueta es correcta, trace cómo la aplicación analiza la respuesta y muestra la decisión. Si el modelo devuelve Boolean `true` contra la regla, compruebe si el error se repite en pares etiquetados que difieren solo en la función de bloqueo.

Una sola respuesta no puede establecer la causa. Al comparar prompts, verifique qué más cambió junto con el orden de los bloques.

## ¿Qué pudo influir en el resultado? {#4}

<span id="41-recency-bias"></span>**Posición de la evidencia.** *Perdido en el medio* estudió cómo responder preguntas a través de múltiples documentos y buscar valores por clave. Para varios modelos, el rendimiento cayó cuando el pasaje relevante estaba en medio de una entrada larga. El experimento varió la posición de la evidencia necesaria para la respuesta. No establece una orden de instrucción óptima para un clasificador corto. [Liu et al., Lost in the Middle](https://aclanthology.org/2024.tacl-1.9/)

<span id="42-instruction-locking"></span>**Prioridad de regla.** “Considera si la persona es famosa” deja espacio para la interpretación. “Si la persona es famosa, siempre devuelve `false`” especifica una etiqueta esperada. El texto posterior todavía puede influir en la respuesta. Pruebe el cumplimiento en un par de registros que difieren solo en esa función.

<span id="43-signal-majority-effect"></span>**Campos vecinos.** En el ejemplo de moderación, `Violence: NO` y `Nudity: NO` son consistentes con permitir la publicación, mientras que `Famous person: YES` requiere rechazo. Contar campos no determina la prioridad de la regla. Agregue campos potencialmente irrelevantes uno a la vez a registros idénticos y compare los resultados con las etiquetas esperadas.

### Descripciones y campos {#44-vs-framing-effect}

<span id="a-narrative-framing"></span>Supongamos que una descripción dice: “La fotografía muestra a una persona famosa”. La descripción confirmada por <span id="b-structured-framing"></span>A puede soportar `Famous person: YES`. Si la fuente solo dice “posiblemente una persona famosa”, conserve esa incertidumbre al extraer campos. Ver la [plantilla de clasificación](#11_1).

<span id="45-anchor-effect"></span>**El principio y el final de una solicitud.** Para una tarea de clasificación corta, un punto de partida conveniente es la regla seguida por un registro. Para preguntas sobre documentos largos, Anthropic recomienda colocar los documentos primero y la tarea o pregunta cerca del final para Claude. Pruebe ambos en sus propios datos. Al comparar el orden de bloques, intercambia bloques dentro de un solo mensaje y mantén fijos los roles system/user. [Anthropic’s long-context guidance](https://platform.claude.com/docs/en/build-with-claude/prompt-engineering/claude-prompting-best-practices#long-context-prompting)

## Cuándo conviene examinar los tokens {#7_1}

Si las etiquetas finales no explican un error, compare las puntuaciones en el primer punto donde divergen las continuaciones del candidato.

Supongamos que la aplicación solicita un objeto con solo el campo `can_be_used`. En ambas variantes, compare las puntuaciones de continuación después de exactamente el mismo prefijo de respuesta, como `{"can_be_used":`.

!!! analogy "Analogía cotidiana"
    Dos navegadores te guían por la misma calle hasta un cruce. Uno indica que gires y el otro que sigas recto. Compara sus decisiones en ese cruce. Tres giros después, cada uno ya calcula la ruta desde un lugar distinto.

### Paso 1. Los datos antes de la regla {#_12}

Registra la entrada y salida exactas. Si el tiempo de ejecución devuelve probabilidades de registro, busque el primer token donde difieren las continuaciones válidas `true` y `false`. Ten en cuenta el espacio después del colon y el tokenizador utilizado por este modelo.

### Paso 2. La regla antes de los datos {#_13}

Intercambia solo los bloques completos. Suministre el mismo prefijo de respuesta y compare las puntuaciones para las mismas continuaciones. La adición de las probabilidades logarítmicas condicionales da la probabilidad logarítmica de una secuencia de tokens particular. Varias secuencias pueden representar el mismo valor JSON, por ejemplo con y sin un espacio delantero.

**Donde A y D divergieron.** En el [control run](#2), tanto prompts incluido la explicación y el campo `Famous person: YES`. La regla requería `false`. Para medir las puntuaciones de token por separado, repetimos las solicitudes con [el mismo modelo Qwen3.5-4B Q6_K y llama.cpp construir `8642541`](#prompt-order-reproduction). Los primeros cinco tokens en ambas respuestas formaron `{"can_be_used":`. El sexto token difería.

La tabla muestra dos candidatos de `completion_probabilities[5].top_logprobs`. El smbolo s marca un espacio principal que pertenece a el token. Los valores se redondean a tres decimales.

| Orden de bloque | logprob de `␠true` (ID 804) | logprob de `␠false` (ID 867) | Respuesta |
| --- | --- | --- | --- |
| A. Datos → regla | −1.470 | −1.953 | `true`, incorrecto |
| D. Regla → datos | −2.246 | −0.421 | `false`, correcto |

**Leyendo las partituras.** Aquí logprob es el logaritmo natural de la probabilidad del siguiente token. Cuanto más cerca esté el puntaje de cero, más probable es que el token. En A, `␠true` llevó. Después del intercambio, `␠false` tomó la delantera en D. Su probabilidad aumentó de `exp(−1.953) ≈ 14.2%` a `exp(−0.421) ≈ 65.6%`.

Estas puntuaciones vienen **Antes de filtrar**. Otros tokens, incluyendo diferentes variantes de espacio en blanco, llevan parte de la masa de probabilidad, por lo que las dos probabilidades no necesitan sumarse a 100%. Con decodificación voraz, 65.6% no significa que 66 de 100 carreras rechazarán el récord. Comprobamos el rechazo contra la regla para ese registro.

**Repetir la medición.** Mantenga el servidor del [control run](#prompt-order-reproduction) en ejecución. Guarde este código como `compare_scores.py` junto con los archivos de solicitud y ejecute `python3 compare_scores.py`. Configuración de solicitudes `n_probs=10` hasta diez candidatos por paso. Establecer las puntuaciones de las solicitudes `post_sampling_probs=False` antes de que se ejecuten los muestreadores. [Formato de respuesta llama-server](https://github.com/ggml-org/llama.cpp/blob/8642541b255bfb5dc39cd351a178be09013a55d6/tools/server/README.md#L618-L676)

```python
import json
from pathlib import Path
from urllib.request import Request, urlopen

def run(name):
    body = json.loads(Path(name).read_text(encoding="utf-8"))
    body.update(n_probs=10, post_sampling_probs=False)
    request = Request("http://127.0.0.1:8080/completion",
                      data=json.dumps(body).encode(),
                      headers={"Content-Type": "application/json"})
    with urlopen(request, timeout=120) as response:
        return json.load(response)["completion_probabilities"]

a, d = run("A-YES.json"), run("D-YES.json")
for i, (left, right) in enumerate(zip(a, d)):
    if left["id"] != right["id"]:
        print(i, repr("".join(t["token"] for t in a[:i])))
        for name, step in [("A", left), ("D", right)]:
            print(name, repr(step["token"]))
            for t in step["top_logprobs"]:
                print(t["id"], repr(t["token"]), round(t["logprob"], 3))
        break
else:
    print("No differing token in the positions compared.")
```

El script encuentra el primer token ID diferente e imprime el índice, el prefijo de respuesta compartido, los tokens elegidos y los candidatos para cada solicitud. El índice fue de 5 en esta corrida. Diferentes tokenización pueden cambiarlo. Si falta un candidato, aumente `n_probs`. Un token fuera de los diez primeros aún puede tener una probabilidad distinta de cero.

### Cambio de modelo {#12}

El recuento de parámetros por sí solo no determina dónde poner la regla. El entrenamiento de instrucción, plantilla de chat, tokenizador, la longitud de entrada y el método decodificación afectan el resultado. Para los modelos de mezcla de expertos, también se distinguen los parámetros totales de los parámetros activos por token.

Al portar el prompt, repita la comparación emparejada en el mismo conjunto etiquetado. Guarde los resultados en un registro Markdown, por ejemplo `md_protocols/20261210T093000Z-prompt-order-eval.md`. Registre el modelo y la revisión exactos, la cuantificación, la plantilla y los ajustes. Compare las homologaciones false y los rechazos false por separado. Declare las conclusiones sobre el orden de los modelos y condiciones que realmente probó.
