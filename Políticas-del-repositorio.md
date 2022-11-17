## Ramas

El desarrollo del proyecto utiliza una estrategia de branching basada en [GitHub Flow](https://githubflow.github.io/).

### Tipos de ramas

* **main**: rama principal que contiene código estable para su puesta en producción.
* **dev-branches**: ramas de desarrollo, las cuales se crean a partir de la rama `main`, y en las que se trabaja sobre alguna feature concreta del microservicio. El objetivo es que proponga a `main`, mediante pull request (PR), pequeños incrementos. El nombre de la rama debe reflejar, de forma breve y concisa, en minúsculas y separando términos con guiones, el objetivo de dicha rama.

### Flujo de trabajo

El desarrollador creará una nueva rama de desarrollo a partir de `main`. Luego, trabajará con esa rama en local haciendo todos los commits y nuevas ramas que estime oportunas. En el momento en el que considere que la tarea está completada, deberá realizar una PR sobre la rama `main`. Con el sistema de CI/CD implementado, la PR realizará las pruebas y, si sus resultados son satisfactorios, se confirmarán los cambios en la rama principal del repositorio.

Todas las PR deberán revisarse por un compañero de trabajo no implicado en el desarrollo de la tarea.

## Commits

Los commits a las ramas deben explicar de forma clara el proceso que ha seguido el código. Para ello deben tener un título descriptivo y conciso, escrito en inglés y usando una forma verbal en presente. Si el título no fuera suficiente para entender qué se ha hecho sería importante incluir una descripción detallada en el cuerpo del commit.