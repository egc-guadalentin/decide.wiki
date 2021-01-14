# TIENES COMENTARIOS TODO EN EL MARKDOWN
## Visión global del proceso de desarrollo
Tanto las tareas de desarrollo elegidas por el equipo de trabajo, como las incidencias puestas por otros módulos a nuestro subsistema, han seguido un mismo proceso de desarrollo definido por los coordinadores en las partes comunes y por el grupo de trabajo en las partes específicas a nuestro módulo. A continuación se expone este proceso, usando como ejemplo una de las incidencias creadas en nuestro submódulo, la [#268](https://github.com/egc-guadalentin/decide/issues/268).

### Publicación de la incidencia
Las incidencias pueden ser publicadas por el coordinador del grupo o por otros módulos. La incidencia elegida como ejemplo es una incidencia interna, por lo que ha sido creada por el coordinador de postprocesado, usando la plantilla de gestión de incidencias especificada en la sección de gestión de incidencias.

<img src="https://i.imgur.com/f6AUTru.png" title="Incidencia 268" />

Para cada incidencia, se detalla una descripción del problema, las necesidades del subsistema y propuestas de mejora relacionadas con la incidencia.

<!-- TODO: Explicar la asignación de tareas y qué hacer si una tarea no se acaba a tiempo/si la persona asignada desaparece -->

A continuación, esta incidencia es asignada, en este caso a [Jorge Raposo Díaz](https://github.com/jorrapdia). Por último, a esta incidencia se le añaden etiquetas que identifican el estado de la incidencia, el tipo de incidencia y la prioridad de la misma. Concretamente, esta incidencia tiene como estado _abierta_, una prioridad _alta_ y es de tipo _resolución error_.

La herramienta usada para la publicación y gestión de incidencias es GitHub, a través de su funcionalidad para crear proyectos con tableros Kanban, como puede observarse en la siguiente imagen.

<img src="https://i.imgur.com/e8qftet.png" title="Tablero Kanban" />

Las incidencias no contemplan únicamente incrementos funcionales y resolución de errores; también pueden crearse para tareas de documentación y desarrollo de pruebas.

### Preparación del entorno de trabajo e implementación de la incidencia
En el caso de que el entorno de desarrollo esté preparado, la única tarea que se debe realizar antes de implementar es crearnos una rama de feature, siguiendo la política de ramas definida para nuestro grupo. Concretamente, la rama que Jorge creó para la implementación de esta incidencia es [postprocesado-#268](https://github.com/egc-guadalentin/decide/tree/postprocesado-%23268). El siguiente paso es obtener la rama creada en nuestro entorno local de trabajo, para poder trabajar. En este caso, el cambio implementado por Jorge consistió en cambiar el nombre de los parámetros del JSON que guardan los datos sobre los votos de las personas con género masculino y las personas con género femenino, ya que el nombre de los mismos fue cambiado por el módulo de votaciones de ``votes_men`` a ``votes_masc`` y de ``votes_women`` a ``votes_fem``, por lo que hubo que adaptar el código para procesar correctamente estos datos.

Una vez realizada la implementación, se deben actualizar las pruebas unitarias en base a los cambios realizados, para adaptarlos y evitar que fallen. Seguidamente, se deben ejecutar las pruebas para comprobar que la adaptación se ha realizado correctamente y que la implementación realizada no ha introducido un _bug_ en nuestro módulo, lo cual se realiza con el comando ``python manage.py test postproc``.

<!-- TODO: Qué hacer si fallan los tests, por cualquier razón, o si se sube sin hacer tests -->

Si las pruebas se ejecutan sin fallos, la funcionalidad está lista para ser subida al repositorio. Para ello, se realizará un _commit_ siguiendo la política de _commits_ del equipo de trabajo y se subirá a la rama de feature.

Para la implementación, nuestro equipo usa la herramienta [PyCharm](https://www.jetbrains.com/es-es/pycharm/), un IDE de Python desarrollado por JetBrains. Para la obtención de la rama y la realización del commit y la subida al repositorio se utiliza el cliente de Git [GitKraken](https://www.gitkraken.com/). Por último, para el despliegue local de la aplicación _decide_, nuestro equipo usa dos entornos distintos, dependiendo de las preferencias de los miembros del equipo: VirtualBox con Ubuntu Server 20.04 o WSL2.

### Gestión de ramas e integración continua
Cada commit que se realiza al repositorio provoca una ejecución de los servicios de integración continua existentes en el repositorio. 

### Publicación de una nueva versión
### Despliegue
### ¿Y si se descubre que la implementación falla una vez está en producción?