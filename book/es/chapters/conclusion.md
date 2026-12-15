# ¿Qué responsabilidad tenemos cuando los agentes escriben el código? {#book-conclusion}

Imagina que entre la primera idea y un programa que funciona solo pasa un minuto. ¿Qué harás con el segundo minuto?

Podrías pedirle al agente que añada otra funcionalidad. También podrías enseñarle el programa a la persona para quien lo hiciste y observar cómo intenta hacer su trabajo. Quizá al cabo de unos minutos de conversación decidas descartar la mitad de las funciones que tenías en mente. La rapidez del agente te ha ayudado a descubrir antes **qué merecía la pena construir**.

Al principio del libro vimos cómo elige un modelo el siguiente token. Al final discutíamos cómo confiar a varios agentes un cambio en un sistema de gran tamaño. Una pregunta recorre las cuatro partes. **¿Qué motivos tenemos para confiar en el resultado?**

Vimos cómo el contexto y los parámetros de generación influyen en la elección del siguiente token. Una gramática puede limitar la forma de la respuesta. Para comprobar un hecho seguimos necesitando [una fuente fiable](#rag-evidence). Basta con intercambiar dos bloques del prompt para que el modelo pueda tomar otra decisión. Para saber si el cambio ayudó hay que comparar las dos versiones en las mismas condiciones y analizar los errores.

En el desarrollo con agentes, una sola suposición equivocada puede pasar del enunciado al código, las pruebas y la documentación. Los tres coincidirán. Y, sin embargo, al [recorrer todo el proceso con el usuario](#agent-acceptance) quizá descubramos que hemos reducido de dos segundos a uno la duración de un paso. El resto del trabajo aún le lleva medio día.

**La rapidez tiene otra cara.** En un día, los agentes pueden introducir más cambios de los que el equipo tiene tiempo de entender. Dentro de un mes habrá que volver sobre una decisión. ¿Quién podrá explicar por qué se tomó, qué otros sistemas dependen de ella y qué ocurriría si la revocáramos?

Cuanto más delegamos en los agentes, más a menudo nos toca diseñar el propio proceso de desarrollo. **Cuando una buena decisión de ingeniería va a repetirse en el proyecto, merece la pena [convertirla en una regla que el agente pueda aplicar](#agent-reusable-rules).** Deja un ejemplo, explica los motivos y muestra cómo verificar el resultado. El siguiente agente podrá aplicar la regla sin que se la recuerdes. Quien se incorpore al equipo sabrá cuándo reconsiderarla. Así, lo aprendido en una tarea se queda en el proyecto mucho después de cerrar el chat. A veces [el valor de esa decisión](#agent-professional-value) solo se aprecia un mes después, cuando una prueba que escribiste ayuda a otra persona a detectar un fallo antes de publicar la versión.

Quizá algún día los agentes se ocupen de todo, desde la primera conversación con el usuario hasta la publicación y el mantenimiento. Aunque predigan con exactitud las consecuencias de cada alternativa, **quienes autorizan la publicación siguen siendo responsables de la decisión**. ¿A quién le facilitamos la vida a costa de darle más trabajo a otra persona? ¿Qué riesgo estamos dispuestos a aceptar y quién asumirá las consecuencias? ¿Cuándo es [suficientemente bueno el resultado](#agent-good-enough)?

Podemos prepararnos hoy para ese futuro. Antes de pedirle a un agente que te explique un código desconocido, intenta predecir cómo se comportará el programa si algo falla. Pídele que encuentre un contraejemplo. Si tu predicción era incorrecta, averigua por qué. Mientras desarrollas el programa, también aprendes a detectar lo que al agente se le escapa.

Vuelve a pensar en ese segundo minuto. Ya tienes un programa que funciona y dispones del tiempo que antes habrías dedicado a escribirlo.

**Ahora que tienes más tiempo, ¿qué te gustaría averiguar sobre las personas, el sistema y las consecuencias de tus decisiones?**
