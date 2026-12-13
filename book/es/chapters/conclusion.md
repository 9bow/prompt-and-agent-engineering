# De una pregunta a un resultado verificado {#book-conclusion}

Un operador pregunta «¿Dónde está el pedido A-17?». Después de las cuatro partes del libro, ya puedes seguir todo el recorrido hasta la respuesta.

1. **¿Qué datos hacen falta?** Hay dos tiendas con ese número de pedido. La aplicación obtiene la tienda seleccionada de la interfaz o pide al usuario que la indique. Al consultar el sistema de registro, comprueba los permisos para leer los pedidos de esa tienda.
2. **¿Qué debería hacer el modelo?** Puede extraer el número de la solicitud y proponer una llamada a la función de búsqueda. Una gramática de decodificación limita la forma de los argumentos. Si se alcanza el límite de tokens, el objeto puede quedar incompleto. La aplicación debe poder interpretar el objeto entero, cotejar el número con la solicitud y consultar el estado actual en el registro de la tienda.
3. **¿Cómo se comprueba el prompt?** Guarda dos versiones con los mismos datos y reglas, cambiando solo su orden. Compáralas con las mismas entradas e incluye un caso sin tienda. Un JSON válido que inventa una tienda cuenta como error.
4. **¿Cómo se valida el trabajo del agente?** Comprueba el resultado en la interfaz del operador. En el ejemplo, Depot debe mostrar «Listo para recoger» y Passage, «Enviado». Prueba también un pedido inexistente y verifica que los datos originales siguen intactos. Guarda el comando, el resultado esperado y el observado en el registro Markdown de la sesión en `md_protocols/` para que otra persona pueda repetir la prueba.

**Comprueba lo aprendido.** El modelo ha devuelto cinco veces el mismo estado, la respuesta cumple el esquema y en la traza no aparece ningún registro de la tienda. ¿Qué se ha demostrado? Que el resultado se repitió en esas ejecuciones y que el formato era correcto. Para responder al cliente aún falta consultar el registro de su tienda. [Verificar la fuente](#rag-evidence) · [Aceptación desde el punto de vista del operador](#agent-acceptance)
