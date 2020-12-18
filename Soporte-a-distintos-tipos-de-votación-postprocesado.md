## Procesado de nuevos tipos de votaciones

El módulo de postprocesado debe procesar los nuevos tipos de votaciones que cree el módulo de votaciones. Actualmente, estos son los nuevos tipos de  votaciones a los que postprocesado va a dar soporte:

### Votaciones con múltiples preguntas

Se dará soporte a votaciones que contengan múltiples preguntas. Estas pueden tener diferentes tipos de recuento asignados por el creador de la votación.

### Votaciones por orden de preferencia

Las votaciones por orden de preferencia solo podrán ser recontadas con el sistema de [recuento Borda](Algoritmos-de-recuento-de-votos-postprocesado#recuento-borda).

### Votaciones de elección múltiple

Este tipo de votación podrá usar el recuento clásico o el [recuento d'Hondt](https://github.com/egc-guadalentin/decide/wiki/Algoritmos-de-recuento-de-votos-postprocesado#recuento-seg%C3%BAn-el-sistema-dhondt).