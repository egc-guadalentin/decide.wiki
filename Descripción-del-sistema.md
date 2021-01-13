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

En este esquema, se puede ver cómo el subsistema *votaciones* prepara un JSON con un formato determinado para el subsistema de *postprocesado*, el cual contendrá todos los datos necesarios de las preguntas y sus respectivas opciones para llevar a cabo el procesamiento de los votos y la consecuente aplicación del método de recuento elegido por el usuario. Una vez que dicho JSON llega al subsistema de *postprocesado*, se procede a efectuar el tipo de recuento en cuestión, donde se aplicarán fórmulas matemáticas y algoritmia a los votos recibidos para calcular la nueva cantidad de votos de cada opción o los escaños que han resultado corresponder a cada una de las opciones. Una vez que el postprocesado se ha efectuado, se añade al JSON procedente del módulo *votaciones* un campo en adicional *options* llamado ‘postproc’, en el cual se indicará el número de votos o escaños correspondientes a cada opción tras el postprocesado. Posteriormente, este JSON es enviado al módulo de *visualización* para que sean mostrados los resultados al usuario.

## Punto de vista funcional

Tras la explicación de la parte arquitectónica del subsistema de *postprocesado*, se pasará a explicar en qué consisten y a detallar la implementación de cada uno de los nuevos tipos de recuento, además de explicar los formatos de los JSON’s que se emplearán.

Para poder entender el funcionamiento del código del subsistema de *postprocesado* es muy importante conocer el formado de los JSON’S que llegarán desde el subsistema *votaciones*, ya que podremos conocer exactamente qué datos son y cómo son proporcionados a nuestro módulo. El formato es el siguiente:

```
[{
   type: IDENTITY | EQUALITY | DROOP | IMPERIALI | SAINTE_LAGUE | DHONDT | HARE
   options: [{
	 question: str,
	 question_id: int,
         option: str,
         number: int,
         votes: int,
	 votes_masc: int,
	 votes_fem: int,
	 points: int,
         }]
}]
[{
   type: BORDA
   options: [{
	 question: str,
	 question_id: int,
         option: str,
         number: int,
         votes: [int],
	 votes_masc: [int],
	 votes_fem: [int],
	 points: int,
         }]
}]
```
Como se puede apreciar, todos los JSON’s son iguales a excepción del del recuento *Borda*, ya que este requerirá que los votos vengan agrupados en arrays, tal y como se explicará más adelante. El resto de los campos de las opciones de la pregunta son autodescriptivos, a excepción del campo ‘points’, el cual hace referencia al número de escaños totales asignables a las opciones de la pregunta (será un valor distinto de 0 siempre y cuando se vaya a aplicar un recuento que emplee escaños). En el caso de que la votación tenga más de una pregunta, en el JSON vendrá una lista de preguntas, con el mismo formato indicado anteriormente (cada una con su tipo de recuento y sus opciones).

Por otro lado, en el controlador *views.py* del módulo de *postprocesado*, existe un método llamado *post*, el cual controla qué recuento es aplicado a cada pregunta entrante mediante el parámetro *type* indicado en el JSON. Una vez leído el tipo de recuento, el método post llama a la función correspondiente para que se aplique, tal y como se puede observar en el siguiente código:

```python
def post(self, request):
        out = []
        questions = request.data

        for q in questions:
            result = None
            t = q['type']
            opts = q['options']

            if t == 'IDENTITY':
                result = self.identity(opts)
            if t == 'BORDA':
                result = self.borda(opts)
            if t == 'EQUALITY':
                result = self.equality(opts)
            if t == 'SAINTE_LAGUE' or t == 'HONDT':
                result = self.proportional_representation(opts, t)
            if t == 'DROOP':
                result = self.droop(opts)
            if t == 'IMPERIALI':
                result = self.imperiali(opts)
            if t == 'HARE':
                result = self.hare(opts)

            out.append({'type': t, 'options': result})

        return Response(out)
```
Ahora se va a pasar a explicar en detalle en qué cosiste cada tipo de recuento implementado y cómo funcionan cada una de las funciones responsables de aplicarlos.

### Recuento Borda

El recuento *Borda* es un proceso electoral ideado en el año 1770 por el matemático francés Jean-Charles de Borda, en el cual se elige un determinado número *n* igual o inferior al número de candidatos u opciones existentes y a continuación cada elector hace una lista de *n* candidatos (u opciones) ordenados por preferencia. Al candidato preferido se le atribuyen *n* puntos, al segundo *n-1* y así sucesivamente, hasta que a la opción menos preferida se le asigna 1 punto. El resultado final de cada candidato u opción es la suma de los puntos que haya obtenido con cada voto por preferencia.

Aplicado a nuestro sistema, el recuento *Borda* sólo se podrá efectuar sobre las preguntas del tipo orden de preferencia, puesto que es necesario para aplicar este recuento. Adicionalmente, el parámetro *n* será siempre igual al número de opciones de la pregunta, para simplificar el uso del recuento por parte del usuario. En la siguiente tabla se detalla el funcionamiento explicado anteriormente con un *n* igual a 5:

|  Preferencia  |   Opción      | Fórmula | Puntaje |
| ------------- |:-------------:| :------:| -------:|
|      1º       |      A        |    n    |    5    |
|      2º       |      B        |   n-1   |    4    |
|      3º       |      C        |   n-2   |    3    |
|      4º       |      D        |   n-3   |    2    |
|      5º       |      E        |   n-4   |    1    |

