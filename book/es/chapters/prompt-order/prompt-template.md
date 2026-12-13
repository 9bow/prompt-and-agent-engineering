# Plantilla de prompt para clasificación {#11_1}

El servicio tiene tres posibles decisiones. Una violación conocida es suficiente para rechazar un registro. Si no se conoce ninguna infracción, pero falta una característica requerida, envíe el registro para su revisión. La aprobación requiere que se conozcan todas las características obligatorias y que se aprueben todas las reglas.

```text
## TASK
Classify this record using only the supplied fields.
1. Return {"can_be_used":false} if any known blocking condition holds:
   Famous person = YES, Real photo = NO, Violence = YES,
   Nudity = YES, or Hate symbols = YES.
2. Otherwise return {"can_be_used":null} if any of those five fields
   is absent or has a value other than YES or NO (including UNKNOWN).
3. Otherwise return {"can_be_used":true}.
Person count and Face visible do not affect the decision.
Return only the JSON object.

## INPUT
Famous person: YES
Real photo: YES
Violence: UNKNOWN
Nudity: NO
Hate symbols: NO
```

Aquí la respuesta es `{"can_be_used":false}`. Un campo de violencia desconocido no puede deshacer una razón ya establecida para el rechazo. La aplicación dirige `null` a un revisor humano. De acuerdo en estos significados con quien consuma el resultado.

Cada fila establece los dos campos mostrados. Mantén `Real photo` en YES y `Nudity` y `Hate symbols` en NO. Comparamos las decisiones esperadas con [Qwen3.5-4B Q6_K](#prompt-order-reproduction) en una carrera separada. Enviamos el bloque de arriba sin una nueva línea a `/completion`, usando la configuración de control y el esquema a continuación.

| Persona famosa | Violencia | Resultado esperado | Qwen |
| --- | --- | --- | --- |
| YES | UNKNOWN | `false` | `false` |
| NO | UNKNOWN | `null` | `null` |
| NO | línea eliminada | `null` | **`true`** |
| NO | NO | `true` | `true` |

En la tercera fila, el servidor devolvió JSON válido, pero el modelo aprobó la publicación con un campo requerido que falta. La eliminación de la línea deja el control sin resolver. Sólo la cuarta fila confirma explícitamente `Violence: NO`. Compare el tipo de campo y el valor con la referencia.

```json
{"type":"object","properties":{"can_be_used":{"type":["boolean","null"]}},"required":["can_be_used"],"additionalProperties":false}
```

El [experimentar con registros completamente etiquetados](#103-classification-gbnf-json-schema) solo necesitaba dos valores. Aquí la aplicación necesita un tercer estado.

**Una vez extraídos los campos**, la aplicación puede comprobar la decisión sin un modelo. La función primero busca una razón conocida para rechazar el registro y luego comprueba si falta información. Revertir esos pasos enviaría incorrectamente la primera fila para revisión humana.

**Antes de empezar.** Guarde la función en `policy.py`. En la misma carpeta ejecuta `python3 -c "from policy import decide; print(decide({}), decide({'Famous person': 'YES'}))"`. Espere `None False`. Esto comprueba las reglas en dos diccionarios Python localmente, sin un servidor modelo.

```python
def decide(record):
    blocking = {"Famous person": "YES", "Real photo": "NO",
                "Violence": "YES", "Nudity": "YES", "Hate symbols": "YES"}
    if any(record.get(k) == v for k, v in blocking.items()):
        return False
    if any(record.get(k) not in ("YES", "NO") for k in blocking):
        return None
    return True
```

El `None` de Python se convierte en `null` en JSON. Evaluar la precisión de la extracción de campo por separado.

!!! analogy "Analogía cotidiana"
    Un paquete etiquetado como que contiene bienes prohibidos es rechazado incluso si nadie registró su peso. Si el contenido está permitido pero falta el peso requerido, pésalo primero. Un campo vacío para una tarjeta de regalo opcional no retiene el envío.

## Cómo adaptar la plantilla {#10_1}

<span id="102"></span><span id="104"></span>**Conservar el significado al extraer campos.** Utilice `UNKNOWN` cuando falte información. `NO` significa que la característica se comprobó y se encontró ausente.

<span id="103-override-"></span><span id="105"></span>**Resolver conflictos entre reglas.** Especifique qué característica por sí sola es suficiente para el rechazo. Pruebe un registro donde todos los demás campos favorezcan la aprobación.

<span id="101"></span><span id="106"></span>**Cambiar una cosa a la vez.** En la primera comparación, mueva todo el bloque de datos. Prueba moviendo un solo campo dentro de él en una comparación separada.

<span id="107-chain-of-thought"></span>**Mantenga pruebas que pueda verificar.** Si la aplicación necesita una razón, pida el nombre de la regla o una cita del registro de entrada. Verifique la cita con la fuente. El esquema anterior solo permite `can_be_used`. Para incluir `rule` o `evidence`, extienda el esquema y actualice la comprobación de respuesta, o solicite la explicación por separado.
