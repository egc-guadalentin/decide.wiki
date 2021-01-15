### Herramientas para Gestionar las incidencias

La gestión de incidencia se administra a través de tareas de [GitHub](https://github.com/). En concreto, en el apartado de [issues](https://github.com/egc-guadalentin/decide/issues) del repositorio [Decide Guadalentín](https://github.com/egc-guadalentin/decide) se podrán crear y visualizar las incidencias generadas por los diferentes subsistemas. Por otro lado, todos los problemas ocasionados por las incidencias se podrán comunicar a través del grupo de WhatsApp de los coordinadores o acordando una reunión en el canal de Decide Guadalentín.

### Gestión de incidencias externas

Las incidencias externas se generan cuando un equipo encuentra un error en el código, un problema dentro de la documentación o necesita soporte de otro subsistema. Las tareas, serán generadas por el coordinador del equipo, para ello, se hará uso del apartado de [issues](https://github.com/egc-guadalentin/decide/issues) del repositorio siguiendo las indicaciones propuestas en [plantilla de incidencias](https://github.com/egc-guadalentin/decide/wiki/Plantilla-para-la-gesti%C3%B3n-de-incidencias.).

La plantilla define la estructura de incidencia concreta para el grupo Decide Guadalentín, que consiste en la descripción del problema, la explicación de cómo replicar el problema, las necesidades del subsistema que generó la incidencia y su consecuente propuesta de mejora. De esta forma, el subsistema que recibe la incidencia será sabedor de que se le está solicitando y podrá replicar los pasos que producen el error, lo cual, facilitará su resolución.

Por otro lado, las incidencias deben ser asignadas al coordinador del subsistema destinatario, que la gestionará internamente como una tarea más. A partir de este momento, será el equipo destinatario el responsable de modificar los elementos de estado de la tarea y de asignársela a la persona encargada de resolverla.

Por último, todos los elementos (prioridad, estado y tipo) de las incidencias se deberán definir a través de las etiquetas generadas en el proyecto, tal y como se indica en la plantilla.

La prioridad define la importancia de la incidencia, es decir, cuán de necesario es que se resuelva. Esta, puede tomar los valores alta, media y baja. El estado de la incidencia indica en qué fase se encuentra la incidencia, que puede ser abierta o cerrada. Por último, el tipo determina a qué parte del proyecto se refiere la incidencia, documentación o código; incremento funcional, resolución de un error, informativa o test.

Una vez cerrada la incidencia, el equipo destinatario deberá comunicar al equipo remitente que se ha completado la tarea, para que pueda verificar que devuelve o cumple con lo solicitado. Para ello, se hará uso de las reuniones semanales de los coordinadores o del grupo de comunicación de los coordinadores.

En el caso de que algún equipo tenga alguna duda con respecto a cómo solucionar una incidencia o, en su defecto, sobre la resolución que se le ha dado a la incidencia, se deberá concertar una reunión de los subsistemas afectados y acordar cómo solucionarlo. Debe quedar registrado en la documentación de cada equipo la solución realizada.

A continuación, se detallan algunas tareas que han sido creadas siguiendo la estructura antes mencionada:

* El subsistema de votaciones solicita a la cabina implementar votaciones con múltiples preguntas para que pueda realizarse el flujo correspondiente ([Issue 87](https://github.com/egc-guadalentin/decide/issues/87)).

* El subsistema visualización solicita modificar el serializador al subsistema votaciones ([Issue 147](https://github.com/egc-guadalentin/decide/issues/147)).

* El subsistema postprocesado solicita al subsistema votaciones modificar la forma en la que se ha implementado el tipo de recuento, es decir, que en vez de estar asociado a una votación, que esté asociado a una pregunta ([Issue 120](https://github.com/egc-guadalentin/decide/issues/120)).

### Ejecución del proceso definido

En este apartado se va a mostrar cómo se ha ejecutado el proceso de gestión de incidencias definido anteriormente en una incidencia gestionada por el grupo Decide Guadalentín.  Para este ejemplo hemos seleccionado la incidencia relacionada con el guardado de un voto, en la cual, participan los subsistemas cabina de votación y votaciones.

Una tarea del equipo de cabina era soportar preguntas de múltiple opción y de orden de preferencia. Al añadir los diferentes tipos de preguntas, fue necesario modificar [el encriptado y guardado de votos](https://github.com/egc-guadalentin/decide/commit/8e6a4392efb1f616862ed0b65d40bc2cf4c77534). Hasta el momento, solo se recibía un par de valores, alpha y una beta, correspondiente a la encriptación de una opción seleccionada, pero tras la modificación, podían enviarse tantas alphas y betas como opciones fueran seleccionadas. Esto, dio lugar a que el recuento de los votos (tally) diera un error al ejecutarse, pues no soportaba más de una opción encriptada.

Una vez detectado el problema, el equipo de la cabina se lo comunicó al subsistema de votaciones a través de una incidencia ([Issue 145](https://github.com/egc-guadalentin/decide/issues/145)) que cumple con la plantilla anteriormente definida.

Puesto que estaba siendo compleja la resolución de la incidencia, el coordinador de votaciones se puso en contacto con la coordinadora de cabina de votación para concertar una reunión a través de una videollamada. Todo ello, con el fin de detectar cuál era el problema y darle una posible solución.

Tras un largo rato de debate, sacamos en claro que era necesario que el voto almacenara una cadena de texto formada por las alphas separadas por comas, una cadena de texto formada por las betas separadas por comas y la primary key de la pregunta, para que al implementar las votaciones con múltiples preguntas, el [recuento](https://github.com/egc-guadalentin/decide/commit/1e5ea9828a0b3b0861c2a29e23e8e547face41df) no se tuviera que modificar de nuevo.

Finalmente, gracias al proceso de gestión de incidencias y a la integración continua entre los equipos, al unir las implementaciones de los distintos subsistemas el flujo referido a las votaciones funcionaba correctamente.