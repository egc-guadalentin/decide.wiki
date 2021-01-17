Durante el proceso de desarrollo del sistema Decide nos encontramos con dos tipos de cambios: en primer lugar hablamos de las nuevas funcionalidades aportadas al módulo de visualización y por otro lado surgirán incidencias provenientes de los módulos externos o propias del desarrollo interno en el equipo. Existen varias fases desde que se inicia el desarrollo de una nueva tarea de desarrollo hasta que se ve reflejada en el entorno de producción.
Durante el proceso de desarrollo nos encontraremos distintas fases, desde las propiestas de cambios o incidencias al subsitema de visualización hasta su despliegue en producción, teniendo en cuenta que las siguientes fases han sido llevadas a cabo

1. Creación de la tarea en el proyecto del submodulo visualización.
2. Asignación de la nueva tarea a uno o varias miembros del equipo.
3. Se crea una nueva rama proveniente de la rama 'visualización' con el formato: visualización-[nombre-del-miembro]. Si esta rama ha sido creada anteriormente, se puede saltar el paso 3.
4. Actualizar la nueva rama. Si esta rama acaba de ser creada, se puede saltar el paso 4.
5. Se realizan los cambios o se subsana la incidencia propuesta.
6. Se prueban los nuevos cambios en local.
7. Se realiza un 'pull request' a la rama de desarrollo 'visualización'.
8. Una vez que los cambios esten ya probado en la rama de desarrollo, se mergean con la rama 'visualizacion-deployment'. Esta rama será usada para desplegar el sistema en producción.

***

A continuación se propone un ejemplo para afianzar la explicación de las distintas fases:

**Funcionalidad: Añadir la visualización de los resultados de las votaciones de tipo 'EQUALITY'**

1. Creación de la tarea en el proyecto del submodulo visualización:

![Nueva tarea](https://i.ibb.co/7SF84kB/Tarea.png)




