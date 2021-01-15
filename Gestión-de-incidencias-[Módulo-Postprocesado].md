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

Las incidencias internas serán la respuesta a las tareas de implementación de funcionalidades, subsanación de errores o cualquier otra acción que implique el desempeñar un trabajo sobre el subsistema. Este es un aspecto clave de las incidencias internas, pues a diferencia de las incidencias externas, **sólo se podrán crear incidencias internas para aquellas tareas que no incumban en ningún aspecto a personas o código de otro subsistema distinto al de Postprocesado**.

Estas incidencias internas deberán ser creadas a partir de la misma [plantilla](https://github.com/egc-guadalentin/decide/wiki/Plantilla-para-la-gesti%C3%B3n-de-incidencias.) en la que se basan las incidencias externas, aunque con un detalle, y es que en el título no habrá que indicar un *subsistema origen* ni un *subsistema destino*. Todos los demás aspectos de la plantilla se mantienen de la misma manera en la que se ha definido en la creación de las incidencias externas, tales como la información que debe contener para facilitar a la persona asignada la resolución de la tarea, la especificación de elementos de prioridad, estado y tipo mediante etiquetas, etc.

Una vez que se identifica una tarea que ha de desempeñar algún miembro del equipo, ya sea tras una reunión o por circunstancias que así lo requieran, el coordinador del subsistema Postprocesado será el encargado de poner en marcha el proceso de creación y asignación de la incidencia asociada a dicha tarea. En primer lugar, será él el que recopilará la información necesaria para cumplimentar la plantilla de la incidencia. En ella, deberá establecer un título, explicar la descripción del problema, especificar del problema (si es necesario), enumerar las necesidades del subsistema (en este caso, siempre será Postprocesado) y por último aportar las propuestas de mejora referentes a esa tarea. Finalmente, asignará la incidencia a aquel miembro o a aquellos miembros del equipo de Postprocesado que deba o deban ejecutarla y añadirá las correspondientes etiquetas para que de un vistazo se pueda comprender el tema de la incidencia.

Una vez que la incidencia está perfectamente cumplimentada y lista para ser atendida, la responsabilidad de mantenerla actualizada y cerrarla en el momento que se haya dado respuesta a la tarea pasa a ser de la o las personas asignadas. Esto quiere decir que esta/s persona/s deberá/n actualizar el estado en el que se encuentra la incidencia (Por Hacer, En Progreso, Para Revisar o Terminada) con el fin de que el tablero de incidencias refleje el estado actual del proyecto. Asimismo, será sumamente importante que la o las persona/s que tengan asignada una incidencia ya finalizada la cierren. La única responsabilidad que sigue teniendo el coordinador del equipo sobre las incidencias ya asignadas es la de actualizar la etiqueta referente al estado una vez cerrada, aunque en casos excepcionales podrán ser los asignados los que lo hagan.

En el caso de que el/los asignado/s a una incidencia requieran de más información sobre como realizar la tarea correspondiente o se encuentre/n con algún problema que no se pueda resolver de manera aislada, deberá/n ponerse en contacto con el coordinador del equipo para concertar una reunión privada (en el caso de que no sea necesaria la asistencia del resto del equipo) o grupal en la que exponer los problemas encontrados para así poder darles solución.

A continuación, se detallan algunas incidencias que han sido creadas siguiendo las directrices antes mencionadas:

* Se requiere implementar tests negativos del recuento Sainte-Laguë ([Issue 284](https://github.com/egc-guadalentin/decide/issues/284)).

* Se solicita la realización de la documentación que recoja la descripción del sistema ([Issue 261](https://github.com/egc-guadalentin/decide/issues/261)).

* Es de gran prioridad subsanar los errores de la herramienta de integración continua Travis ([Issue 350](https://github.com/egc-guadalentin/decide/issues/350)).

### Ejecución del proceso definido para incidencias internas

En este apartado se va a mostrar cómo se ha ejecutado el proceso de gestión de incidencias definido anteriormente para las incidencias internas. Para este ejemplo se ha seleccionado la [Incidencia 287](https://github.com/egc-guadalentin/decide/issues/287), relacionada con la realización de test's negativos relativos al algoritmo de recuento Droop y asignada al miembro de Postprocesado Jorge Raposo Díaz. A continuación, se incluye una captura de las actualizaciones que ha ido sufriendo la incidencia para un visionado más cómodo del ejemplo.

![Incidencia 287](https://i.ibb.co/CPnXdRy/evidencia-issue.png)

Como se puede observar en la imagen, el 9 de enero (6 días antes de la inclusión de la imagen) el coordinador de Postprocesado José Ramón Fernández de la Rosa creó la incidencia siguiendo la plantilla establecida, la añadió a la columna *To Do*, se la asignó a la persona encargada de completar la tarea y por último añadió las etiquetas correspondientes.

Una vez que el miembro asignado comienza el desarrollo de la tarea un día después, movió la incidencia de la columna *To Do* a la columna *In Progress*, para indicar que esa incidencia estaba siendo atendida. Dos horas después, siguiendo las directrices del proyecto en cuanto a la gestión de la configuración, el miembro asignado realizó un *commit* dando solución a la incidencia y referenciándola en su título.

En ese momento, la incidencia se coloca en la columna *To Review*, puesto que ha sido finalizada con éxito y ha de ser revisada antes de ser incluida a la rama ```postprocesado-dev```. Una vez realizadas las revisiones y comprobaciones correspondientes, el miembro ejecutó el *merge* de su rama de trabajo con la rama de desarrollo del subsistema Postprocesado, dando así por finalizada la incidencia al moverla ya por última vez a la columna *Done* y dándola por cerrada. Por último, el coordinador actualizó la etiqueta de estado de la incidencia, tal y como está establecido.

