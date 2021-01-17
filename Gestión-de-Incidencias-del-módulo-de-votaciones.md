## Herramientas para Gestionar las incidencias

La gestión de incidencia se administra a través de tareas de [GitHub](https://github.com/). En concreto, en el apartado de [issues](https://github.com/egc-guadalentin/decide/issues) del repositorio [Decide Guadalentín](https://github.com/egc-guadalentin/decide) se podrán crear y visualizar las incidencias generadas por los diferentes subsistemas. Por otro lado, todos los problemas ocasionados por las incidencias se podrán comunicar a través del grupo de WhatsApp de los coordinadores o acordando una reunión en el canal de Decide Guadalentín.

## Gestión de incidencias externas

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

### Ejecución del proceso definido para incidencias externas

En este apartado se va a mostrar cómo se ha ejecutado el proceso de gestión de incidencias definido anteriormente en una incidencia gestionada por el grupo Decide Guadalentín.  Para este ejemplo hemos seleccionado la incidencia relacionada con el guardado de un voto, en la cual, participan los subsistemas cabina de votación y votaciones.

Una tarea del equipo de cabina era soportar preguntas de múltiple opción y de orden de preferencia. Al añadir los diferentes tipos de preguntas, fue necesario modificar [el encriptado y guardado de votos](https://github.com/egc-guadalentin/decide/commit/8e6a4392efb1f616862ed0b65d40bc2cf4c77534). Hasta el momento, solo se recibía un par de valores, alpha y una beta, correspondiente a la encriptación de una opción seleccionada, pero tras la modificación, podían enviarse tantas alphas y betas como opciones fueran seleccionadas. Esto, dio lugar a que el recuento de los votos (tally) diera un error al ejecutarse, pues no soportaba más de una opción encriptada.

Una vez detectado el problema, el equipo de la cabina se lo comunicó al subsistema de votaciones a través de una incidencia ([Issue 145](https://github.com/egc-guadalentin/decide/issues/145)) que cumple con la plantilla anteriormente definida.

Puesto que estaba siendo compleja la resolución de la incidencia, el coordinador de votaciones se puso en contacto con la coordinadora de cabina de votación para concertar una reunión a través de una videollamada. Todo ello, con el fin de detectar cuál era el problema y darle una posible solución.

Tras un largo rato de debate, sacamos en claro que era necesario que el voto almacenara una cadena de texto formada por las alphas separadas por comas, una cadena de texto formada por las betas separadas por comas y la primary key de la pregunta, para que al implementar las votaciones con múltiples preguntas, el [recuento](https://github.com/egc-guadalentin/decide/commit/1e5ea9828a0b3b0861c2a29e23e8e547face41df) no se tuviera que modificar de nuevo.

Finalmente, gracias al proceso de gestión de incidencias y a la integración continua entre los equipos, al unir las implementaciones de los distintos subsistemas el flujo referido a las votaciones funcionaba correctamente.

## Gestión de incidencias internas

El presente apartado se limita a detallar el proceso de incidencias internas; es decir, aquel conjunto de acciones a realizar bien para implementar una funcionalidad, solventar un error ocasionado, desarrollar pruebas, etcétera, que cumplen con el requisito de pertenecer e impactar solo y únicamente sobre el módulo de votaciones.

Pese a que existe una [plantilla](https://github.com/egc-guadalentin/decide/wiki/Plantilla%20para%20la%20Gesti%C3%B3n%20de%20Incidencias%20Internas) para la gestión de incidencias externa, el subsistema de votaciones ha decidido crear otra plantilla distinta para la gestión de incidencias internas, almacenada en la wiki. Dichas incidencias tomarán cuerpo mediante la herramienta de GitHub Project y seguirán la estructura descrita en la plantilla para cada tipo de incidencia (funcionalidad, corrección, pruebas o documento).

Una vez iniciado el proceso de identificación de la incidencia y el proceso de asignación, que normalmente, es el coordinador quien la asigna a alguien en función de la carga de trabajo que posea cada miembro del equipo. El coordinador creará dicha incidencia y la describirá usando la plantilla en GitHub Project y el desarrollador podrá redactarla en el tablero Kanban y comenzar con su ejecución.

El desarrollador asignado como responsable de la incidencia pasará a mantener actualizado el estado de la incidencia, desplazándola por los diversos estados del tablero Kanban: ‘in progress’, cuando comience a implementarla y ‘done’ cuando esté finalizada.

En caso de surgir algún problema el miembro del equipo puede comunicar con el resto del equipo de desarrollo incluido el coordinador para solventarlo. Los métodos para contactar serían los usualmente empleados, haciendo uso de videollamadas y mensajerías.

Un ejemplo de incidencia creada se detalla en la siguiente imagen, se puede observar como el título sigue la nomenclatura de la plantilla (la t antes del identificador significa que es una prueba), la descripción según lo establecido en la wiki, las etiquetas que corresponden a dicha incidencia y la persona asignada para implementar la incidencia.

![Ejemplo descripción de incidencia](http://drive.google.com/uc?export=view&id=1t9oNPPvYvRgOM7Cd9wGpsqHVQyQ_MLhS)
### Ejecución del proceso definido para incidencias internas

A continuación, en este apartado, se va a detallar mediante un ejemplo real el proceso completo de gestión de incidencias internas. En concreto la incidencia descrita en la imagen anterior, por la que atravesaremos todos los pasos hasta su completa finalización.
1S_RZkS1FEnVqSOEdViFsnJrrcXxSvQYT

![Ejemplo proceso de incidencia](http://drive.google.com/uc?export=view&id=1qEZkeuU7sI6DujSGuZHWvgf3l70N2-9M) 

El primer paso para la creación de la incidencia fue la asignación de forma interna, al miembro del equipo Gonzalo Guerrero, la realización de las pruebas de vistas para la creación de votaciones y su filtrado. Una vez fuese nombrado encargado y responsable de realizar la tarea la incidencia comenzó a ser detallada. 

Mediante el uso del tablero Kanban de la herramienta GitHub Project, el desarrollador asignado creó la incidencia identificándola mediante la política acordada (con una t delante del número que la identifica implicando que referencia a una incidencia de pruebas). Acto seguido comienza a detallarla textualmente, indicando la descripción en sí de la misma y la estrategia que se debe seguir para poder implementarla correctamente. Posterior a ello, se le añaden las etiquetas de que su estado es abierta porque no está concluida, que su prioridad es baja puesto que no es necesaria para superar el proyecto y que el tipo de incidencia se corresponde con una prueba. Por último, se indica que está asignada a él mismo.

Cuando el miembro del equipo asignado comienza a realizar la tarea, dicha incidencia es movida al apartado del tablero denominado ‘in progress’. La tarea permanecerá en dicho estado hasta que se cumplimente correctamente y los cambios sean commiteados y mergeados siguiendo la política concreta para ello.

Finalmente, cuando la incidencia es dada por finalizada, el desarrollador modifica las etiquetas que la describen, en concreto se modifica su estado, pasando de abierta a cerrada. Como último paso, la indicencia ubicada en el tablero Kanban, es movida del estado ‘in progress’ a la ubicación de ‘done’ denotando así su completa realización. 

Tras realizar todos los pasos correspondientes al proceso descrito, se puede dar la incidencia por concluida.
