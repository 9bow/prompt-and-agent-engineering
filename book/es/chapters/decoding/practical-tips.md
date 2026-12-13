# 13. Consejos prácticos {#13}

## 13.1 Configuración mínima {#131}

Comience con las recomendaciones para su modelo. [Elija un modo de inicio para la tarea](#12-summary) y guardar sus ajustes. Cambiar un parámetro a la vez y repetir las mismas entradas.

## 13.2 Diagnóstico de problemas {#132}

| Síntoma | Primer controlo | Un experimento que distingue las causas |
| --- | --- | --- |
| Una frase o párrafo se repite | Busque la repetición en la entrada o ejemplos y verifique la plantilla de chat | En una entrada, compare la línea de base con un cambio con solo una penalización. Compruebe que las repeticiones necesarias sobreviven. |
| El texto pierde coherencia | Compruebe la plantilla, los datos de origen, la cuantificación y los ajustes de muestreo | Comience con un ejemplo corto y conocido utilizando la plantilla recomendada. Luego varía la temperatura. |
| JSON corta | Inspeccione la razón de parada, el límite de salida y la integridad del flujo recibido | Guarde la salida sin procesar y la razón de parada. Analizar el objeto completado. |
| Un campo de respuesta está vacío | ¿La fuente contiene el valor? ¿Permite el esquema una cadena vacía? | Compare dos registros, uno con el valor y otro sin él. |
| El modelo “olvidó” un hecho | ¿El pasaje alcanzó la entrada real después de la selección y el truncamiento? | Acerca el mismo hecho a la pregunta dentro del mismo límite. Si está ausente de la entrada, fije el conjunto de contexto. |
| Las respuestas son idénticas | Comprobar el modo voraz, una semilla fija y el número de candidatos válidos | Compare las alternativas permitidas y ejecute los parámetros antes de cambiar el modelo. |

## 13.3 Comparación pareada sin conexión con un conjunto de datos fijo {#133-ab}

1. Preparar [un conjunto de ajuste y un conjunto de prueba separado](#eval-paired-holdout). Incluya casos raros donde los errores importan.
2. Ejecutar las configuraciones A y B en los mismos registros. Cambie un parámetro, como la temperatura. Mantenga la revisión del modelo, el tiempo de ejecución y otras configuraciones fijas.
3. Para medir la variabilidad bajo muestreo aleatorio, use el mismo conjunto de valores `seed` para A y B en cada entrada. Por ejemplo, 40 registros independientes y tres semillas dan 120 ejecuciones por configuración. Sólo tiene 40 discos independientes.
4. Compare la corrección, el formato y la longitud de la respuesta en pares. Mide la variabilidad entre series repetidas de cada entrada. Compruebe su elección final sobre los datos retenidos.

---
