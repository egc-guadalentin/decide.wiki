# TIENES COMENTARIOS TODO EN EL MARKDOWN
## Visión global del proceso de desarrollo
Tanto las tareas de desarrollo elegidas por el equipo de trabajo, como las incidencias puestas por otros módulos a nuestro subsistema, han seguido un mismo proceso de desarrollo definido por los coordinadores en las partes comunes y por el grupo de trabajo en las partes específicas a nuestro módulo. A continuación se expone este proceso, usando como ejemplo una de las incidencias creadas en nuestro submódulo, la [#292](https://github.com/egc-guadalentin/decide/issues/292).

### Publicación de la incidencia
Las incidencias pueden ser publicadas por el coordinador del grupo o por otros módulos. La incidencia elegida como ejemplo es una incidencia interna, por lo que ha sido creada por el coordinador de postprocesado, usando la plantilla de gestión de incidencias especificada en la sección de gestión de incidencias.

<img src="https://imgur.com/HqKD5IU.png" title="Incidencia 292" />

Para cada incidencia, se detalla una descripción del problema, las necesidades del subsistema y propuestas de mejora relacionadas con la incidencia.

_TODO: Explicar la asignación de tareas y qué hacer si una tarea no se acaba a tiempo/si la persona asignada desaparece_

A continuación, esta incidencia es asignada, en este caso a [Daniel Sánchez Baleyrón](https://github.com/danimilles). Por último, a esta incidencia se le añaden etiquetas que identifican el estado de la incidencia, el tipo de incidencia y la prioridad de la misma. Concretamente, esta incidencia tiene como estado _abierta_, una prioridad _alta_ y es de tipo _resolución error_.

La herramienta usada para la publicación y gestión de incidencias es GitHub, a través de su funcionalidad para crear proyectos con tableros Kanban, como puede observarse en la siguiente imagen.

<img src="https://i.imgur.com/e8qftet.png" title="Tablero Kanban" />

Las incidencias no contemplan únicamente incrementos funcionales y resolución de errores; también pueden crearse para tareas de documentación y desarrollo de pruebas.

### Preparación del entorno de trabajo e implementación de la incidencia
En el caso de que el entorno de desarrollo esté preparado, la única tarea que se debe realizar antes de implementar es crearnos una rama de feature, siguiendo la política de ramas definida para nuestro grupo. Concretamente, la rama que Daniel creó para la implementación de esta incidencia es [postprocesado-#292](https://github.com/egc-guadalentin/decide/tree/postprocesado-%23292). El siguiente paso es obtener la rama creada en nuestro entorno local de trabajo, para poder trabajar. En este caso, el cambio implementado por Daniel consistió en cambiar el nombre de los parámetros del JSON que guardan los datos sobre los votos de las personas con género masculino y las personas con género femenino, ya que el nombre de los mismos fue cambiado por el módulo de votaciones de ``votes_men`` a ``votes_masc`` y de ``votes_women`` a ``votes_fem``, por lo que hubo que adaptar el código para procesar correctamente estos datos.

Una vez realizada la implementación, se deben actualizar las pruebas unitarias en base a los cambios realizados, para adaptarlos y evitar que fallen. Seguidamente, se deben ejecutar las pruebas para comprobar que la adaptación se ha realizado correctamente y que la implementación realizada no ha introducido un _bug_ en nuestro módulo, lo cual se realiza con el comando ``python manage.py test postproc``.

_TODO: Qué hacer si fallan los tests, por cualquier razón, o si se sube sin hacer tests_

Si las pruebas se ejecutan sin fallos, la funcionalidad está lista para ser subida al repositorio. Para ello, se realizará un _commit_ siguiendo la política de _commits_ del equipo de trabajo y se subirá a la rama de feature.

Para la implementación, nuestro equipo usa la herramienta [PyCharm](https://www.jetbrains.com/es-es/pycharm/), un IDE de Python desarrollado por JetBrains. Para la obtención de la rama y la realización del commit y la subida al repositorio se utiliza el cliente de Git [GitKraken](https://www.gitkraken.com/). Por último, para el despliegue local de la aplicación _decide_, nuestro equipo usa dos entornos distintos, dependiendo de las preferencias de los miembros del equipo: VirtualBox con Ubuntu Server 20.04 o WSL2.

### Gestión de ramas e integración continua
Cada commit que se realiza al repositorio provoca una ejecución de los servicios de integración continua existentes en el repositorio. Nuestro repositorio _decide_ hace uso de los servicios de [Travis CI](https://travis-ci.com/) y de [Codacy](https://www.codacy.com/).

En primer lugar, Travis CI construye un entorno virtual preparado para arrancar el proyecto A continuación, se encarga de ejecutar todas las pruebas existentes en el sistema. Una vez ejecutadas, Codacy analiza el código fuente en busca de malos olores, problemas de seguridad y otras incidencias de código, además de usar el reporte de cobertura de código generado al ejecutar las pruebas para mostrar esta métrica.

Es fundamental asegurar que el proceso de integración continua se ha ejecutado correctamente sin fallos para poder distribuir la funcionalidad implementada al resto de grupos, moviendo el código de la funcionalidad a otras ramas. Por ello, antes de realizar _pull request_ alguna, es imperativo comprobar que el _build_ de Travis reporta que todas las pruebas han pasado satisfactoriamente. En el caso de la incidencia #292 no se pudo realizar este proceso porque la integración continua no estaba configurada correctamente aún en el repositorio.

En la siguiente imagen se puede observar la _pull request_ realizada por Daniel para incorporar su funcionalidad a la rama develop del módulo. Esta fue revisada por el coordinador e incorporada por Daniel.

<img src="https://imgur.com/s3YwD7R.png" title="Pull request 1" />

Después de comprobar con la integración continua que las pruebas pasan y la integridad del sistema no ha sido corrompida por la nueva funcionalidad, el código debe ser distribuido para el equipo de trabajo. Para ello, se realiza una _pull request_, de nuestra rama a la rama ``postprocesado-dev``. Se recomienda la _pull request_ porque permite revisar los cambios implementados antes de incorporar los cambios a la rama. El coordinador se encarga, una vez realizada la pull request, de revisar los cambios y resolver los conflictos junto con el desarrollador asignado. Finalmente, la funcionalidad se incorpora a la rama ``postprocesado-dev``.

<img src="https://imgur.com/7DP48UU.png" title="Pull request 2" />

En el momento en el que el equipo de trabajo considere que hay un incremento funcional desarrollado en ``postprocesado-dev`` suficiente, o si un coordinador de otro grupo lo solicita, se realizará una _pull request_ para incorporar los cambios realizados por nuestro módulo en la rama ``develop`` global. Esta _pull request_ se realizará desde la rama ``postprocesado``, por lo que habrá que realizar una pull request previa desde ``postprocesado-dev`` a ``postprocesado``. Otro coordinador revisará el código y solucionará los conflictos con el coordinador que ha publicado la _pull request_. Finalmente, la funcionalidad se incorpora a la rama ``develop``.

<img src="https://imgur.com/6MAu8S7.png" title="Pull request 3" />

### Publicación de una nueva versión

### Despliegue
_A completar cuando se defina la política de despliegue_
### ¿Y si se descubre que la implementación falla una vez está en producción?
