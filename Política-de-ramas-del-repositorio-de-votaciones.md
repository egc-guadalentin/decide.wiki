En el tablero del proyecto de Votaciones se organizarán las tareas mediante identificador numérico con tres dígitos y el título de la tarea: **### - Título de la tarea**. Para la corrección de errores también se abrirán tareas en el tablero con título **h### - Título del hotfix**.

Nuestra rama principal, que tomaremos como rama master/release es la rama **votaciones**. A partir de ella se crea la rama **votaciones-dev** para la implementación de las funcionalidades. Cada una de las funcionalidades dispondrá de una rama propia con nombre **votaciones-###**, siendo ### el identificador numérico de la tarea en cuestión. Estas ramas se crearán a partir de **votaciones-dev** y se integrarán en la misma. Para las issues que abran otros grupos hacia nuestra subsistema, se abrirá una rama a partir de **votaciones-dev**, con el nombre **votaciones-i###** siendo ### un identificador numérico. Por último, se crearán ramas para corrección de bugs a partir de la rama votaciones. Estas se llamarán **votaciones-h###**, siendo ### un identificador numérico.

### Resumen

- Rama master/release : **votaciones**

- Rama develop : **votaciones-dev**

- Rama tareas implementación : **votaciones-###** (id tarea)
- Rama issue: **votaciones-i###** (id tarea)
- Rama hotfix : **votaciones-h###** (id hotfix)

### Commit

Todos los commits que se realicen para nuestro subsistema seguirán el siguiente formato que consta de un título y una descripción, ambos separados por una línea en blanco:

_**votaciones- ### - Título de la tarea** ó **votaciones- h### - Título del hotfix**._

_Esta tarea/hotfix ..._