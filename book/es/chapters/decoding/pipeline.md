# 1. Cómo funciona la decodificación {#1}

## 1.1 Proceso de generación {#11}

En cada paso, el modelo devuelve **[logits](#logits){.term-link}**, las puntuaciones de los tokens candidatos. En la generación intervienen tres operaciones.

1. Aplicar los sesgos y las transformaciones configuradas, como una penalización por repetición.
2. Si hay una [gramática](#4-grammar-gbnf) activa, permitir solo tokens compatibles con el prefijo ya generado.
3. Elegir el siguiente token, actualizar el estado y comprobar las condiciones de parada.

**Ejemplo de una máscara.** Supongamos que una gramática permite un dígito en esta posición. La máscara excluye las continuaciones no válidas y el decodificador elige entre los tokens restantes. Las etapas que necesitan probabilidades usan softmax.

**Ampliación.** El muestreador común llama.cpp también puede comprobar primero un único token seleccionado. Si la gramática lo rechaza, el muestreador restaura las puntuaciones, aplica una máscara a todo el conjunto y selecciona de nuevo. [Implementación de selección y remuestreo](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/sampling.cpp)

```text
logits → filtros habituales y selección ─────┐
       ↘ rama de Mirostat y selección ───────┴→ candidato → gramática
                                                       ├─ válido → aceptar
                                                       └─ rechazado → aplicar máscara y repetir
```

El diagrama muestra la validación después de proponer un candidato. Si la máscara se aplica primero, la selección comienza entre continuaciones válidas.

## 1.2 Cadena de muestreadores {#12-sampler-chain}

En la revisión examinada aquí, la cadena ordinaria por defecto tiene el siguiente orden. Los nombres coinciden con la opción `--samplers`.

```text
penalizaciones → dry → top_n_sigma → top_k → typ_p → top_p → min_p → xtc → temperature
```

[Top-N-Sigma](#top-n-sigma) usa la dispersión de los logits. `typ_p` corresponde al muestreo típico. Algunas etapas no tienen efecto con sus valores iniciales, por ejemplo, DRY con multiplicador cero. La aplicación puede cambiar el orden y la configuración del modelo puede sobrescribir los valores. Mirostat sigue una rama independiente. [Orden y valores predeterminados](https://github.com/ggml-org/llama.cpp/blob/7de1119facdc7d8184594929e9182774beaf16c4/common/common.h#L235-L284)

**¿Por qué importa el orden?** Dividiendo por una temperatura positiva T conserva el rango, por lo que [top-K](#22-top-k) mantiene los mismos candidatos, todos iguales. [Top-P](#23-top-p-nucleus-sampling) depende de la probabilidad acumulada. Después de eliminar los candidatos, las probabilidades restantes se normalizan para sumar uno.

Supongamos que las probabilidades son 0.60 y 0.40 en T = 1. Establecer top-P a 0.70 y comparar dos órdenes.

| Primer paso | Segundo paso | Sobrevivientes |
| --- | --- | --- |
| T = 0.25 cambia las probabilidades a 0.835 y 0.165 aproximadamente | El primer token basta para alcanzar 0.70 | Un token |
| Top-P = 0.70 necesita ambos tokens porque 0.60 < 0.70 | T = 0.25 modifica las probabilidades de los tokens elegidos | Dos tokens |

Dadas las probabilidades en T = 1, eleve cada uno a la potencia 1/T para la nueva temperatura T > 0 y divida por la suma de esas potencias. En T = 0.25, el líder obtiene `0.6⁴ / (0.6⁴ + 0.4⁴) ≈ 0.835`.

---
