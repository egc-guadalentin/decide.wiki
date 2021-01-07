# Decide-Full-Guadalentin-Usabilidad

* Grupo 1
* Curso escolar: 2020/2021
* Asignatura: Evolución y gestión de la configuración
* Milestone en el que se entrega la documentación: M3/M4

## Miembros del equipo: escala de 1 al 10 con el esfuerzo hecho en el proyecto (10 mayor implicación, 1 menor implicación)

* [Díaz Fernández, Marta](https://github.com/mardiafer13)
* [Ferández González, Marco Antonio](https://github.com/marfergon23)
* [Marín Serrano, María](https://github.com/Seelenfur)
* [Parras Moreno, Alberto](https://github.com/albparmor2)
* [Romero Romo, Moisés](https://github.com/moiromrom)
* [Sánchez León, Sergio](https://github.com/sersanleo)

## Enlaces de interés:

* [Repositorio de código](https://github.com/egc-guadalentin/decide)
* [Sistema desplegado]()
* Cualquier otro enlace de interés

## Resumen ejecutivo (800 palabras aproximadamente) - 641 palabras actuales

### Indicadores del proyecto

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| [Díaz Fernández, Marta](https://github.com/mardiafer13)  | HH  | XX  | YY  | ZZ  | 6  | **Editar css actual** y **Editar css para daltónicos** según los estudios de accesibilidad  |
| [Ferández González, Marco Antonio](https://github.com/marfergon23)  | HH  | XX  | YY  | ZZ  | 4  | **Implementar ventanas emergentes** de alertas y confirmaciones para incrementar la usabilidad  |
| [Marín Serrano, María](https://github.com/Seelenfur)  | HH  | XX  | YY  | ZZ  | 8  | **Implementar vista home**, para dirigir al usuario a esta vista cuando abran la web e **Implementar nuevo menu** que contenga el logo para navegar fácilmente a home desde cualquier vista de la web  |
| [Parras Moreno, Alberto](https://github.com/albparmor2)  | HH  | XX  | YY  | ZZ  | 4  | **Asegurar que las vistas son legibles por ordenador**, añadiendo una vista para ayudar a los usuarios a usar este lector  |
| [Romero Romo, Moisés](https://github.com/moiromrom)  | HH  | XX  | YY  | ZZ  | 4  | **Cambio del tamaño de la letra** para incrementar la accesibilidad a usuarios con problemas de visión  |
| [Sánchez León, Sergio](https://github.com/sersanleo)  | HH  | XX  | YY  | ZZ  | 7  | **Implementar atributo estilo en los usuarios** para guardar si un usuario es daltónico o no, **Editar vista home** añadiendo el contenido, botones y enlaces necesarios e **Implementar selección automática de estilo en todas las páginas** dependiendo del nuevo atributo |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:
* Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
* LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
* Test: solo contar los test realizados por el equipo nuevos
* Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo
* Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

#### Herramientas usadas para medir los indicadores:
* **Github** para medir la cantidad de aportaciones al código y las tareas de cada miembro del equipo.
* **Clockify** para medir el tiempo empleado en cada tarea y en total por cada miembro del equipo.

### Integración con otros equipos
Nos hemos integrado con otros cuatro equipos, pues hemos optado por intentar sacar la mayor nota y ponernos a prueba a nosotros mismos. Estos cuatro equipos son los siguientes:

* [Decide-Full-Guadalentin-Votacion](https://github.com/egc-guadalentin/decide/wiki/M%C3%B3dulo-votaciones): implementan nuevos tipos de votaciones para el sistema Decide, como votaciones de múltiples respuestas y votaciones en las que enumerar la preferencia de las opciones.
* [Decide-Full-Guadalentin-Postprocesado](https://github.com/egc-guadalentin/decide/wiki/M%C3%B3dulo-de-Postprocesado): breve descripción de la integración
* [Decide-Full-Guadalentin-Cabina](https://github.com/egc-guadalentin/decide/wiki/M%C3%B3dulo-cabina-de-votaci%C3%B3n): crean unas vistas donde los usuarios acceden para ver las votaciones y participar en ellas. Se accede a la cabina de votación desde la vista "home" creada por nuestro equipo.
* [Decide-Full-Guadalentin-Visualizacion](): muestran los resultados de las votaciones realizadas. Se accede a la visualización de resultados desde la vista "home" creada por nuestro equipo.

En cuanto a la integración de los miembros del equipo, hemos estado todos en comunicación. Para hacer más ameno esta comunicación, cada equipo ha elegido a uno de ellos como coordinador, para reunirse con el resto de coordinadores de una a dos veces a la semana para facilitar la integración y estar todos al día del avance de cada equipo.

#### Herramientas usadas para la integración:
* **Slack** para la comunicación entre todos los miembros del equipo.
* **Discord** para las reuniones entre coordinadores y las reuniones de nuestro equipo.
* **Whatsapp** para comunicación más urgente o fluida entre coordinadores y entre los miembros de nuestro equipo.
* **Github** para la integración del código entre equipos.

#### Lecciones aprendidas:
* Es muy complicado integrar el trabajo de 30 personas, sobre todo cuando trabajan en grupos independientes en los que cada uno busca su propio beneficio.
* Para que un trabajo de integración funcione, todos los miembros deben cooperar y estar de acuerdo. Es importante buscar el bien común para que el resultado final sea bueno.
* Es muy importante tener claro qué va a hacer cada equipo desde el primer momento para que no se pisen las tareas.

## Descripción del sistema (1.500 palabras aproximadamente)
se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

## Visión global del proceso de desarrollo (1.500 palabras aproximadamente)
Debe dar una visión general del proceso que ha seguido enlazándolo con las herramientas que ha utilizado. Ponga un ejemplo de un cambio que se proponga al sistema y cómo abordaría todo el ciclo hasta tener ese cambio en producción.

## Entorno de desarrollo (800 palabras aproximadamente) - 259 palabras actuales
debe explicar cuál es el entorno de desarrollo que ha usado, cuáles son las versiones usadas y qué pasos hay que seguir para instalar tanto su sistema como los subsistemas relacionados para hacer funcionar el sistema al completo. Si se han usado distintos entornos de desarrollo por parte de distintos miembros del grupo, también debe referenciarlo aquí.

Podemos distinguir entre dos tipos de entornos de desarrollo usados por los miembros del equipo. Algunos miembros han optado por una instalación de Ubuntu directamente en el disco duro, mientras otros miembros han usado Ubuntu desde una máquina virtual. A continuación se detallan ambos entornos de desarrollo:

### Instalación de Ubuntu

#### Herramientas usadas para este entorno de desarrollo:
* [Iso de Ubuntu 20.04](https://ubuntu.com/download/desktop)
* [Visual Studio Code](https://code.visualstudio.com/download)
* [Sistema Decide](https://github.com/EGCETSII/decide)

#### Pasos a seguir:
1. Preparar una partición en nuestro disco duro para la instalación de un nuevo sistema operativo.
2. Descargar el ISO de Ubuntu (versión 20.04 o superior).
3. Instalar Ubuntu en la parición preparada del disco duro, a través de un CD o un USB.
4. Descargar todas las actualizaciones a través de la terminal para evitar conflictos (sudo apt get update, sudo apt get upgrade).
5. Descargar e instalar Visual Studio Code.
6. Descargar la rama en la que queramos trabajar de nuestro fork de Decide.

### Ubuntu en Máquina Virtual

#### Herramientas usadas para este entorno de desarrollo:
* [Virtual Box 6.0](https://www.virtualbox.org/wiki/Downloads)
* [Iso de Ubuntu 20.04](https://ubuntu.com/download/desktop)
* [Visual Studio Code](https://code.visualstudio.com/download)
* [Sistema Decide](https://github.com/EGCETSII/decide)

#### Pasos a seguir:
1. Descargar e instalar Virtual Box (versión 6.0 o superior).
2. Descargar el ISO de Ubuntu (versión 20.04 o superior).
3. Crear una nueva máquina virtual en Virtual Box con el ISO de Ubuntu descargado anteriormente.
4. Descargar todas las actualizaciones a través de la terminal para evitar conflictos (sudo apt get update, sudo apt get upgrade).
5. Descargar e instalar Visual Studio Code.
6. Descargar la rama en la que queramos trabajar de nuestro fork de Decide.

## Gestión de incidencias (1.500 palabras aproximadamente)
se describirá el proceso de gestión de incidencias que ha seguido en el proyecto. También deberá enlazar partes de su proyectos donde se evidencie que ha seguido ese proceso.

La gestión de incidencias debería contener explícitamente dos apartados. Uno de cómo se han gestionado la incidencias internas y otro el cómo se han gestionado y se ofrece protocolo para gestionar las incidencias externas tanto las recibidas como las que se reporten a otros subsistemas. Las internas son aquellas incidencias relacionadas con el propio equipo, las externas son aquellas que se gestionan con el resto de equipos del proyecto.

Cuando una incidencia esté relacionada con un commit, señalar el commit dentro de la propia incidencia y viceversa.

Céntrese en los aspectos particulares de su proyecto en concreto:

* Guía de cómo y cuándo crear incidencias: dé enlaces concretos a ejemplos que se puedan ver en su repositorio de cómo ha seguido esas guías.
* Plantilla(s) que ha usado para la gestión de incidencias
* Elementos de las incidencias: prioridad, estado, tipo, roles

En este apartado sería ideal que pudiera tener un ejemplo de una incidencia que haya gestionado y que haya dado lugar a un proceso de depuración y cómo, usando el proceso definido, pudo solventarla.

## Gestión del código fuente (1.500 palabras aproximadamente)
se explicarán los procesos, técnicas y herramientas para la gestión del código del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

* Guía de cómo y cuándo hacer commits: dé enlaces concretos a ejemplos que se puedan ver en su repositorio de cómo ha seguido esas guías.
* _Usage model_ del repositorio: ¿cómo se gestiona el repositorio tanto del proyecto general como de su subproyecto?

## Gestión de la construcción e integración continua (1.500 palabras aproximadamente)
Se explicarán los procesos, técnicas y herramientas para la gestión de la construcción e integración continua del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

Para implementar integración continua en el proyecto se han estudiado las diversas técnicas posibles que se podían implementar y las herramientas que se podían utilizar para ello.  

Finalmente, se ha decidido implementar un sistema de integración continua que permitiera ejecutar el pipeline definido en el repositorio por cada push o pull a este, realizando una build que procesa todos los tests del proyecto y los ejecuta, y que ha sido **Travis-CI** y otro sistema de integración continua que permitiera realizar un análisis continuo de código y aportar datos acerca de distintos factores de calidad de los que dispone el proyecto, para lo cual se ha optado por implementar la herramienta **Codacy**.

Con ello, se han cubierto diferentes principios de la integración continua, cómo son mantener un repositorio único para todos los grupos, automatizar los builds o hacer que sean auto-testeables.

Respecto a la herramienta Travis-CI, se ha configurado de forma que cada vez que se hace pull o push del repositorio se ejecuten las pruebas del proyecto, de forma que continuamente se esté comprobando si las pruebas funcionan correctamente. 

Esta herramienta, tras terminar de ejecutar las pruebas, se ha configurado para que envíe a los coordinadores de la asignatura un correo electrónico indicando el estado que se ha obtenido en el build, ya sea satisfactorio o no. Además soporta la ejecución de pruebas con Selenium.

Este es el [enlace](https://www.travis-ci.com/github/egc-guadalentin/decide) al repositorio de la asignatura en la herramienta.

#### Herramientas usadas:
* [Travis](https://travis-ci.com/)
* [Codacy](https://www.codacy.com/)

#### Indicadores de calidad:
* Cuáles son los (al menos) 5 indicadores de calidad de los builds que ha utilizado para guiar su proceso. De detalles sobre este aspecto.


## Gestión de liberaciones, despliegue y entregas (1.500 palabras aproximadamente)
Se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto. Evite poner información de las herramientas en sí que se pueda encontrar en fuentes bibliográficas o internet. Si es del caso haga referencia a ellas. Céntrese en los aspectos particulares de su proyecto en concreto:

#### Proceso definido para las liberaciones con un apartado explícito de cómo ha elegido la licencia de software para su proyecto
Para la gestión de liberaciones, despliegue y entregas hemos decidido coordinarnos la organización Full-Guadalentín completa y realizar un único despliegue de la aplicación en producción.

##### Proceso definido para el despliegue
El despliegue del sistema se hará de forma automática cuando en la rama _Master_ del repositorio se detecte algún cambio. 
Para ello, haremos uso de herramientas de automatización de builds como 

#### Herramientas
Al hacer uso de **Travis-CI** para la integración contínua, este detectará cambios en la rama y desplegará el sistema en **Heroku** el cual se encargará de mantener el proyecto disponible para todo el mundo.

#### Temporalidad
Se generará una versión por cada entregable de la asignatura en el cual se pida desarrollo. El despliegue se realizará unos días antes de la fecha límite de entrega para disponer de tiempo suficiente en caso de que algo falle.

#### Política de nombrado e identificación de los entregables
La política de versionado seguirá la siguiente estructura:

  **X.Y**

#### Proceso definido para las entregas


## Ejercicio de propuesta de cambio
se presentará un ejercicio con una propuesta concreta de cambio en la que a partir de un cambio que se requiera, se expliquen paso por paso (incluyendo comandos y uso de herramientas) lo que hay que hacer para realizar dicho cambio. Debe ser un ejercicio ilustrativo de todo el proceso de evolución y gestión de la configuración del proyecto.

## Conclusiones y trabajo futuro
se enunciarán algunas conclusiones y se presentará un apartado sobre las mejoras que se proponen para el futuro (curso siguiente) y que no han sido desarrolladas en el sistema que se entrega


