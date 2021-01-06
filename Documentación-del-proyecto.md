# Gestión del código fuente
La tecnología de gestión de repositorios que se usará para el seguimiento y control del código será Git, y el repositorio se alojará en GitHub ([Decide Guadalentin](https://github.com/egc-guadalentin/decide)). Este repositorio contendrá el proyecto sobre el que trabajaremos todos los grupos. <br>
<br>
El proceso que seguiremos para la gestión de las ramas será GitFlow adaptado a las particularidades del proyecto. Contaremos con cinco tipos de ramas, la rama **master**, la rama **develop**, las ramas de funcionalidad (**feature**), las ramas de parches (**hotfix**) y las ramas de versionado (**release**):
* La rama **[master](https://github.com/egc-guadalentin/decide/tree/master)** contendrá las versiones estables del proyecto. Todo commit que hagamos a esta rama debe ser estable y estar listo para su despliegue y puesta en producción. Únicamente se subirán cambios a esta rama en caso de el lanzamiento de una nueva versión, cuyo commit será resultado de la incorporación de la correspondiente rama release.
* En cuanto a la rama **develop**, habrá una común a todo el **[proyecto](https://github.com/egc-guadalentin/decide/tree/postprocesado-dev)**, y una para cada uno de los **[módulos](https://github.com/egc-guadalentin/decide/tree/postprocesado-dev)**. En esta rama estará el código en desarrollo de la siguiente versión del proyecto. En ellas se incluirán cada una de las nuevas características que se vayan desarrollando para la siguiente versión del proyecto. Cada grupo subirá sus funcionalidades acabadas a la rama **develop** de su grupo y posteriormente se incorporará el código a la **develop** común a todo el proyecto.
* Las ramas feature 
<br><br>
-hablar de que mergea el cordinador
-solucion de conflictos
-cuando comits
-como comits