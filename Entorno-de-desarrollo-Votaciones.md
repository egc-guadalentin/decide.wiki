## Entorno de desarrollo Votaciones

En primer lugar debemos distinguir entre el entorno común para todos los grupos que formamos la organización Guadalentín y el entorno de desarrollo específico del guadalentín-votaciones.

Comencemos por el entorno de desarrollo común.

### Entorno común en Django 

En este entorno se han integrado todos los subsistemas de Guadalentín incluyendo nuevas funcionalidades y mejoras de usabilidad. Nuestro equipo se ha encargado del subsistema de votaciones.

Este proyecto se puede correr bajo distintos sistemas operativos y sea bajo el uso de máquinas virtuales o sistemas linux nativos. En nuestro caso detallaremos el uso bajo Windows usando una máquina virtual ya que la mayoría del equipo ha seguido esta configuración, en nuestro caso se ha levantado un entorno linux  con Oracle VM Virtual Box y nos hemos conectado al mismo con PuTTY.

La base de este proyecto es Python y lo usaremos como principal lenguaje de programación. Supondremos que el código se encuentra descargado desde el repositorio de GIT y localizado el sistema de archivos de nuestro sistema operativo.

El primer paso será crear el entorno virtual desde el PuTTY.:

`python3 -m venv yourvirtualenvironmentname `

En este punto tendremos un entorno virtual creado. Lo siguiente será activarlo situándonos dentro de este y escribiendo:

`source bin/activate`

Una vez que el entorno esté activado, podemos instalar los requisitos  
necesarios para el proyecto. Nos situaremos en el directorio donde se encuentra el archivo "requeriments.txt" y lo instalaremos:

`pip install -r requirements.txt`


Todos los requisitos necesarios para que funcione el proyecto son los siguientes: 

* Django==2.0
* pycryptodome==3.6.6
* djangorestframework==3.7.7
* django-cors-headers==2.1.0
* requests==2.18.4
* django-filter==1.1.0
* psycopg2-binary==2.8.4
* psycopg2==2.8.4
* django-rest-swagger==2.2.0
* coverage==4.5.2
* django-nose==1.4.6
* jsonnet==0.12.1
* django-admin-rangefilter==0.6.3

 
Una vez que los requisitos estén instalados, tendremos que crear una base de datos local. Es importante que la creemos siguiendo lo definido en el fichero local_settings.py. Este fichero debe estar creado y cumplimentado antes de ejecutar las siguientes instrucciones. Debemos de recordar la configuración de postgres incluida en el fichero en la zona de “DATABASES”.

Lo haremos ejecutando lo siguiente:

`sudo su - postgres `

`psql-c "create user decide with password 'decide'" `

`psql-c "create database decide owner decide"  `

`psql-c "ALTER ROLE decide CREATEDB"  `

`psql-c "ALTER USER decide CREATEDB"  `

`exit `
 
Nuestra base de datos está lista para la creación del superusuario para decide y realizar las migraciones correspondientes. Para esto nos situaremos donde se encuentra manage.py y ejecutando lo siguiente: 
 
`python3 ./manage.py createsuperuser `

`python3 ./manage.py makemigrations  `

`python3 ./manage.py migrate `

Una vez terminen las migraciones tendríamos todos los requisitos necesarios para correr el proyecto. Lo haremos usando el siguiente comando: 
 
`python3 ./manage.py runserver`












A Continuación detallaremos los distintos entornos de desarrollo utilizados por los distintos miembros del equipo así como las herramientas usadas en cada caso:

### Entorno de desarrollo utilizado 

El equipo ha usado distintos sistemas operativos a la hora realizar el desarrollo, 2 integrantes han usado Linux, 1 ha usado Mac y los 3 restantes han usado Windows.

En cuanto a los IDE’s usados la mayoría del equipo ha usado Visual Studio Code, lanzando el proyecto de forma nativa o usando PuTTY. Aunque también se ha usado PyCharm junto con PuTTY por un miembro del equipo. Además parte del equipo ha usado el entorno de https://github.com/ para realizar los mergeos e integraciones correspondientes.

En cuanto a la gestión del código se han usado distintas herramientas para gestionar los flujos del trabajo, para las tareas más básicas se ha usado la consola de comandos. Para realizar comparaciones de código y estado de las distintas ramas del repositorio se han usado tanto GitHub Desktop como GitKraken. Para la gestión del trabajo https://github.com/ 

Además hemos usado distintos editores de texto plano, principalmente VIM, notepad++ y el bloc de notas nativo del sistema operativo. Se han usado distintos navegadores web para la realización del proyecto, mencionaremos Google Chrome, Opera y Mozilla Firefox como los navegadores más usados en la ejecución del proyecto software.

En cuanto a las comunicaciones hemos usado Disord como eje central de las mismas. Esta herramienta nos ha permitido tanto tener reuniones de control como realizar Pair Programming lo cual nos ha ayudado mucho a la hora de evitar bloqueos y pérdidas de tiempo. También hemos usado esta herramienta para mantener reuniones con los otros equipos. así como para aclarar dudas e inquietudes.

Además hemos usado Whatssap tanto en su versión de escritorio como en su versión para android e ios, esta herramienta ha tenido un uso menos formal principalmente para recordar hitos o noticias de interés para el proyecto.

### Versiones Software

Para finalizar nombraremos las versiones del software software principal utilizado en todo el proceso de ejecución del proyecto:

* Oracle VM Virtual Box 6.1
* PuTTY 0.74
* Visual Studio Code: 1.52.1
* PyCharm Community 2020.2.3
* Notepad ++ 7.9.1
* GitHub Desktop 2.6.2
* GitKraken 7.4.1
