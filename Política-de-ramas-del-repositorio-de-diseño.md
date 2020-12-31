El proyecto diseño perteneciente a nuestro grupo, organizará las tareas de la siguiente manera:

* Las tareas seguirán el siguiente patrón ### - Nombre tarea donde ### es un identificador de 3 dígitos
* Para la corrección de errores se abrirán tareas con con el siguiente patrón h### - Nombre del hotfix.
* Nuestra rama principal será diseño que tomaremos como master y a partir de ella, se creará la rama diseño-dev que contendrá todas las funcionalidades.
* Cada funcionalidad tendrá su propia rama con nombre usabilidad-###, siendo ### el identificador de la tarea a la que se corresponde. Estas ramas se crean a partir de usabilidad-dev y se integrarán en la misma.
* Para la corrección de errores además de crear las propias tareas para ellos se crearán ramas desde la rama usabilidad con el siguiente patrón usabilidad-h### siendo ### su identificador numérico.

### Resumen

- Rama master/release : **usabilidad**

- Rama develop : **usabilidad-dev**

- Rama tareas implementación : **usabilidad-###** (id tarea)
- Rama issue: **usabilidad-###** (id tarea)
- Rama hotfix : **usabilidad-h###** (id hotfix)

### Commit

Todos los commits que se realicen para nuestro subsistema seguirán el siguiente formato que consta de un título y una descripción, ambos separados por una línea en blanco:

_**usabilidad- ### - Título de la tarea** ó **diseño- h### - Título del hotfix**._

_Esta tarea/hotfix ..._
