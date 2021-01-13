# Descripción del sistema

## Introducción

El subsistema de **postprocesado** se encarga de realizar el recuento final de los votos emitidos en la votación, permitiendo así aplicar métodos complejos de recuento con el fin de dotar al sistema *decide* de una mayor polivalencia, ya que el usuario podrá elegir la modalidad de recuento que más le convenga para el tipo de preguntas que desee formular. Un ejemplo de estos métodos de recuento puede ser el reparto de un determinado número de escaños a las distintas repuestas de una pregunta empleando el método de promedio mayor *D’Hondt*, el cual es usado actualmente en los sistemas electorales de España, Portugal, Finlandia, Austria, Bélgica y Japón, entre muchos otros países. En total se han incluido siete sistemas de recuento distintos para los votos, los cuáles se aplicarán a elección del creador de la votación en cada pregunta.

A continuación, se listan los cambios que se han desarrollado en el sistema *decide* con el fin de dotarlo con múltiples métodos de recuento:

* Implementación del recuento *Borda* para las preguntas con orden de preferencia
* Implementación del recuento por *Paridad*
* Inclusión de la información del género del usuario (para dar soporte al recuento por paridad)
* Implementación del recuento por el método *Sainte-Laguë*
* Implementación del recuento por el método *D’Hondt*
* Implementación del recuento por el cociente *Droop*
* Implementación del recuento por el cociente *Imperiali*
* Implementación del recuento por el cociente *Hare*

## Punto de vista arquitectónico

Una vez realizada la introducción y listados todos los cambios que se han llevado a cabo, se va a explicar la situación del subsistema de postprocesado dentro del sistema *decide*, con el fin de aportar el contexto arquitectónico en el que se encuentra el subsistema. El flujo de datos que se lleva a cabo internamente entre los distintos subsistemas es el indicado en la siguiente imagen:

![Diagrama sistema Decide](https://i.ibb.co/zQQvxK6/egc-sistemas.png)