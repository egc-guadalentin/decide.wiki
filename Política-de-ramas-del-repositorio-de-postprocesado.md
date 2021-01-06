En el [tablero del proyecto de Postprocesado](https://github.com/egc-guadalentin/decide/projects) se organizarán las tareas con el título de la tarea. Su identificador corresponderá con el identificador de la issue asociada. Para la corrección de errores también se abrirán tareas en el tablero con título **Hotfix - Título del hotfix**.

Nuestra rama principal, que tomaremos como rama master/release es la rama **postprocesado**. A partir de ella se crea la rama **postprocesado-dev** para la implementación de las funcionalidades. Cada una de las funcionalidades dispondrá de una rama propia con nombre **postprocesado-###**, siendo ### el identificador numérico de la issue asociada a la tarea; por ejemplo, si el identificador es 5, la rama tendrá como nombre _postprocesado-#5_. Estas ramas se crearán a partir de **postprocesado-dev** y se integrarán en la misma. Por último, se crearán ramas para corrección de bugs a partir de la rama postprocesado. Estas se llamarán **postprocesado-hotfix-###**, siendo ### el identificador numérico de la issue asociada. Las incidencias que sean creadas por otros equipos serán implementadas en una rama propia con el nombre **postprocesado-\<nombre equipo solicitante\>-###**, siendo siendo ### el identificador numérico de la issue asociada a la incidencia.

### Resumen

- Rama release : **postprocesado-x.x.x** (identificador de versión)

- Rama develop : **postprocesado-dev**

- Rama tareas implementación : **postprocesado-###** (ID de la issue asociada a la tarea)
  
- Rama hotfix : **postprocesado-hotfix-###-x.x.x** (ID de la issue asociada al hotfix, identificador de versión)

- Rama incidencias de otros equipos: **postprocesado-\<nombre equipo solicitante\>-###** (ID de la issue asociada a la incidencia)

### Commit

Todos los commits que se realicen para nuestro subsistema seguirán el siguiente formato que consta de un título y una descripción, ambos separados por una línea en blanco:

_**postprocesado - ### - Título de la tarea** o **postprocesado - hotfix-### - Título del hotfix**._

_Esta tarea/hotfix ..._