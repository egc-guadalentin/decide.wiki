En el tablero del proyecto de Votaciones se organizarán las tareas mediante identificador numérico con tres dígitos y el título de la tarea: **### - Título de la tarea**. Para la corrección de errores también se abrirán tareas en el tablero con título **h### - Título del hotfix** e igualmente para las issues abiertas por otros grupos hacia el nuestro, que tendrán el título **i### - Título de la issue**. Para la creación de pruebas se abrirán tareas en el tablero con el título **t### - Título de la prueba**, indicando la funcionalidad que se está probando y el tipo de prueba que se trata (unitaria, de modelo...). Las ramas creadas serán las siguientes:

Nuestra rama principal, que tomaremos como rama master/release es la rama **votaciones**. A partir de ella se crea la rama **votaciones-dev** para la implementación de las funcionalidades. Cada una de las funcionalidades dispondrá de una rama propia con nombre **votaciones-###**, siendo ### el identificador numérico de la tarea en cuestión. Estas ramas se crearán a partir de **votaciones-dev** y se integrarán en la misma. Para las issues que abran otros grupos hacia nuestra subsistema, se abrirá una rama a partir de **votaciones-dev**, con el nombre **votaciones-i###** siendo ### un identificador numérico. Para la realización de pruebas, se crearán diferentes ramas a partir de **votaciones-dev**, siguiendo la **Política de pruebas de votaciones**, localizada en la wiki, con el nombre **votaciones-t###**,siendo ### el identificador de la tarea. Por último, se crearán ramas para corrección de bugs a partir de la rama votaciones. Estas se llamarán **votaciones-h###**, siendo ### un identificador numérico. Para las tareas de documentación no se creará ninguna rama, pero sí tareas con el nombre **votaciones-d###**, siendo ### el identificador.

### Resumen

- Rama master/release : **votaciones**

- Rama develop : **votaciones-dev**

- Rama tareas implementación : **votaciones-###** (id tarea)

- Rama issue: **votaciones-i###** (id tarea)

- Rama test: **votaciones-t###** (id tarea)

- Rama hotfix : **votaciones-h###** (id hotfix)

### Commit

Todos los commits que se realicen para nuestro subsistema seguirán el siguiente formato que consta de un título y una descripción, ambos separados por una línea en blanco:

_**votaciones ### - Título de la tarea** ó **votaciones- h### - Título del hotfix**._, y así para cada tipo de rama que se ha commiteado.

_Esta tarea/hotfix ..._