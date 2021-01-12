se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Se hará una descripción tanto funcional como técnica de sus componentes y su relación con el resto de subsistemas. Habrá una sección que enumere explícitamente cuáles son los cambios que se han desarrollado para el proyecto.

El subsistema de **postprocesado** se encarga del recuento final de votos realizados en la votación. En él, se han implementado diversos sistemas de recuento para los votos, los cuáles se aplicarán a elección del propietario de la votación en cada pregunta. A continuación, se listan los algoritmos de recuento que se han implementado (los cambios realizados):

 - Paridad
 - Hare
 - Droop
 - ...