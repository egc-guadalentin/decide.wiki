# Gestión de liberaciones, despliegue y entregas

En este apartado se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto decide-full-guadalentin-votaciones.
Pese a formar parte de la coordinación Full-Guadalentín en un inicio se planteó el proceso de realizar una liberación funcional o despliegue de forma única y común para todos los equipos coordinados. Tras varias reuniones y preguntar aseveración a los tutores de la asignatura se ha decidido que cada subsistema realice su propio despliegue para evitar complicaciones de cara a futuras defensas. El despliegue del sistema se hará en la rama **votaciones-heroku** del repositorio, rama decidida por los miembros del equipo para evitar hacer commits innecesarios sobre la rama master. Pese a ello, dicha rama debe contener todos los cambios y las últimas novedades para que el despliegue esté lo más completo posible

## Proceso definido para las liberaciones 

Las liberaciones son iteraciones de software implementables que se empaquetan y distribuyen con el objetivo de que la utilicen otras personas. 
Estas liberaciones se basan en los [tags](https://docs.github.com/en/github/administering-a-repository/viewing-your-repositorys-releases-and-tags) de Git, que señalan un punto específico en el historial del repositorio. A partir de un tag, se crea una nueva liberación.

Una liberación siempre vendrá de la rama **votaciones-heroku** del proyecto. El desarrollo de cada modulo se da lugar en ramas diferentes, que se integran posteriormente para unificar todos los cambios, mejoras y solución de errores. Para que un cambio importante o solución de error que se realice en una rama externa llegue a la rama `master`, se tiene que realizar un mergeo de esa rama con master.

Se puede acceder al histórico de tags y liberaciones de nuestro repositorio a través del siguiente [enlace](https://github.com/egc-guadalentin/decide/releases).

Estas liberaciones se contienen en un entorno integración continúa. Con herramientas como [Travis CI](https://travis-ci.org/) se detectarán cambios en la rama `master `. Posteriormente habrá que desplegar el sistema en Heroku el cual se encargará de mantener el proyecto disponible para todo el mundo.

## Licencia de software

El proyecto decide-full-guadalentín-visualización hereda su licencia del proyecto [EGCETSII/decide](https://github.com/EGCETSII/decide), ya que es un fork del mismo. Este protecto usa la licencia [AGPL-3.0 License](https://github.com/EGCETSII/decide/blob/master/LICENSE). Esto implica que cualquier proyecto que use código de este debe poner a disposición el código fuente completo bajo esta misma licencia.
De esta forma, la licencia que usa decide-full-guadalentin-votaciones también es _GNU Affero General Public License v3.0_

Este tipo de licencia copyleft tiene, entre otras, las siguientes condiciones a destacar:
* Poner a disposición el código fuente completo del proyecto y las modificaciones
* Deben conservarse los avisos de derechos de autor y licencias. 
* Los contribuyentes proporcionan una concesión expresa de derechos de patente. 
* En caso de  proporcionar un servicio a través de una red, el código fuente completo debe estar disponible.
* Se permite el uso privado y comercial
* Se permite la distribución y modificación del código bajo las mismas condiciones de licencia.

## Proceso definido para el despliegue
Aunque decide se contiene en un entorno de integración continua, el despliegue la aplicación decide se puede realizar en varios entornos. A continuación se va a detallar las distintas formas de desplegar la aplicación, ya sea en local, mediante contenedores como docker o en remoto empleando Heroku.

### Despliegue en local
Para el despliegue en local se usarán equipos con sistema operativo Linux. También es posible ejecutarlo con [Windows Subsystem for Linux](https://es.wikipedia.org/wiki/Windows_Subsystem_for_Linux).  Es necesario seguir la siguiente [guía](https://docs.microsoft.com/es-es/windows/python/web-frameworks) para preparar el entorno WSL. Además dicha virtualización también fue realizada sobre un entorno de desarrollo sobre MacOS, aunque el proceso seguido para alcanzar los resultados fue bastante similar al de Windows.

Para ejecutar decide, se debe cumplir una serie de requisitos recogidos en el fichero [requirements.txt](https://github.com/egc-guadalentin/decide/blob/master/requirements.txt). Los requisitos principales son contar con Python 3 y Django. Es preferible trabajar con entornos virtuales de Python ya que eso ayuda al desarrollo a la hora de pasar a diferentes ramas, ya que algunas ramas pueden tener requisitos de paquetes diferentes al `main `en algunos momentos del desarrollo.

Para desplegar decide en local, se debe seguir el apartado “Configurar y ejecutar el proyecto” en el fichero [README.md](https://github.com/egc-guadalentin/decide/blob/master/requirements.txt) de la liberación correspondiente.
Previamente debemos haber instalado una base de datos en nuestro equipo para que la aplicación funcione correctamente.
Para crear una base de datos con postgres se deben seguir los siguientes pasos:

`sudo su -postgres`

`psql-c "createuserdecide with password'decide'"`

`psql-c "createdatabasedecide ownerdecide"`

Se debe crear un fichero local_settings.py que contenga la información de la base de datos que acabamos de crear. También hay que tener en cuenta que la URL de la base de datos será localhost en este fichero.
Tras esto, el primer paso antes de ejecutar decide sería hacer las migraciones con el fichero manage.py contenido en la carpeta decide, y posteriormente crear el superusuario.

`python3 ./manage.py migrate`

`python3 ./manage.py makemigrations`

`python3 ./manage.py createsuperuser`


Tras estos pasos podemos lanzar decide en local como cualquier aplicación de django:

`python3 ./manage.py runserver`

### Despliegue en contenedores
Otra forma de desplegar decide es haciendo uso de contenedores. Es posible ejecutar decide con Docker o [Podman](https://podman.io/).
De forma análoga al despliegue en local, se puede seguir el apartado “Ejecutar con docker” en el fichero [README.md](https://github.com/egc-guadalentin/decide/blob/master/requirements.txt)para hacer el despliegue mediante contenedores.
Es necesario tener instalado [Docker](https://docs.docker.com/get-docker/)en Windows, Linux o Mac para ejecutar decide en contenedores siguiendo las instrucciones del proyecto. Las instrucciones para instalar en Ubuntu 20.04 se pueden encontrar en la [wiki de EGC](https://1984.lsi.us.es/wiki-egc/index.php/Despliegue_de_aplicaciones:_Contenedores):

> Desinstalamos versiones antiguas:

`sudo apt-get remove docker docker-engine docker.io containerd runc`


> Instalamos dependencias

`sudo apt-get update`

`sudo apt-get install \apt-transport-https \ca-certificates \curl \gnupg-agent \software-properties-common`

> Instalamos llave de cifrado

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`


> Añadimos el repositorio

`sudo add-apt-repository \"deb [arch=amd64] https://download.docker.com/linux/ubuntu \$(lsb_release -cs) \stable"`


> Instalamos docker

`sudo apt-get update`

`sudo apt-get install docker-ce docker-ce-cli containerd.io`


> Instalamos docker-compose

`sudo apt-get install docker-compose`


> Añadimos nuestro usuario al grupo docker

`sudo usermod -aG docker $USER`

Finalmente y una vez modificados los ficheros de la carpeta docker de decide (docker-compose.yml, docker-settings.py y por supuesto el Dockerfile), se procede a hacer un docker compose que permite crear unos contenedores para correr la aplicación. Posteriormente, se puede acceder perfectamente a la aplicación mediante localhost:8000 y estará completamente funcional desplegada por docker, consumiendo muchos menos recursos que mediante máquinas virtuales.

Pese a no ser necesarios, los contenedores propios del despliegue de docker generados, han sido commiteados mediante docker container commit a docker hub bajo el repositorio de [marjimhar/decide_guadalentin](https://hub.docker.com/r/marjimhar/decide_guadalentin). Aquí se pueden ver las diversas imágenes que pueden hacerse pull desde cualquier entorno con docker instalado.

Una vez traída las imágenes, debería ser posible correrlas mediante docker run, aunque si se ha realizado el docker compose en local y los contenedores han seguidos almacenados en el entorno de desarrollo, se puede emplear docker start para volver a lanzarlos y seguir utilizándolos desplegados por docker.

### Despliegue en la nube
Para el despliegue en la nube, hemos usado la herramienta [Heroku](https://devcenter.heroku.com/articles/heroku-cli#download-and-install), ya que es una plataforma como servicio (PaaS) que nos permite desplegar facilmente. La herramienta nos permite desplegar la aplicación desde cualquier rama de Git. En nuestro caso, se ha hecho un despliegue de la rama de votaciones para probar el funcionamiento antes de hacer el despliegue de la rama **votaciones-heroku**. Gracias a la integración con [GIT](https://devcenter.heroku.com/articles/git) es fácil desplegar los cambios realizados en decide.
Las liberaciones que se envían a Heroku deben haber pasado todos los test de [Travis](https://docs.travis-ci.com/user/for-beginners)y Codacy.


Se puede acceder a la aplicación desplegada desde el siguiente enlace: [http://decide-guadalentin-votaciones.herokuapp.com/](http://decide-guadalentin-votaciones.herokuapp.com/)

El procedimiento para realizar el despliegue con Heroku puede encontrarse en la Wiki de EGC. Es necesario disponer de una cuenta gratuita de Heroku para desplegar la aplicación.

Una vez cubiertos todos los requisitos de las guías, el despliegue se realiza desde Heroku CLI con el siguiente comando:

`git push heroku votaciones-heroku:master`

El primer paso una vez se despliega la aplicación en Heroku es crear un super usuario con el que poder acceder a la consola de administración. Esto se consigue con el siguiente comando:

`heroku run  -a YOUR APP NAME "sh -c 'cd decide && python manage.py createsuperuser'"`

Tras esto, la aplicación está desplegada en la url que hemos creado para el proyecto en Heroku. El siguiente paso sería acceder a la URL y loguearse con el super usuario que acabamos de crear.

## Proceso definido para las entregas
Las entregas han sido establecidas por el profesorado del departamento de lenguajes y sistemas informáticos de la universidad de Sevilla, siendo las fechas y objetivos de las mismas los siguientes:

* **M0**	Inscripción de los equipos	        _30 de Octubre_
* **M1**	Sistema funcionando con incremento	_6 de Noviembre_
* **M2**	Seguimiento	                        _7 de Enero_
* **M3**	Entrega y defensa de proyectos	        _Semana del 18 de enero_
* **M4**	Mejoras	                                _5 de  Febrero_

Tanto para la entrega M3 y M4 se entrega una liberación funcional extraída del [repositorio](https://github.com/egc-guadalentin/decide) del proyecto egc-guadalentón-decide, junto con la documentación del proyecto y la aplicación decide desplegada tanto en local, en los portátiles de los integrantes, como en la nube, pudiendo acceder desde cualquier navegador.


### Política de nombrado e identificación de los entregables
En caso de hacer una entrega distinta al M3, porque el equipo decida presentarse a la misma, la liberación funcional deberá ser nombrada con el nombre del entregable concreto al que se presenta, en concreto M4.
