# Gestión de liberaciones, despliegue y entregas

En este apartado se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto decide-full-guadalentín-visualización.
Para la gestión de liberaciones, despliegue y entregas hemos decidido coordinarnos la organización Full-Guadalentín completa y realizar un único despliegue de la aplicación en producción. El despliegue del sistema se hará de forma automática cuando en la rama `Master` del repositorio se detecte algún cambio. Para ello, haremos uso de herramientas de automatización de builds como Travis.

## Proceso definido para las liberaciones 

Las liberaciones son iteraciones de software implementables que se empaquetan y distribuyen con el objetivo de que la utilicen otras personas. 
Estas liberaciones se basan en los [tags](https://docs.github.com/en/github/administering-a-repository/viewing-your-repositorys-releases-and-tags) de Git, que señalan un punto específico en el historial del repositorio. A partir de un tag, se crea una nueva liberación.

![GIT BRANCH](https://ibb.co/FV2FB9R)

Una liberación siempre vendrá de la rama `master `del proyecto. El desarrollo de cada modulo se da lugar en ramas diferentes, que se integran posteriormente para unificar todos los cambios, mejoras y solución de errores. Para que un cambio importante o solución de error que se realice en una rama externa llegue a la rama `master`, se tiene que realizar un mergeo de esa rama con master.

Se puede acceder al histórico de tags y liberaciones de nuestro repositorio a través del siguiente [enlace](https://github.com/egc-guadalentin/decide/releases).

Estas liberaciones se contienen en un entorno integración continúa. Con herramientas como [Travis CI](https://travis-ci.org/) se detectarán cambios en la rama `master `y desplegará el sistema en Heroku el cual se encargará de mantener el proyecto disponible para todo el mundo.

## Licencia de software

El proyecto decide-full-guadalentín-visualización hereda su licencia del proyecto [EGCETSII/decide](https://github.com/EGCETSII/decide), ya que es un fork del mismo. Este protecto usa la licencia [AGPL-3.0 License](https://github.com/EGCETSII/decide/blob/master/LICENSE). Esto implica que cualquier proyecto que use código de este debe poner a disposición el código fuente completo bajo esta misma licencia.
De esta forma, la licencia que usa decide-full-guadalentín-visualización también es _GNU Affero General Public License v3.0_

Este tipo de licencia copyleft tiene, entre otras, las siguientes condiciones a destacar:
* Poner a disposición el código fuente completo del proyecto y las modificaciones
* Deben conservarse los avisos de derechos de autor y licencias. 
* Los contribuyentes proporcionan una concesión expresa de derechos de patente. 
* En caso de  proporcionar un servicio a través de una red, el código fuente completo debe estar disponible.
* Se permite el uso privado y comercial
* Se permite la distribución y modificación del código bajo las mismas condiciones de licencia.

## Proceso definido para el despliegue
Aunque decide se contiene en un entorno de integración continua, el despliegue la aplicación decide se puede realizar en varios entornos. 

### Despliegue en local
Para el despliegue en local se usarán equipos con sistema operativo Linux. También es posible ejecutarlo con [Windows Subsystem for Linux](https://es.wikipedia.org/wiki/Windows_Subsystem_for_Linux).  Es necesario seguir la siguiente [guía](https://docs.microsoft.com/es-es/windows/python/web-frameworks) para preparar el entorno WSL.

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

### Despliegue en máquinas virtuales.
De forma análoga, es posible desplegar decide en una máquina virtual. Es importante abrir los puertos correspondientes en la máquina virtual para permitir el acceso a la aplicación.
También es posible hacer uso de Vagrant y Ansible.
### Despliegue en contenedores
Otra forma de desplegar decide es haciendo uso de contenedores. Es posible ejecutar decide con Docker o [Podman](https://podman.io/).
De forma análoga al despliegue en local, se puede seguir el apartado “Ejecutar con docker” en el fichero [README.md](https://github.com/egc-guadalentin/decide/blob/master/requirements.txt)para hacer el despliegue mediante contenedores.
Es necesario tener instalado [Docker](https://docs.docker.com/get-docker/)en Windows, Linux o Mac para ejecutar decide en contenedores siguiendo las instrucciones del proyecto. Las instrucciones para instalar en Ubuntu 20.04 se pueden encontrar en la [wiki de EGC](https://1984.lsi.us.es/wiki-egc/index.php/Despliegue_de_aplicaciones:_Contenedores):

> Desinstalamos versiones antiguas:

`sudo apt-get remove docker docker-engine docker.io containerd runc`


> Instalamos dependencias

`sudo apt-get update`


`sudo apt-get install \`
    `apt-transport-https \`
    `ca-certificates \`
    `curl \`
    `gnupg-agent \`
    `software-properties-common`


> Instalamos llave de cifrado

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`


> Añadimos el repositorio

`sudo add-apt-repository \`

   `"deb [arch=amd64] https://download.docker.com/linux/ubuntu \`

   `$(lsb_release -cs) \`

   `stable"`


> Instalamos docker

`sudo apt-get update`

`sudo apt-get install docker-ce docker-ce-cli containerd.io`


> Instalamos docker-compose

`sudo apt-get install docker-compose`


> Añadimos nuestro usuario al grupo docker

`sudo usermod -aG docker $USER`
