# Gestión de incidencias
Una incidencia puede ser una anomalía detectada en el código o una sugerencia de cambio en el mismo ya sea dentro del mismo módulo, lo que podríamos decir que es una gestión de incidencias interna o fuera del mismo, lo que podríamos llamar gestión de incidencias externas. Todo la gestión de incidencias se lleva a cabo dentro de la plataforma de Github.
Podemos dividir la gestión de incidencias en dos tipos:
## Gestión de incidencias externas
Las incidencias externas son aquellas en las cuales se necesita contactar con un módulo externo al que se pertenece, estas incidencias se generan cuando un equipo encuentra un error, un problema dentro de la documentación o necesita soporte de otro subsistema. La creación de estas incidencias se crea mediante la siguiente plantilla:
### Título:
Soporte a [nombre de funcionalidad] (subsistema origen -> subsistema destino)
### Cuerpo:

**Descripción del problema**

Ejemplo: Al implementar la funcionalidad [nombre de la funcionalidad], nos hemos dado cuenta de la necesidad de x cosas de este subsistema. Ejemplo: Al solicitar la visualización de los resultados de una votación de orden de preferencia, los resultados obtenidos no son los esperados debido a y cosas.

**Especificación del problema (opcional, siempre que se pueda visualizar un error)**

Ejemplo: Enumeración de los pasos a seguir para comprender el problema propuesto.
Creas una votación de múltiple opción.
Realizas varios votos.
Ejecutas el recuento de la votación.
Visualizas los resultados y todos son cero.

**Necesidades del subsistema**

Ejemplo: Se espera recibir una fecha de fin de la votación, para realizar un filtrado por ese atributo y mostrar a los usuarios las votaciones dentro de un rango.
Propuestas de mejora

Ejemplo: Tras analizar las alternativas, creemos que es necesario añadir un atributo de fecha de fin de la votación y que sea obligatorio al crearla.

### Asignado a:
Todas las incidencias se le asignarán al coordinador del subsistema destino.
### Etiquetas:
Será necesario añadir una etiqueta de prioridad (alta, media o baja), otra de estado (abierta o cerrada) y por último una de tipo (documentación, incremento funcional, resolución de errores o informativa).
 
 
 

Mediante esta plantilla un equipo crea una incidencia dentro del repositorio del proyecto al subsistema al cual quiere informar de esta, se asignaría a los coordinadores externos de cada equipo y se le añadirían las etiquetas indicando la prioridad, estado y de qué tipo es la incidencia.
 
Algunos ejemplos de incidencia creadas a lo largo del desarrollo son las siguientes:
Del subsistema visualización al subsistema votaciones: [https://github.com/egc-guadalentin/decide/issues/147](https://github.com/egc-guadalentin/decide/issues/147)
![Visualizacion a votaciones](https://lh6.googleusercontent.com/kqz99l0xGYwCyxg-MBSHXyR2SrQTEHndw5fJL_cb23GmJOW6HmpVZofCl42zIi69OUZGbqghyYCZBTa25JCSCUcVsIp8tov_g3gGFOdwhfaQMXxW7spS4nYcvkWSL2R6ivgRUnPS)

Del subsistema votaciones al subsistema cabina: [https://github.com/egc-guadalentin/decide/issues/87](https://github.com/egc-guadalentin/decide/issues/87)
 
Si tras recibir una incidencia un equipo no tuviese claro el soporte que debe ofrecer, los subsistemas se pondrían en contacto mediante una llamada en el canal de Discord de Decide Guadalentín. En esta llamada ambos equipos concretarán los detalles de la incidencia y se pondrían de acuerdo en como se requiere que se resuelva. Luego de que una incidencia haya sido resuelta el equipo que creó esa incidencia pasará a comprobar los cambios y aprobara la resolución de la incidencia.
 
# Gestión de incidencias internas
Las incidencias internas son aquellas en las cuales la petición de cambio ocurre dentro del mismo subsistema, es decir no interviene ningún otro subsistema aparte del propio. En estos casos la gestión de incidencias se lleva a cabo dentro del tablero de tareas del propio subsistema, cabe destacar que cada subsistema tiene su propia gestión de incidencias interna por lo que lo aquí descrito sólo hace referencia al subsistema Visualización.
El proceso de gestión de incidencias se llevaría a cabo de la siguiente manera:
Un miembro del equipo tiene un problema o una sugerencia de cambio hacia otro miembro del equipo que trabaja en un incremento aparte.
Esta persona crea una nueva issue dentro del tablero del proyecto con el título de la incidencia, una descripción del cambio a realizar, la persona o personas a la que se asigna dicha issue y una serie de etiquetas indicando la prioridad (alta, media o baja), el estado (abierta o cerrada) y por último el tipo (documentación, incremento funcional, resolución de errores o informativa).
Luego de crear dicha issue la persona se pone en contacto con las personas involucradas para informarles de la nueva incidencia.
Las personas involucradas realizarán los cambios oportunos en su rama correspondiente, ya sea la suya propia o una nueva dedicada a dicha incidencia, para cumplir con la petición solicitada, en el caso de que estos cambios se les compliquen o no se encuentre la forma de solventar dicha incidencia se convocará una reunión con todos los miembros del equipo para intentar solventar el problema.
Una vez finalizado el cambio la persona que creó dicha issue validará los mismos.
Si se cumple con la petición la persona que creó la issue la cerrará, dando por finalizado el proceso de gestión de incidencia.
Un ejemplo de incidencia interna puede ser el siguiente:
![Ejemplo de incidencia interna](https://lh3.googleusercontent.com/ua-0-gVwezAu2pqpkGT4CS7iDM99RtwcUNCqOjwSBOMeOI3gj1VyN6Q1XO2PnyF6WDfnP9WisI4sOO-pG7fDhhHxE93GFDFPGmYiEZzNBYLqOupzr4kRggziCETD4h6dAIUcatJo)

En este caso el que crea la issue es el mismo asignado a ella, esto se puede dar, ya que hay que tener un registro de todos los cambios y modificaciones del proyecto y si una persona encuentra dentro de su misma tarea algún cambio que vea necesario para el proyecto deberá crear una incidencia para si mismo.

