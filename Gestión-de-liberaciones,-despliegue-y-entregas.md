Para la gestión de liberaciones, despliegue y entregas hemos decidido coordinarnos la organización Full-Guadalentín completa y realizar un único despliegue de la aplicación en producción.
el despliegue del sistema se hará de forma automática cuando en la rama _Master_ del repositorio se detecte algún cambio. 
Para ello, haremos uso de herramientas de automatización de builds como 

## Herramientas
Al hacer uso de **Travis-CI** para la integración contínua, este detectará cambios en la rama y desplegará el sistema en **Heroku** el cual se encargará de mantener el proyecto disponible para todo el mundo.

## Temporalidad
Se generará una versión por cada entregable de la asignatura en el cual se pida desarrollo. El despliegue se realizará unos días antes de la fecha límite de entrega para disponer de tiempo suficiente en caso de que algo falle.

## Versionado
La política de versionado seguirá la siguiente estructura:

  **X.Y**

_Donde **X** representa el milestone en concreto e **Y** representa el año en el que se realiza el despliegue_