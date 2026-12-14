# Por dónde empezar una tarea {#agent-methods}

!!! principle "Principio de ingeniería"
    La tarea parece sencilla, pero el equipo espera resultados distintos. **Identifica qué falta por aclarar antes de tocar el código.** Puedes reproducir un fallo conocido, investigar cómo se comporta el sistema o pedir una decisión a quien define el requisito.

Antes de asignar el trabajo a un agente, averigue lo que aún necesita aprender. Si ya ha reproducido la queja en OpenCode, puede solicitar una solución en la misma sesión. Pero si el soporte todavía está decidiendo si `0017` y `17` identifican el mismo orden, el siguiente paso es suyo. Pídale al agente un ejemplo que muestre la diferencia y discútalo con el propietario de los datos.

## Tres situaciones en la búsqueda de pedidos {#agent-method-fit}

| Situación | Primer paso |
| --- | --- |
| Sabes lo que el operador debería ver | Escribe la entrada y el estado esperado. Reproducir el fallo en una prueba, corregir la búsqueda y volver a ejecutar la prueba. Mantenlo para atrapar una regresión. |
| No sabes cómo un registro antiguo almacena números | Inspeccione algunas filas de importación anónimas. Haga una pregunta a la investigación: ¿puede aparecer el mismo número en diferentes formas? Esta breve investigación se llama *pico*. |
| El soporte y el almacén no están de acuerdo sobre `0017` y `17` | Pregunte al propietario de los datos si representan una orden o dos. Registre la decisión y el ejemplo en la especificación Markdown `md_specs/order-status.md` antes de cambiar la comparación. |

!!! result-check "Cómo verificar el resultado"
    Indica qué obtendrás del primer paso. Puede ser una prueba que falla, un hecho comprobado o una decisión sobre el requisito.

## Cómo elegir un enfoque de desarrollo {#agent-method-combine}

!!! principle "Principio de ingeniería"
    Cada participante necesita detalles distintos de una función. **Describe el comportamiento con un escenario, el intercambio entre módulos con un contrato y un fallo reproducible con una prueba.** Estos métodos cubren aspectos complementarios del mismo requisito.

Un error tipográfico conocido requiere una edición directa y una repetición rápida. Si otro cambio podría reintroducir fácilmente un error, comience con una prueba fallida (desarrollo impulsado por pruebas o TDD). Si el comportamiento deseado necesita acuerdo, comience con un [Especificación con ejemplos](#agent-spec). Esta es la base de desarrollo guiado por especificaciones (SDD).

Cuando los operadores y desarrolladores necesitan un vocabulario compartido, escriba un escenario “given-when-then” (desarrollo impulsado por el comportamiento, o BDD). Cuando los equipos separados construyan el formulario y el servicio, acuerde primero los campos de solicitud y las respuestas (desarrollo del contrato primero). Puede combinar los dos: el escenario describe lo que ve el operador y el contrato especifica lo que recibe el formulario. [Escenarios de ejemplo](https://cucumber.io/docs/gherkin/reference/) · [Pruebas de contrato](https://martinfowler.com/bliki/ContractTest.html)

!!! result-check "Cómo verificar el resultado"
    Elige un caso de error. ¿Puede el desarrollador prever la respuesta del servicio a partir del contrato y el usuario saber qué verá leyendo el escenario?
