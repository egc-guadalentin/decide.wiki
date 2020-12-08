En el tablero del proyecto de Cabina de votación se organizarán las tareas mediante identificador numérico con tres dígitos y el título de la tarea: **### - Título de la tarea**. Para la corrección de errores también se abrirán tareas en el tablero con título **h### - Título del hotfix**.

Nuestra rama principal, que tomaremos como rama master/release es la rama **cabina**. A partir de ella se crea la rama **cabina-dev** para la implementación de las funcionalidades. Cada una de las funcionalidades dispondrá de una rama propia con nombre **cabina-###**, siendo ### el identificador numérico de la tarea en cuestión. Estas ramas se crearán a partir de **cabina-dev** y se integrarán en la misma. Por último, se crearán ramas para corrección de bugs a partir de la rama cabina. Estas se llamarán **cabina-h###**, siendo ### un identificador numérico.

### Resumen

- Rama master/release : **cabina**

- Rama develop : **cabina-dev**

- Rama tareas implementación : **cabina-###** (id tarea)
  
- Rama hotfix : **cabina-h###** (id hotfix)

### Commit

Todos los commits que se realicen para nuestro subsistema seguirán el siguiente formato que consta de un título y una descripción, ambos separados por una línea en blanco:

_**cabina - ### - Título de la tarea** ó **cabina - h### - Título del hotfix**._

_Esta tarea/hotfix ..._