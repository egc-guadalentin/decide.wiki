Para implementar integración continua en el proyecto se han estudiado las diversas técnicas posibles que se podían implementar y las herramientas que se podían utilizar para ello.  

Finalmente, se ha decidido implementar un sistema de integración continua que permitiera ejecutar el pipeline definido en el repositorio por cada push o pull a este, realizando una build que procesa todos los tests del proyecto y los ejecuta, y que ha sido **Travis-CI** y otro sistema de integración continua que permitiera realizar un análisis continuo de código y aportar datos acerca de distintos factores de calidad de los que dispone el proyecto, para lo cual se ha optado por implementar la herramienta **Codacy**.

Con ello, se han cubierto diferentes principios de la integración continua, cómo son mantener un repositorio único para todos los grupos, automatizar los builds o hacer que sean auto-testeables.

Respecto a la herramienta Travis-CI, se ha configurado de forma que cada vez que se hace pull o push del repositorio se ejecuten las pruebas del proyecto, de forma que continuamente se esté comprobando si las pruebas funcionan correctamente. 

Esta herramienta, tras terminar de ejecutar las pruebas, se ha configurado para que envíe a los coordinadores de la asignatura un correo electrónico indicando el estado que se ha obtenido en el build, ya sea satisfactorio o no. Además soporta la ejecución de pruebas con Selenium.

Este es el [enlace](https://www.travis-ci.com/github/egc-guadalentin/decide) al repositorio de la asignatura en la herramienta.