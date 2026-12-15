# ¿Detectan errores las pruebas que escribe el agente? {#agent-test-audit data-edition-fallback="agent-independent-verification"}

!!! principle "Principio de ingeniería"
    Cuando el mismo agente escribe el código y las pruebas, un único malentendido puede surgir en ambos casos. **Denle al defecto el nombre que la prueba debería detectar. En un escenario crítico, introduzcan ese defecto en una copia aislada del código y verifiquen que la prueba falla por la razón esperada.**

**Todas las líneas se han ejecutado correctamente; no se encontraron errores.** Supongamos que, para cada mensaje, se pueden adjuntar hasta diez archivos. El agente ha verificado que el programa acepta nueve archivos y rechaza once. En Python, la sentencia `assert` genera una excepción de tipo `AssertionError` si la condición es falsa.

```python
def within_limit(count):
    return count <= 10

assert within_limit(9)
assert not within_limit(11)
```

Para realizar el experimento, guarda el código en `check_limit.py` y ejecuta `python3 check_limit.py` sin ninguna optimización. El script terminará sin generar ningún resultado. Sustituye `<=` por `<` y vuelve a ejecutar el script. Ahora, el programa saltará diez archivos, pero ambas comprobaciones se realizarán de todos modos. Incluso cuando todas las líneas estén cubiertas por las pruebas, es posible que un error se escape en los límites permitidos.

Añade `assert within_limit(10)` al final del archivo. En la versión que utiliza `<`, obtendrá un `AssertionError` específicamente en esa nueva línea. Vuelve a utilizar `<=`, y asegúrate de que todas las comprobaciones pasen.

Este es un ejemplo de **prueba de mutación**. En este enfoque, se realiza un cambio pequeño en el código, y luego se verifica si las pruebas detectan ese cambio. Si las pruebas pasan, asegúrate de que el cambio realmente viole los requisitos. Si la prueba falla cuando se importa el módulo, entonces aún no se ha probado que el cambio cumpla con los requisitos.

En la [guía de práctica con coverage.py](#agent-coverage-lab), verá cómo este mismo error permanece sin ser detectado, incluso después de que se hayan procesado ambas ramas de la condición.

**Qué revisar en las pruebas que escribe el agente**

| Signo de advertencia | Cómo investigar y solucionarlo |
| --- | --- |
| La solicitud requiere que se proporcione una lista de documentos a través de la API. Solo se verifica si el código de respuesta es 200. | Para los usuarios que tienen dos documentos, se devuelve una lista vacía. Si la prueba tiene éxito, se añade una verificación para comparar los identificadores de los documentos con los esperados. |
| La prueba calcula el importe esperado con la misma función que debe verificar o copia su fórmula. | Elige un caso sencillo y calcula el importe a mano siguiendo las reglas de la especificación. [Cómo obtener una referencia independiente](#agent-independent-verification) |
| La prueba verifica los intentos de cada componente por separado, aunque el requisito fija un [límite para la tarea completa](#agent-design-pressure). | Ejecuta el flujo completo de una tarea y cuenta las solicitudes que recibe el destinatario. Si la llamada externa se intenta dos veces y en cada intento la llamada interna también se intenta dos veces, pueden llegarle cuatro solicitudes. |
| En lugar de informar sobre el éxito en la salvación del archivo, se muestra un mensaje de error burlón. | Una prueba como esta puede determinar si un mensaje que indica éxito aparecerá en la ventana. Para verificar la preservación de los datos, cargue el archivo a través del servicio que se utiliza para las pruebas. Lee el archivo nuevamente y compara su contenido con el contenido antes del procesamiento. |
| La prueba detecta el error y continúa con su funcionamiento. | Si la excepción es inesperada, deja que la prueba falle. Si espera que ocurra un fallo, verifica el tipo de error y asegúrate de que la operación realmente haya sido abortada. |
| El agente reemplazó una comparación precisa por una comprobación para verificar la presencia de un valor, o actualizó la respuesta de referencia. | Verifica los cambios en comparación con las especificaciones. Si los requisitos siguen siendo los mismos, vuelve al proceso de revisión original e investigue las razones del fracaso. |
| Después de la edición, todas las pruebas pasaron. Sin embargo, el escenario deseado no se incluyó en el informe. | Compara los nombres de las pruebas ejecutadas y omitidas en CI antes y después del cambio. Comprueba los marcadores `skip`, filtros de selección de prueba y [Nombres de métodos de ensayo](#agent-dead-code) |

**Instrucciones para el agente de revisión**

> Compara las pruebas modificadas con los requisitos. Comprueba si se ha eliminado alguna verificación anterior. En una copia aparte del código, reproduce un defecto en el escenario de mayor riesgo. Indica el comando que ejecutaste, el nombre de la prueba y el resultado antes y después de introducir el defecto. Si la prueba no detectó el error, propón el cambio mínimo que le permita detectarlo.

!!! result-check "Cómo comprobar el resultado"
    Supón que un usuario tiene acceso a los documentos 17 y 23. El agente ha añadido una prueba de la API que solo comprueba la longitud de la lista. ¿Detectará una respuesta como `[17, 17]`? La lista sigue teniendo dos elementos. Si el orden es indiferente, ordena los identificadores y compáralos con `[17, 23]`.
