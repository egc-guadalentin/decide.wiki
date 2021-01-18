# Decide-Full-Guadalentín-Postprocesado

* Grupo 2
* Curso escolar: 2020/21
* Asignatura: Evolución y Gestión de la Configuración
* Milestone en el que se entrega la documentación: M3

## Miembros del equipo

* [García de la Poza, Raúl](https://github.com/raugarde) - 10
* [Fernández de la Rosa, José Ramón](https://github.com/josferde5) - 10
* [Masa Calderón, Alfonso](https://github.com/Fonx95) - 1
* [Raposo Díaz, Jorge](https://github.com/jorrapdia) - 10
* [Ruiz-Mateos Ruiz de Lacanal, José Manuel](https://github.com/Pruizma) - 10
* [Sánchez Baleyrón, Daniel](https://github.com/danimilles) - 10

## Enlaces de interés

* [Documento del proyecto](https://github.com/egc-guadalentin/decide/wiki/Documento-del-proyecto-(Postprocesado))
* [Repositorio de código](https://github.com/egc-guadalentin/decide)
* [Sistema desplegado](https://egc-guadalentin-postprocesado.herokuapp.com)
* [Diario del equipo](https://github.com/egc-guadalentin/decide/wiki/Diario-del-Equipo-(Postprocesado))

***

## Resumen ejecutivo
Nuestro equipo usó como base para las propuestas de mejora el [documento publicado en el repositorio](https://github.com/EGCETSII/decide/blob/master/doc/issues.md#post-procesado) con las posibles tareas a desarrollar. En un principio se propusieron todos los cambios incluidos para nuestro módulo en el documento, pero una vez inmersos en el proceso de desarrollo nos dimos cuenta que estos cambios eran insuficientes para llegar a la métricas mínimas exigidas en la asignatura, por lo que añadimos nuevas funcionalidades. A continuación se detallan brevemente los incrementos introducidos. Estos cambios se explican con mayor detalle en la descripción del sistema.
#### Recuento de votaciones por orden de preferencia
Para dar soporte a las votaciones por orden de preferencia diseñadas por el módulo de votaciones, nuestro equipo ha tenido que adaptar nuestro módulo para poder realizar el recuento de estas votaciones. En este tipo de preguntas, el parámetro ``votes`` del JSON, que contiene los votos emitidos para cada opción, es una lista en vez de un número, cambio que se ha tenido que gestionar e implementar.
#### Recuento de votaciones con múltiples preguntas
Para dar soporte a las votaciones con múltiples preguntas diseñadas por el módulo de votaciones, nuestro equipo ha tenido que adaptar nuestro módulo para poder realizar el recuento de estas votaciones. En este tipo de preguntas, el JSON es una lista de objetos pregunta en vez de un único objeto pregunta, cambio que se ha tenido que gestionar e implementar.
#### Recuento por paridad
Este tipo de recuento da el mismo valor a los votos de las personas de género masculino y los votos de las personas de género femenino. Para incluir esta funcionalidad, se ha tenido que modificar el módulo de autenticación para habilitar la elección del género en los usuarios, creando un modelo de usuario personalizado. 
#### Recuento Borda
Es un algoritmo que permite realizar recuentos a preguntas por orden de preferencia. Este tipo de recuento sólo puede ser usado en el caso de que se realice una pregunta por orden de preferencia.
#### Recuentos proporcionales de resto mayor
Son algoritmos de recuento que asignan escaños a las opciones en base a los votos que reciben. Concretamente, los recuentos de resto mayor dividen el total de votos emitidos entre un cociente; el resultado marca el mínimo de votos necesario para obtener un escaño. Los cocientes implementados son los de Hare, Droop e Imperiali.
#### Recuentos proporcionales de promedio mayor
Son algoritmos de recuento que asignan escaños a las opciones en base a los votos que reciben. Estos son algoritmos iterativos que no reparten los escaños en base a los votos totales, sino en base al número de votos obtenidos por cada opción. Los algoritmos de promedio mayor implementados son los de Hondt y Sainte-Laguë.
### Indicadores del proyecto
| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento |
| -------------------|:-----:|:-------:|:---:|:----:|:------:|------------|
| [García de la Poza, Raúl](https://github.com/raugarde) | 40 | [5](https://github.com/egc-guadalentin/decide/commits/postprocesado?author=raugarde) | 136 | 5 | [3](https://github.com/egc-guadalentin/decide/projects/6?card_filter_query=assignee%3Araugarde) | Este miembro del equipo ha incluido el recuento de Hondt al módulo de postprocesado |
| [Fernández de la Rosa, José Ramón](https://github.com/josferde5) | 85 | [71](https://github.com/egc-guadalentin/decide/commits/postprocesado?author=josferde5) | 1114 | 9 | [12](https://github.com/egc-guadalentin/decide/projects/6?card_filter_query=assignee%3Ajosferde5) | Este miembro del equipo ha incluido el recuento Imperiali al módulo de postprocesado, ha dado soporte a recuento de votaciones con múltiples preguntas y ha incluido el atributo ``sexo`` en los usuarios |
| [Masa Calderón, Alfonso](https://github.com/Fonx95) | 0 | 0 | 0 | 0 | 0 | No aplica |
| [Raposo Díaz, Jorge](https://github.com/jorrapdia) | 71 | 15 | 569 | 10 | [8](https://github.com/egc-guadalentin/decide/projects/6?card_filter_query=assignee%3Ajorrapdia) | Este miembro del equipo ha incluido el recuento por paridad, el recuento Droop y la función del resto mayor al módulo de postprocesado|
| [Ruiz-Mateos Ruiz de Lacanal, José Manuel](https://github.com/Pruizma) | 48 | [9](https://github.com/egc-guadalentin/decide/commits/postprocesado?author=pruizma) | 156 | 5 | [4](https://github.com/egc-guadalentin/decide/projects/6?card_filter_query=assignee%3Apruizma) | Este miembro del equipo ha incluido el recuento de Hare al módulo de postprocesado |
| [Sánchez Baleyrón, Daniel](https://github.com/danimilles) | 73 | [40](https://github.com/egc-guadalentin/decide/commits/postprocesado?author=danimilles) | 611 | 9 | [10](https://github.com/egc-guadalentin/decide/projects/6?card_filter_query=assignee%3Adanimilles) | Este miembro del equipo ha incluido el recuento Borda y el recuento Sainte-Laguë al módulo de postprocesado  |
| **TOTAL** | 317 | 134 | 2699 | 38 | 36 | |

#### Evidencias de las métricas
##### Evidencias de commits
No se pueden obtener a partir de GitHub los commits que ha realizado Jorge Raposo, ya que no los ha firmado con su usuario de GitHub. Ejecutando el comando indicado en las [herramientas usadas para la medición de métricas](Herramientas-usadas-para-la-medicion-de-las-metricas), introduciendo como autor ``Jorge <Raposo>``, se obtienen sus commits y líneas de código:

![Evidencia Jorge](https://imgur.com/S47eAL0.png)

Al número de commits le sumamos el [commit que sí ha firmado con su usuario](https://github.com/egc-guadalentin/decide/commits/postprocesado?author=jorrapdia).

##### Evidencias de líneas de código
Esta es la evidencia de las líneas de cógido realizadas por Raúl García de la Poza:

![Evidencia Raul](https://imgur.com/Sb3oEKE.png)

Esta es la evidencia de las líneas de cógido realizadas por José Ramón Fernández de la Rosa:

![Evidencia Ramon](https://imgur.com/nUnhqWD.png)

Esta es la evidencia de las líneas de cógido realizadas por Jorge Raposo Díaz:

![Evidencia Jorge](https://imgur.com/S47eAL0.png)

Esta es la evidencia de las líneas de cógido realizadas por José Manuel Ruiz-Mateos Ruiz de Lacanal:

![Evidencia Pepe](https://imgur.com/UnUQzEH.png)

Esta es la evidencia de las líneas de cógido realizadas por Daniel Sánchez Baleyrón:

![Evidencia Dani](https://imgur.com/eDqR4VS.png)

#### Herramientas usadas para la medición de las métricas
* **GitHub.** Se ha usado para obtener los commits y las incidencias de los miembros del equipo
* **Git.** Se ha empleado para obtener las líneas de código de cada uno de los miembros del equipo, usando el siguiente comando:
````bash
git log --all --numstat --pretty="%H" --author="author" --since=1.year | awk 'NF==3 {plus+=$1; minus+=$2} NF==1 {total++} END {printf("lines added: +%d\nlines deleted: -%d\ntotal commits: %d\n", plus, minus, total)}'
````
### Integración con otros equipos
Este grupo forma parte del proyecto decide-full-guadalentín, del cual forman parte otros cuatro equipos.  El equipo se ha integrado con el mayor nuúmero posible de grupos. Teniendo en cuenta que nuestro módulo no cuenta con frontend, no nos hemos podido integrar con el módulo de usabilidad. Esta es la integración con el resto de submódulos:
* [decide-full-guadalentín-cabina](https://github.com/egc-guadalentin/decide/wiki/M%C3%B3dulo-cabina-de-votaci%C3%B3n): Aunque no usamos de forma directa ninguno de sus servicios, sí ha existido comunicación entre ambos módulos. Nuestra integración con el módulo de cabina ha sido conjunta con el módulo de votaciones. Concretamente, nos hemos puesto de acuerdo entre los tres equipos para definir el formato en el que se envían, encriptan, guardan, desencriptan y llegan a nuestro módulo los votos para cada una de las preguntas.
* [decide-full-guadalentín-visualización](https://github.com/egc-guadalentin/decide/wiki/M%C3%B3dulo-de-Visualizaci%C3%B3n): Los cambios realizados en el JSON que nos envía el módulo de votaciones también afectan al módulo de visualización, ya que el JSON que nuestro módulo les manda tiene la misma estructura. Por tanto, el módulo de visualización ha tenido que cambiar parte de su documentación para poder hacer uso de los datos que les envía nuestro módulo. También hemos tenido que adaptar nuestro módulo para aportarles algunos datos que nos han pedido ([#146](https://github.com/egc-guadalentin/decide/issues/146)).
* [decide-full-guadalentín-votaciones](https://github.com/egc-guadalentin/decide/wiki/M%C3%B3dulo-votaciones): Con este grupo se ha realizado la mayor parte de la integración. Esto es debido a que nuestro módulo es totalmente dependiente del módulo de votaciones:  por ejemplo, si ellos cambian el formato del JSON que se manda al postprocesado, nuestro grupo debe encargarse de adaptar el código para poder capturar todos los parámetros del mismo.
Concretamente, nos hemos puesto de acuerdo para soportar el recuento a múltiples preguntas ([#71](https://github.com/egc-guadalentin/decide/issues/71), [#118](https://github.com/egc-guadalentin/decide/issues/118) y [#120](https://github.com/egc-guadalentin/decide/issues/120)), para soportar el recuento de preguntas por orden de preferencia ([#74](https://github.com/egc-guadalentin/decide/issues/74)) y para soportar el recuento de preguntas con múltiple opción de respuesta. Además, el módulo de votaciones ha tenido que realizar modificaciones para soportar los diferentes algoritmos que recuento que hemos diseñado; en concreto, han diseñado una funcionalidad para seleccionar el algoritmo de recuento para cada pregunta, además de añadir un nuevo parámetro en la votación, correspondiente a los escaños que deben repartirse si el algoritmo de recuento es de tipo proporcional ([#74](https://github.com/egc-guadalentin/decide/issues/74)). Algunos nombres de parámetros del JSON no eran los que nosotros esperábamos, por lo que hemos tenido que modificarlos en varias ocasiones ([#268](https://github.com/egc-guadalentin/decide/issues/268)).

## Descripción del sistema

### Introducción

El subsistema de **postprocesado** se encarga de realizar el recuento final de los votos emitidos en la votación, permitiendo así aplicar métodos complejos de recuento con el fin de dotar al sistema *decide* de una mayor polivalencia, ya que el usuario podrá elegir la modalidad de recuento que más le convenga para el tipo de preguntas que desee formular. Un ejemplo de estos métodos de recuento puede ser el reparto de un determinado número de escaños a las distintas repuestas de una pregunta empleando el método de promedio mayor *D’Hondt*, el cual es usado actualmente en los sistemas electorales de España, Portugal, Finlandia, Austria, Bélgica y Japón, entre muchos otros países. En total se han incluido siete sistemas de recuento distintos para los votos, los cuáles se aplicarán a elección del creador de la votación en cada pregunta. Adicionalmente, se ha dado soporte a las votaciones con más de una pregunta, lo cual no estaba incluido en *decide* en un primer momento, a las preguntas de elección múltiple y a las preguntas con respuesta ordenada por orden de preferencia.

A continuación, se listan los cambios que se han desarrollado en el sistema *decide* con el fin de dotarlo con múltiples métodos de recuento:

* Implementación del recuento *Borda* para las preguntas con orden de preferencia
* Implementación del recuento por *Paridad*
* Implementación del recuento por el método *Sainte-Laguë*
* Implementación del recuento por el método *D’Hondt*
* Implementación del recuento por el cociente *Droop*
* Implementación del recuento por el cociente *Imperiali*
* Implementación del recuento por el cociente *Hare*
* Inclusión de la información del género del usuario (para dar soporte al recuento por paridad)
* Soporte a múltiples preguntas, a respuesta múltiple y a respuesta ordenada por preferencia.

### Punto de vista arquitectónico

Una vez realizada la introducción y listados todos los cambios que se han llevado a cabo, se va a explicar la situación del subsistema de postprocesado dentro del sistema *decide*, con el fin de aportar el contexto arquitectónico en el que se encuentra el subsistema. El flujo de datos que se lleva a cabo internamente entre los distintos subsistemas es el indicado en la siguiente imagen:

![Diagrama sistema Decide](https://i.ibb.co/zQQvxK6/egc-sistemas.png)

En este esquema, se puede ver cómo el subsistema *votaciones* prepara un JSON con un formato determinado para el subsistema de *postprocesado*, el cual contendrá todos los datos necesarios de las preguntas y sus respectivas opciones para llevar a cabo el procesamiento de los votos y la consecuente aplicación del método de recuento elegido por el usuario. Una vez que dicho JSON llega al subsistema de *postprocesado*, se procede a efectuar el tipo de recuento en cuestión, donde se aplicarán fórmulas matemáticas y algoritmia a los votos recibidos para calcular la nueva cantidad de votos de cada opción o los escaños que han resultado corresponder a cada una de las opciones. Una vez que el postprocesado se ha efectuado, se añade al JSON procedente del módulo *votaciones* un campo en adicional *options* llamado ``postproc``, en el cual se indicará el número de votos o escaños correspondientes a cada opción tras el postprocesado. Posteriormente, este JSON es enviado al módulo de *visualización* para que sean mostrados los resultados al usuario.

### Punto de vista funcional

Tras la explicación de la parte arquitectónica del subsistema de *postprocesado*, se pasará a explicar en qué consisten y a detallar la implementación de cada uno de los nuevos tipos de recuento, además de explicar los formatos de los JSON’s que se emplearán.

Para poder entender el funcionamiento del código del subsistema de *postprocesado* es muy importante conocer el formado de los JSON’S que llegarán desde el subsistema *votaciones*, ya que podremos conocer exactamente qué datos son y cómo son proporcionados a nuestro módulo. El formato es el siguiente:

```
[{
   type: IDENTITY | EQUALITY | DROOP | IMPERIALI | SAINTE_LAGUE | HONDT | HARE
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
Como se puede apreciar, todos los JSON’s son iguales a excepción del del recuento *Borda*, ya que este requerirá que los votos vengan agrupados en arrays, tal y como se explicará más adelante. El resto de los campos de las opciones de la pregunta son autodescriptivos, a excepción del campo ``points``, el cual hace referencia al número de escaños totales asignables a las opciones de la pregunta (será un valor distinto de 0 siempre y cuando se vaya a aplicar un recuento que emplee escaños). En el caso de que la votación tenga más de una pregunta, en el JSON vendrá una lista de preguntas, con el mismo formato indicado anteriormente (cada una con su tipo de recuento y sus opciones).

Por otro lado, en el controlador ``views.py`` del módulo de *postprocesado*, existe un método llamado ``post``, el cual controla qué recuento es aplicado a cada pregunta entrante mediante el parámetro ``type`` indicado en el JSON. Una vez leído el tipo de recuento, el método post llama a la función correspondiente para que se aplique, tal y como se puede observar en el siguiente código:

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

#### Recuento Borda

El recuento *Borda* es un proceso electoral ideado en el año 1770 por el matemático francés Jean-Charles de Borda, en el cual se elige un determinado número *n* igual o inferior al número de candidatos u opciones existentes y a continuación cada elector hace una lista de *n* candidatos (u opciones) ordenados por preferencia. Al candidato u opción preferida se le atribuyen *n* puntos, al segundo *n-1* y así sucesivamente, hasta que a la opción menos preferida se le asigna 1 punto. El resultado final de cada candidato u opción es la suma de los puntos que haya obtenido con cada voto por preferencia.

Aplicado a nuestro sistema, el recuento *Borda* sólo se podrá efectuar sobre las preguntas del tipo orden de preferencia, puesto que es necesario para aplicar este recuento. Adicionalmente, el parámetro *n* será siempre igual al número de opciones de la pregunta, para simplificar el uso del recuento por parte del usuario. En la siguiente tabla se detalla el funcionamiento explicado anteriormente con un *n* igual a 5:

|  Preferencia  |   Opción      | Fórmula | Puntaje |
| :-----------: |:-------------:| :------:|:-------:|
|      1º       |      A        |    n    |    5    |
|      2º       |      B        |   n-1   |    4    |
|      3º       |      C        |   n-2   |    3    |
|      4º       |      D        |   n-3   |    2    |
|      5º       |      E        |   n-4   |    1    |

Habiendo explicado el funcionamiento del recuento, se pasa a mostrar su implementación:

```python
def borda(self, options):
        out = []

        if len(options) == 0:
            raise(Exception('Bad request: There no options'))

        for opt in options:
            votes = 0
            options_number = len(options)
            for i in range(0, options_number):
                votes += opt['votes'][i] * (options_number - i)
            out.append({
                **opt,
                'postproc': votes,
            })

        out.sort(key=lambda x: -x['postproc'])
        return out
```

El método *Borda*, al ser de respuesta por preferencia, recibirá en el campo ``votes`` de cada opción de la pregunta una lista de tamaño igual al número de opciones, cuyo contenido tendrá como primer valor el número de veces que un votante ha elegido esa opción como su preferida, como segundo valor el número de veces que un votante la ha elegido como la segunda más preferida, y así sucesivamente.

Analizando en detalle su funcionamiento, primero comprueba que las opciones de la pregunta no se encuentren vacías, ya que en tal caso no se podría realizar el recuento. Luego, calcula la *n*, la cual siempre será igual al número de opciones de la pregunta. Luego, calcula la puntuación total de cada opción mediante un bucle, en el que por cada una de las opciones se va acumulando su valor total aplicando el método del recuento *Borda*. Por último, se añade el resultado calculado al JSON y se ordena por la puntuación obtenida para enviarlo al módulo de *visualización*.

#### Recuento por Paridad

El recuento por *Paridad* ha sido implementado para que, en caso de ser elegido, se asegure que los votos de las personas de género masculino y los de las personas de género femenino valgan exactamente lo mismo. Este tipo de recuento puede ser muy útil para aquellas votaciones en las que sea muy importante que la representación de ambos géneros sea la misma, sin tener que limitar para ello la participación de ninguna persona en el caso probable de que el número de participantes de ambos géneros no sea el mismo.

Para lograr su implementación, se ha incluido en el módulo *autenticación* el código necesario para que se guarde el género con el que se identifica cada usuario registrado en el sistema, lo cual permitirá relacionar el género de la persona que ha emitido el voto con la opción votada. La implementación del recuento es la siguiente:

```python
def equality(self, options):
        out = []
        n_women = 0
        n_men = 0

        if len(options) == 0:
            raise(Exception('Bad request: There are no options'))

        for opt in options:
            n_women += opt['votes_fem']
            n_men += opt['votes_masc']
        
        if n_men == 0 or n_women == 0:
            for opt in options:
                votes = opt['votes_fem'] + opt['votes_masc']
                out.append({
                    **opt,
                    'postproc': votes,
                })
        else:
            for opt in options:
                if n_women > n_men:
                    votes = opt['votes_masc'] + opt['votes_fem'] * (n_men / n_women)
                else:
                    votes = opt['votes_fem'] + opt['votes_masc'] * (n_women / n_men)

                out.append({
                    **opt,
                    'postproc': round(votes),
                })

        out.sort(key=lambda x: -x['postproc'])

        return out
```

Se ha implementado el recuento de manera que en cada opción de cada pregunta se recibe el número de votos masculinos y el número de votos femeninos que ha obtenido. Con estos datos se puede calcular el número total de participantes masculinos y femeninos de la votación, para hallar así la proporción que hay entre ellos. Luego, se reduce el valor de cada voto del género mayoritario en esa proporción calculada, igualando así el valor de los votos de ambos géneros. Matemáticamente sería de la forma:

![Formula paridad](https://i.ibb.co/SvkyBBB/formula-paridad.png)

Previamente a realizar este recuento, el método comprueba si la pregunta contiene opciones, pues de lo contrario no se podrá ejecutar. Otra cosa que comprueba es si alguno de los dos géneros no tiene representación alguna (0 votantes), lo cual sería desastroso, pues podría provocar divisiones entre 0. Si esto sucede, el método se encarga de no aplicar cociente, pues es imposible igualar los votos ya que el otro género no existe en la votación.

Una vez realizado el recuento de cada opción, se añade el campo ``postproc`` al JSON y se envía al módulo de *visualización*.

#### Recuento por métodos de promedios mayores: Sainte-Laguë y D'Hondt

Los métodos de recuento *Sainte-Laguë* y *D’Hondt* son pertenecientes al *método de promedios mayores*, el cual es un conjunto de fórmulas electorales utilizadas para asignar escaños en sistemas de representación proporcional.

Este método se caracteriza por dividir a través de distintos cocientes los votos conseguidos por las distintas opciones de la pregunta, produciéndose secuencias de cocientes decrecientes para cada opción a medida que se le van asignando escaños para finalmente asignárselos a los promedios que resulten más altos, es decir, se asignarán más escaños a las opciones que más votos hayan obtenido, las cuáles serán las que hayan resultado seguir teniendo un mayor número de votos que el resto tras las sucesivas divisiones de ellos entre el divisor empleado, divisor el cual irá siendo cada vez mayor a medida que a la opción se le van asignando escaños.

Este aumento del divisor del cociente se producirá solo si el número de escaños asignados a esa opción aumenta, por lo que permitirá a opciones que no han conseguido tantos votos y por tanto tantos escaños obtener también algunos. Los distintos cocientes a emplear son los que reciben el nombre de *Sainte-Laguë* o *D’Hondt*, manteniéndose el método del reparto de escaños inalterado entre ellos.

El método o cociente de *Sainte-Laguë* debe su nombre al matemático francés André Sainte-Laguë. Este método resulta ser uno de los que consiguen una mayor proporcionalidad a la hora de asignar escaños. Esto es debido a que no se pueden asignar a las distintas opciones un número decimal de escaños, por lo que nunca se podrá alcanzar una proporcionalidad exacta. En consecuencia, se han ideado múltiples métodos para el reparto de escaños y ha resultado ser que *Sainte-Laguë* es uno de los más proporcionales. Este método es aplicado en Alemania, Noruega, Suecia y Dinamarca, entre otros países y su cociente es expresado de la siguiente manera:

![Fórmula Sainte-Laguë](https://i.ibb.co/72p4jvM/sdsd.png)

Por otro lado, el método o cociente *D’Hondt* fue creado por el jurista belga Victor d’Hondt en el año 1878. En contraposición con *Sainte-Laguë*, *D’Hondt* tiende a favorecer un poco más a las opciones con más votos, siendo así un poco menos proporcional. Como se comentó en la introducción, el sistema *D’Hondt* es empleado en multitud de países. La fórmula de su cociente es la siguiente:

![Fórmula D'Hondt](https://i.ibb.co/n3SgJZw/dhondt.png)

La implementación de estos métodos de recuento en decide se ha llevado a cabo de la siguiente manera:

```python
def proportional_representation(self, options, type):
        out = []
        votes = []
        points_for_opt = []
        multiplier = 2 if type == 'SAINTE_LAGUE' else 1
        points = options[0]['points']
        zero_votes = True

        for i in range(0, len(options)):
            votes.append(options[i]['votes'])
            points_for_opt.append(0)
            if zero_votes is True and options[i]['votes'] != 0:
                zero_votes = False

        if zero_votes is False:
            for i in range(0, points):
                max_index = votes.index(max(votes))
                points_for_opt[max_index] += 1
                votes[max_index] = options[max_index]['votes'] / (multiplier * points_for_opt[max_index] + 1)

        for i in range(0, len(options)):
            out.append({
                **options[i],
                'postproc': points_for_opt[i],
            })

        out.sort(key=lambda x: (-x['postproc'], -x['votes']))
        return out
```

Puesto que ambos métodos se realizan de la misma manera y sus cocientes son tan parecidos, se ha optado por implementarlos ambos en el mismo método, con el fin de no generar código repetido. En este método, se comprueba qué tipo de recuento hay que aplicar, y en función de él se declara el valor de la variable ``multiplier``, la cual será 2 en el caso de *Sainte-Laguë* y 1 en el caso de *D’Hondt*. Esta variable se encargará de adecuar el cociente al tipo de recuento en cuestión que haya que aplicarse. Luego, se comprueba que la pregunta contenga opciones, de lo contrario no se podría ejecutar el recuento.

Una vez que todo está configurado y comprobado, se procede a realizar el algoritmo de recuento, el cual ejecuta el comportamiento del promedio mayor explicado anteriormente. Terminado el recuento, se añade el número de escaños correspondientes a cada opción al JSON y se envía al módulo de *visualización*.

#### Recuento por métodos del resto mayor: cocientes Hare, Droop e Imperiali

Al igual que ocurre con los métodos de *Sainte-Laguë* y *D’Hondt*, los métodos *Hare*, *Droop* e *Imperiali* pertenecen a un conjunto de métodos, en este caso llamados de *resto mayor* o *métodos de cociente y residuo electoral*. Y de nuevo estamos frente a métodos que son un conjunto de fórmulas electorales utilizadas para asignar escaños en sistemas de representación proporcional.

El *método del resto mayor* consiste en dividir el número de votos totales emitidos de la pregunta entre un cociente determinado (*Droop*, *Imperiali* o *Hare*), el cual representará el número de votos necesarios para obtener un escaño. Una vez calculado el cociente, se dividirá entre él el número de votos que ha obtenido cada opción. El resultado de esta operación estará compuesto normalmente por una parte entera y un resto fraccional, las cuales resultarán claves. La parte entera dictará el número de escaños que habrá que asignarle a cada opción, lo cual dejará normalmente algunos escaños sin asignar, por lo que entonces se reordenarán las opciones en función de sus restos, de mayor a menor, y se les irá asignando los escaños que faltaban por repartir hasta que se repartan todos.

A continuación, se detallarán los tres cocientes implementados.

El cociente *Hare* fue desarrollado por el matemático alemán Niemeyer y promovido por el jurista inglés Sir Thomas Hare. Su efecto es menos favorable a las opciones con mayor número de votos si lo comparamos con *Droop* o *Imperiali*. La fórmula del cociente es la siguiente:

![Cociente Hare](https://i.ibb.co/R9Vtw6n/hare.png)

Por otro lado, el cociente *Droop* desencadena un efecto más favorable a las opciones con un mayor número de votos, aunque menos que con el sistema *Imperiali*. Se usa en varios países, como Irlanda, Malta o Australia. La fórmula de su cociente es:

![Cociente Droop](https://i.ibb.co/4NQVKDj/droop.png)

Por último, el cociente Imperiali tiene el efecto más favorable a las opciones con un mayor número de votos de los tres cocientes implementados. Fue usado por Italia. Su cociente es:

![Cociente Imperiali](https://i.ibb.co/1rfvnmS/imperiali.png)

Como *Hare*, *Droop* e *Imperiali* son recuentos que se realizan de la misma forma y solo varía su cociente, se han implementado de manera que los tres comparten un método principal llamado ``largest_remainder``, el cual ejecutará el reparto de escaños según dicta el método del resto mayor tras comprobar que la pregunta entrante contiene opciones en su JSON. El cociente a usar le llega a este método a través de tres métodos secundarios, uno para cada tipo de cociente (*Hare*, *Droop* o *Imperiali*), en los que el cociente es calculado. Todo el código se muestra a continuación:

```python
def largest_remainder(self, options, q, points, zero_votes):
        out = []
        e = []
        r = []

        if not zero_votes:
            if len(options) == 0:
                raise(Exception('Bad request: There are no options'))

            for opt in options:
                if q == 0:
                    ei = 0
                else:
                    ei = math.floor(opt['votes'] / q)
           
                e.append(ei)
                r.append(opt['votes'] - q * ei)

            k = points - sum(e)

            for x in range(k):
                grtst_rest_index = r.index(max(r))
                e[grtst_rest_index] = e[grtst_rest_index] + 1
                r[grtst_rest_index] = -1

        cont = 0
        for opt in options:
            out.append({
                **opt,
                'postproc': 0 if zero_votes else e[cont],
            })
            cont += 1

        out.sort(key=lambda x: (-x['postproc'], -x['votes']))
        return out
```
```python
def hare(self, options):
        total_votes = 0
        points = None

        for opt in options:
            if points is None: points = opt['points']
            total_votes += opt['votes']

        if points == 0:
            q = 0
        else:
            q = round(total_votes / points)

        return self.largest_remainder(options, q, points, total_votes == 0)
```
```python
def droop(self, options):
        total_votes = 0
        points = None

        for opt in options:
            if points is None: points = opt['points']
            total_votes += opt['votes']

        q = round(1 + total_votes / (points + 1))

        return self.largest_remainder(options, q, points, total_votes == 0)
```
```python
def imperiali(self, options):
        total_votes = 0
        points = None

        for opt in options:
            if points is None: points = opt['points']
            total_votes += opt['votes']

        q = round(total_votes / (points + 2))

        return self.largest_remainder(options, q, points, total_votes == 0)
```

## Visión global del proceso de desarrollo
Tanto las tareas de desarrollo elegidas por el equipo de trabajo, como las incidencias puestas por otros módulos a nuestro subsistema, han seguido un mismo proceso de desarrollo definido por los coordinadores en las partes comunes y por el grupo de trabajo en las partes específicas a nuestro módulo. A continuación se expone este proceso, usando como ejemplo una de las incidencias creadas en nuestro submódulo, la [#292](https://github.com/egc-guadalentin/decide/issues/292).

### Publicación de la incidencia
Las incidencias pueden ser publicadas por el coordinador del grupo o por otros módulos. La incidencia elegida como ejemplo es una incidencia interna, por lo que ha sido creada por el coordinador de postprocesado, usando la plantilla de gestión de incidencias especificada en la sección de gestión de incidencias.

<img src="https://imgur.com/HqKD5IU.png" title="Incidencia 292" />

Para cada incidencia, se detalla una descripción del problema, las necesidades del subsistema y propuestas de mejora relacionadas con la incidencia. Las tareas son asignadas de forma voluntaria por el miembro del equipo que desee implementar la funcionalidad; si esta persona tarda demasiado tiempo en implementar la funcionalidad o desaparece, el equipo puede asignarle la tarea a otro miembro. Esta incidencia es asignada, en este caso a [Daniel Sánchez Baleyrón](https://github.com/danimilles). Por último, a esta incidencia se le añaden etiquetas que identifican el estado de la incidencia, el tipo de incidencia y la prioridad de la misma. Concretamente, esta incidencia tiene como estado _abierta_, una prioridad _alta_ y es de tipo _resolución error_.

La herramienta usada para la publicación y gestión de incidencias es GitHub, a través de su funcionalidad para crear proyectos con tableros Kanban, como puede observarse en la siguiente imagen.

<img src="https://i.imgur.com/e8qftet.png" title="Tablero Kanban" />

Las incidencias no contemplan únicamente incrementos funcionales y resolución de errores; también pueden crearse para tareas de documentación y desarrollo de pruebas.

### Preparación del entorno de trabajo e implementación de la incidencia
En el caso de que el entorno de desarrollo esté preparado, la única tarea que se debe realizar antes de implementar es crearnos una rama de feature, siguiendo la política de ramas definida para nuestro grupo. Concretamente, la rama que Daniel creó para la implementación de esta incidencia es [postprocesado-#292](https://github.com/egc-guadalentin/decide/tree/postprocesado-%23292). El siguiente paso es obtener la rama creada en nuestro entorno local de trabajo, para poder trabajar. En este caso, el cambio implementado por Daniel consistió en resolver un aviso que se reportaba en la ejecución de las pruebas del módulo de postprocesado. Concretamente, este aviso indicaba un mal olor sintáctico en la definición de un ``if``: se usaba la expresión ``is not`` con un literal, cuando en este tipo de comparaciones se recomienda usar ``!=``.

Una vez realizada la implementación, se deben actualizar las pruebas unitarias en base a los cambios realizados, para adaptarlos y evitar que fallen. Seguidamente, se deben ejecutar las pruebas para comprobar que la adaptación se ha realizado correctamente y que la implementación realizada no ha introducido un _bug_ en nuestro módulo, lo cual se realiza con el comando ``python manage.py test postproc``.

Si las pruebas se ejecutan sin fallos, la funcionalidad está lista para ser subida al repositorio. Para ello, se realizará un _commit_ siguiendo la política de _commits_ del equipo de trabajo y se subirá a la rama de feature.

La funcionalidad implementada puede subirse a su rama de feature en el repositorio sin pruebas, pero no podrá ser fusionada con otras ramas hasta que las pruebas no estén implementadas.

Para la implementación, nuestro equipo usa la herramienta [PyCharm](https://www.jetbrains.com/es-es/pycharm/), un IDE de Python desarrollado por JetBrains. Para la obtención de la rama y la realización del commit y la subida al repositorio se utiliza el cliente de Git [GitKraken](https://www.gitkraken.com/). Por último, para el despliegue local de la aplicación _decide_, nuestro equipo usa dos entornos distintos, dependiendo de las preferencias de los miembros del equipo: VirtualBox con Ubuntu Server 20.04 o WSL2.

### Gestión de ramas e integración continua
Cada commit que se realiza al repositorio provoca una ejecución de los servicios de integración continua existentes en el repositorio. Nuestro repositorio _decide_ hace uso de los servicios de [Travis CI](https://travis-ci.com/) y de [Codacy](https://www.codacy.com/).

En primer lugar, Travis CI construye un entorno virtual preparado para arrancar el proyecto A continuación, se encarga de ejecutar todas las pruebas existentes en el sistema. Una vez ejecutadas, Codacy analiza el código fuente en busca de malos olores, problemas de seguridad y otras incidencias de código, además de usar el reporte de cobertura de código generado al ejecutar las pruebas para mostrar esta métrica.

Es fundamental asegurar que el proceso de integración continua se ha ejecutado correctamente sin fallos para poder distribuir la funcionalidad implementada al resto de grupos, moviendo el código de la funcionalidad a otras ramas. Por ello, antes de realizar _pull request_ alguna, es imperativo comprobar que el _build_ de Travis reporta que todas las pruebas han pasado satisfactoriamente. En el caso de la incidencia #292 no se pudo realizar este proceso porque la integración continua no estaba configurada correctamente aún en el repositorio.

En el caso de que la integración continua funcione correctamente y los tests no pasen, es obligatorio solucionar los errores reportados antes de incorporar la funcionalidad a cualquier rama. Para ello, se podrá trabajar en la misma rama de feature en la que se ha implementado la funcionalidad.

En la siguiente imagen se puede observar la _pull request_ realizada por Daniel para incorporar su funcionalidad a la rama develop del módulo. Esta fue revisada por el coordinador e incorporada por Daniel.

<img src="https://imgur.com/s3YwD7R.png" title="Pull request 1" />

Después de comprobar con la integración continua que las pruebas pasan y la integridad del sistema no ha sido corrompida por la nueva funcionalidad, el código debe ser distribuido para el equipo de trabajo. Para ello, se realiza una _pull request_, de nuestra rama a la rama ``postprocesado-dev``. Se recomienda la _pull request_ porque permite revisar los cambios implementados antes de incorporar los cambios a la rama. El coordinador se encarga, una vez realizada la pull request, de revisar los cambios y resolver los conflictos junto con el desarrollador asignado. Finalmente, la funcionalidad se incorpora a la rama ``postprocesado-dev``.

<img src="https://imgur.com/7DP48UU.png" title="Pull request 2" />

Si la funcionalidad incluida en la rama develop del módulo contiene fallos, por lo que las pruebas no pasan en Travis, se deberá crear una incidencia para resolver estos problemas y crear una nueva rama de feature para la nueva implementación.

En el momento en el que el equipo de trabajo considere que hay un incremento funcional desarrollado en ``postprocesado-dev`` suficiente, o si un coordinador de otro grupo lo solicita, se realizará una _pull request_ para incorporar los cambios realizados por nuestro módulo en la rama ``develop`` global. Esta _pull request_ se realizará desde la rama ``postprocesado``, por lo que habrá que realizar una pull request previa desde ``postprocesado-dev`` a ``postprocesado``. Otro coordinador revisará el código y solucionará los conflictos con el coordinador que ha publicado la _pull request_. Finalmente, la funcionalidad se incorpora a la rama ``develop``.

<img src="https://imgur.com/6MAu8S7.png" title="Pull request 3" />

Si la funcionalidad incluida en la rama develop contiene fallos, por lo que las pruebas no pasan en Travis, se deberá crear una incidencia para resolver estos problemas y crear una nueva rama de feature para la nueva implementación, realizando todo el proceso descrito.

### Publicación de una nueva versión
Una vez los equipos terminan sus implementaciones y las incluyen en ``develop``, se prueba todo el sistema, comprobando que funciona y que el servicio de integración continua ejecuta todas las pruebas satisfactoriamente. En ese caso, los coordinadores en reunión de coordinación deben publicar una nueva versión del proyecto.

Para ello, se crea una rama de release a partir de ``develop``. La rama que se ha creado para la publicación es [release-3.2021](https://github.com/egc-guadalentin/decide/tree/release-3.2021), siguiendo la política de versionado definida. A continuación se realizan en la nueva rama los cambios en el código necesarios para publicar la nueva versión. Una vez realizados estos cambios, se comprueba por última vez que el servicio de integración continua ejecuta las pruebas satisfactoriamente. Posteriormente, se publica una _pull request_ a ``master``, para poner en producción los cambios realizados. En la siguiente imagen se puede observar la _pull request_ realizada.

![Pull request release](https://i.imgur.com/PXmVx10.png)

El siguiente paso es asignar una etiqueta de versión al incremento funcional puesto en producción. Para ello, se usa la herramienta de gestión de _tags_ y _releases_ de [GitHub](https://github.com/egc-guadalentin/decide/releases), creando una nueva publicación siguiendo la política de versionado del proyecto. Como se puede observar en la siguiente imagen, la _tag_ es la **v3.2021**.

![Release](https://i.imgur.com/HZEfOqZ.png)

Por último, se realiza una _pull request_ desde la rama de release a ``develop`` para incluir la versión en producción en la rama de desarrollo, y así poder empezar a desarrollar el siguiente incremento funcional.

### Despliegue
El despliegue se realiza a través de la herramienta de integración continua [Travis CI](). Nuestro módulo usa la rama ``postprocesado`` para realizar su despliegue, modificando ligeramente el archivo travis.yml, como puede observarse en la gestión del despliegue. Básicamente, todo commit realizado a la rama de ``postprocesado`` se despliega en el servicio [Heroku](https://www.heroku.com/) si el servicio de integración continua ejecuta satisfactoriamente todas las pruebas.
### ¿Y si se descubre que la implementación falla una vez está en producción?
Una vez se publica una nueva versión en producción, puede ocurrir que alguna de las funcionalidades implementadas no funcione correctamente. Esto puede ser debido a que las pruebas realizadas no comprueben la casuística concreta del fallo. Cuando esto ocurre, el módulo cuya funcionalidad falle en producción deberá realizar una rama de _hotfix_ para solucionarlo. La rama se crea desde ``master``. Una vez arreglado el fallo, se realiza el mismo proceso descrito en la publicación de una nueva versión.

## Entorno de Desarrollo
El entorno de desarrollo utilizado para el progreso exitoso del proceso software puede variar según la opción que haya utilizado cada miembro del grupo. Principalmente se recomienda el uso de Linux como sistema operativo debido a que tiene soporte de docker, pero teniendo en cuenta que la mayoría del equipo no dispone del sistema operativo se abren dos opciones igual de válidas, por una parte la instalación de una máquina virtual desplegada en **VirtualBox** y la otra, **Windows Subsystem for Linux** (WSL), es una capa de compatibilidad desarrollada por Microsoft para correr ejecutables de **Linux**.
A continuación, se expondrán los pasos para la correcta instalación, teniendo en cuenta los subsistemas necesarios para tener el entorno de desarrollo totalmente operativo.

### VirtualBox
Para empezar expondremos un manual de configuración del entorno en virtualBox con el objetivo de tener una máquina virtual de **Ubuntu 20.4 Server** desplegada. También expondremos la instalación del subsistema de **PuTTY** en el sistema anfitrión para interactuar con la máquina virtual de manera más ágil.

Los prerrequisitos para poder empezar son:
* Tener **[VirtualBox](https://www.virtualbox.org/wiki/Downloads)** instalado en el equipo. Se precisa la versión 6.0 o superior.
* Tener una imagen del sistema operativo **[Ubuntu 20.04 Server](https://ubuntu.com/download/server)**. Se requiere un archivo .iso que está disponible en la tercera opción del link.
* Instalar **[PuTTY 0.74](https://www.putty.org/)**.

Tras la correcta instalación de VirtualBox procederemos a la creación de la máquina virtual. El nombre  es trivial, se aconseja añadir la palabra “Ubuntu” para que el tipo y versión se rellenen automaticamente. Si no se rellena solo, recordar que el tipo debe de ser “Linux” y automáticamente la versión será “Ubuntu (64-bits)”.

Con poner una configuración de 1 GB de RAM y 35 GB de disco será más que suficiente para soportar el proceso software sin que haya problemas de espacio.

Antes de iniciar la máquina, se requiere ajustar la configuración. Añadiremos una unidad óptica cuyo contenido será el archivo .iso que se descargó en los prerrequisitos. Configuración > Almacenamiento, aparecerá el “Controlador:IDE” con una unidad vacía, si la seleccionamos se nos desplegará a la izquierda de la interfaz los atributos e información. En unidad óptica aparece el símbolo de un cd-rom con una flecha apuntando hacia abajo en la esquina inferior derecha del dibujo. Selecciónelo y elija el archivo de la imagen de ubuntu.

Una vez seleccionado, active la opción de “CD/DVD vivo” y acepte los cambios hechos.

Ya está listo para arrancar la máquina virtual, empezará un proceso de instalación donde lo único que debe cambiar es la asignación de idioma del teclado e interfaz e introducir un nombre y usuario.

Si quiere proceder a la instalación de un cliente SSH (PuTTY) descrita antes, al final de la instalación debe marcar la opción “instalar el servicio openSSH”.

**IMPORTANTE:** Una vez finalizada la instalación, antes de arrancar la máquina nuevamente, recuerde que debe eliminar la unidad óptica.

La máquina virtual está instalada y lista para arrancar, solo deberá introducir el usuario y la contraseña que puso en la instalación y ya podrá empezar a utilizarla.

Se fijará en que la máquina no tiene interfaz, eso es debido a que la versión de Ubuntu carece de ella, lo cual no es necesario y ahorra un gran consumo de recursos. Aun así, más adelante se explicará el proceso para instalar una interfaz gráfica.

#### PuTTY y conectarse a la máquina virtual.
Antes de poder arrancar PuTTY deberá modificar unos parámetros de la máquina virtual debido a que el servidor SSH se despliega por defecto en el puerto SSH de su máquina virtual. Para ello: Configuración > Red > Reenvío de Puertos. Una vez hecho esto se abrirá una pestaña donde tendremos que ingresar dos puertos:

| Nombre | Protocolo | IP Anfitrión | Puerto Anfitrión | IP Invitado | Puerto Invitado |
| :---         | :---           | :---          | :---          | :---          | :---          |
| SSH   | TCP     |     | 2223 | | 22 |
| DECIDE     | TCP |      | 8000 | | 8000 |

##### Tabla de las reglas de puertos de una máquina virtual

Una vez aplicado los cambios es momento de iniciar PuTTY, en la interfaz deberemos modificar el “Host Name” por “localhost”, el “Port” por “2223” y, por último, antes de abrir la conexión en “Saved” Sessions” introducir “UbuntuLocal”.

Una vez hecha todas estos cambios y teniendo el tipo de conexión en SSH, es hora de iniciar PuTTY. Debes tener en cuenta que tienes que tener iniciada la máquina virtual para poder establecer la conexión.

Una vez conectado, se nos pedirá usuario y contraseña que son los mismos que se indicaron en la instalación. Y con esto ya estaría todo operativo.

### WSL
Hay que nombrar que dos miembros de nuestro grupo tiene la version WSL 2.0, por ello vamos a explicar como instalarlo.

Antes de instalar Linux en Windows, tendremos que habilitar la característica “Subsistema de Windows para Linux”, donde tendremos que abrir PowerShell con permisos elevados y ejecutar el siguiente código:

```  dism.exe /online /enable-feature /featurename:Microsoft-Windows-Subsystem-Linux /all /norestart ``` 

Para instalar y actualizar a WSL 2, esperamos a reiniciar, y tendremos que proceder a la comprobación de los requisitos, donde tendremos que verificar la versión, pulsando la tecla del logotipo de Windows + R, escribimos winver y aceptamos.

Ahora tendremos que habilitar la característica "Plataforma de máquina virtual", para ello tendremos que abrir de nuevo PowerShell con permisos elevados y ejecutamos el siguiente código:

``` dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart ```

Acto seguido, reiniciamos para completar la instalación de WSL. Ahora descargamos el paquete del kernel de **[Linux](https://wslstorestorage.blob.core.windows.net/wslblob/wsl_update_x64.msi)**. Ejecutamos el paquete especificado. Una vez completada la instalación, abrimos de nuevo el PowerShell y ejecutamos este comando para establecer WSL 2 como versión predeterminada:

``` wsl --set-default-version 2 ```

Ahora tendremos que abrir Microsoft Store y seleccionar la distribución de Linux que queramos, para ello en nuestro caso seleccionamos Ubuntu en la sección de dicha distribución de Linux y lo obtenemos.

Llegados a este punto, tendremos que crear una cuenta de usuario principal con su respectiva contraseña, y ya habremos instalado y configurado correctamente una distribución de Linux integrada con Windows.

### Ubuntu
Para la instalación de Ubuntu, lo primero que debemos hacer es descargar la imagen del Sistema Operativo, para eso lo recomendable es entrar en **[Canonical](https://canonical.com/)**, y desde allí dentro de "Products" descargar la ultima versión de **[Ubuntu](https://ubuntu.com/#download)** disponible. 

Una vez descargado, tendremos la posibilidad de grabar la ISO en una memoria USB, para este proceso tendremos que utilizar un programa externo, como por ejemplo **[Rufus](https://rufus.ie/)**, donde nos permitirá crear una memoria USB de arranque.

Después de tener preparada la imagen, apagremos el ordenador y configuraremos la BIOS para que el ordenador arranque a partir de esa memoria USB, reiniciamos y comenzará el proceso de instalación de Ubuntu.

Continuamos, y en el siguiente paso el ayudante nos dejará configurar el idioma y repartición del teclado

Seguimos con la instalación, donde en el siguiente punto nos dejará escoger el tipo de instalación que deseamos hacer, como opción recomendada la instalación normal, donde podremos elegir si queremos bajar actualizaciones a la vez que instalamos el sistema operativo.

El asistente de instalación nos permite elegir una serie de opciones, donde podremos utilizar todo el disco duro o abrir el gestor de particiones de Ubuntu , donde lo aconsejable es ponerlo en modo automático, y crear al menos las particiones:

``` /home - aquí guardaremos todos nuestros propios datos particulares. ```

``` /boot - aquí tendremos el gestor de arranque. ```

Mientras se copian los datos y se aplican las configuraciones seleccionadas, tendremos que concluir varias configuraciones, como elegir nuestra región, y la de crear una cuenta de usuario principal con su respectiva contraseña. Después de todo lo llevado a cabo habremos configurado Ubuntu.

Una vez finalizada la instalación deberíamos comprobar si tenemos la ultima versión, podemos hacerlo fácilmente abriendo la terminal y ejecutando el siguiente comando: 

``` sudo apt update && sudo apt upgrade ```

## Gestión de incidencias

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

#### Ejecución del proceso definido para incidencias externas

En este apartado se va a mostrar cómo se ha ejecutado el proceso de gestión de incidencias definido anteriormente en una incidencia gestionada por el grupo Decide Guadalentín.  Para este ejemplo hemos seleccionado la incidencia relacionada con el guardado de un voto, en la cual, participan los subsistemas cabina de votación y votaciones.

Una tarea del equipo de cabina era soportar preguntas de múltiple opción y de orden de preferencia. Al añadir los diferentes tipos de preguntas, fue necesario modificar [el encriptado y guardado de votos](https://github.com/egc-guadalentin/decide/commit/8e6a4392efb1f616862ed0b65d40bc2cf4c77534). Hasta el momento, solo se recibía un par de valores, alpha y una beta, correspondiente a la encriptación de una opción seleccionada, pero tras la modificación, podían enviarse tantas alphas y betas como opciones fueran seleccionadas. Esto, dio lugar a que el recuento de los votos (tally) diera un error al ejecutarse, pues no soportaba más de una opción encriptada.

Una vez detectado el problema, el equipo de la cabina se lo comunicó al subsistema de votaciones a través de una incidencia ([Issue 145](https://github.com/egc-guadalentin/decide/issues/145)) que cumple con la plantilla anteriormente definida.

Puesto que estaba siendo compleja la resolución de la incidencia, el coordinador de votaciones se puso en contacto con la coordinadora de cabina de votación para concertar una reunión a través de una videollamada. Todo ello, con el fin de detectar cuál era el problema y darle una posible solución.

Tras un largo rato de debate, sacamos en claro que era necesario que el voto almacenara una cadena de texto formada por las alphas separadas por comas, una cadena de texto formada por las betas separadas por comas y la primary key de la pregunta, para que al implementar las votaciones con múltiples preguntas, el [recuento](https://github.com/egc-guadalentin/decide/commit/1e5ea9828a0b3b0861c2a29e23e8e547face41df) no se tuviera que modificar de nuevo.

Finalmente, gracias al proceso de gestión de incidencias y a la integración continua entre los equipos, al unir las implementaciones de los distintos subsistemas el flujo referido a las votaciones funcionaba correctamente.

### Gestión de incidencias internas

Las incidencias internas serán la respuesta a las tareas de implementación de funcionalidades, subsanación de errores o cualquier otra acción que implique el desempeñar un trabajo sobre el subsistema. Este es un aspecto clave de las incidencias internas, pues a diferencia de las incidencias externas, **sólo se podrán crear incidencias internas para aquellas tareas que no incumban en ningún aspecto a personas o código de otro subsistema distinto al de Postprocesado**.

Estas incidencias internas deberán ser creadas a partir de la misma [plantilla](https://github.com/egc-guadalentin/decide/wiki/Plantilla-para-la-gesti%C3%B3n-de-incidencias.) en la que se basan las incidencias externas, aunque con un detalle, y es que en el título no habrá que indicar un *subsistema origen* ni un *subsistema destino*. Todos los demás aspectos de la plantilla se mantienen de la misma manera en la que se ha definido en la creación de las incidencias externas, tales como la información que debe contener para facilitar a la persona asignada la resolución de la tarea, la especificación de elementos de prioridad, estado y tipo mediante etiquetas, etc.

Una vez que se identifica una tarea que ha de desempeñar algún miembro del equipo, ya sea tras una reunión o por circunstancias que así lo requieran, el coordinador del subsistema Postprocesado será el encargado de poner en marcha el proceso de creación y asignación de la incidencia asociada a dicha tarea. En primer lugar, será él el que recopilará la información necesaria para cumplimentar la plantilla de la incidencia. En ella, deberá establecer un título, explicar la descripción del problema, especificar del problema (si es necesario), enumerar las necesidades del subsistema (en este caso, siempre será Postprocesado) y por último aportar las propuestas de mejora referentes a esa tarea. Finalmente, asignará la incidencia a aquel miembro o a aquellos miembros del equipo de Postprocesado que deba o deban ejecutarla y añadirá las correspondientes etiquetas para que de un vistazo se pueda comprender el tema de la incidencia.

Una vez que la incidencia está perfectamente cumplimentada y lista para ser atendida, la responsabilidad de mantenerla actualizada y cerrarla en el momento que se haya dado respuesta a la tarea pasa a ser de la o las personas asignadas. Esto quiere decir que esta/s persona/s deberá/n actualizar el estado en el que se encuentra la incidencia (Por Hacer, En Progreso, Para Revisar o Terminada) con el fin de que el tablero de incidencias refleje el estado actual del proyecto. Asimismo, será sumamente importante que la o las persona/s que tengan asignada una incidencia ya finalizada la cierren. La única responsabilidad que sigue teniendo el coordinador del equipo sobre las incidencias ya asignadas es la de actualizar la etiqueta referente al estado una vez cerrada, aunque en casos excepcionales podrán ser los asignados los que lo hagan.

En el caso de que el/los asignado/s a una incidencia requieran de más información sobre como realizar la tarea correspondiente o se encuentre/n con algún problema que no se pueda resolver de manera aislada, deberá/n ponerse en contacto con el coordinador del equipo para concertar una reunión privada (en el caso de que no sea necesaria la asistencia del resto del equipo) o grupal en la que exponer los problemas encontrados para así poder darles solución.

A continuación, se detallan algunas incidencias que han sido creadas siguiendo las directrices antes mencionadas:

* Se requiere implementar tests negativos del recuento Sainte-Laguë ([Issue 284](https://github.com/egc-guadalentin/decide/issues/284)).

* Se solicita la realización de la documentación que recoja la descripción del sistema ([Issue 261](https://github.com/egc-guadalentin/decide/issues/261)).

* Es de gran prioridad subsanar los errores de la herramienta de integración continua Travis ([Issue 350](https://github.com/egc-guadalentin/decide/issues/350)).

#### Ejecución del proceso definido para incidencias internas

En este apartado se va a mostrar cómo se ha ejecutado el proceso de gestión de incidencias definido anteriormente para las incidencias internas. Para este ejemplo se ha seleccionado la [Incidencia 287](https://github.com/egc-guadalentin/decide/issues/287), relacionada con la realización de test's negativos relativos al algoritmo de recuento Droop y asignada al miembro de Postprocesado Jorge Raposo Díaz. A continuación, se incluye una captura de las actualizaciones que ha ido sufriendo la incidencia para un visionado más cómodo del ejemplo.

![Incidencia 287](https://i.ibb.co/CPnXdRy/evidencia-issue.png)

Como se puede observar en la imagen, el 9 de enero (6 días antes de la toma de la captura) el coordinador de Postprocesado José Ramón Fernández de la Rosa creó la incidencia siguiendo la plantilla establecida, la añadió a la columna *To Do*, se la asignó a la persona encargada de completar la tarea y por último añadió las etiquetas correspondientes.

Una vez que el miembro asignado comienza el desarrollo de la tarea un día después, movió la incidencia de la columna *To Do* a la columna *In Progress*, para indicar que esa incidencia estaba siendo atendida. Dos horas después, siguiendo las directrices del proyecto en cuanto a la gestión de la configuración, el miembro asignado realizó un *commit* dando solución a la incidencia y referenciándola en su título.

En ese momento, la incidencia se coloca en la columna *To Review*, puesto que ha sido finalizada con éxito y ha de ser revisada antes de ser incluida a la rama ```postprocesado-dev```. Una vez realizadas las revisiones y comprobaciones correspondientes, el miembro ejecutó el *merge* de su rama de trabajo con la rama de desarrollo del subsistema Postprocesado, dando así por finalizada la incidencia al moverla ya por última vez a la columna *Done* y dándola por cerrada. Por último, el coordinador actualizó la etiqueta de estado de la incidencia, tal y como está establecido.

## Gestión del código fuente
### Herramienta de gestión de repositorio
La tecnología de gestión de repositorios que se usará para el seguimiento y control del código será **[Git](https://git-scm.com/)**, y el repositorio se alojará en **[GitHub](https://github.com/)** **([Decide Guadalentin](https://github.com/egc-guadalentin/decide))**. Este repositorio contendrá el proyecto sobre el que trabajaremos todos los grupos. <br>
### Usage Model: Gestión de ramas, guía para hacer commit y restricciones
El proceso que seguiremos para la gestión de las ramas será **[GitFlow](https://www.atlassian.com/es/git/tutorials/comparing-workflows/gitflow-workflow)** adaptado a las particularidades del proyecto. Contaremos con cinco tipos de ramas, la rama **master**, la rama **develop**, las ramas de funcionalidad (**feature**), las ramas de parches (**hotfix**) y las ramas de versionado (**release**). A nivel de proyecto se comparte la gestión de las ramas **master** y **develop**, mientras que la gestión del resto de ramas será específica de nuestro módulo (**postprocesado**):
* La rama **[master](https://github.com/egc-guadalentin/decide/tree/master)** contendrá las versiones estables del proyecto. Todo commit que hagamos a esta rama debe ser estable y estar listo para su despliegue y puesta en producción. Únicamente se subirán cambios a esta rama en los dos siguientes casos: En el lanzamiento de una nueva versión, en cuyo caso el commit realizado será resultado de la incorporación a **master** de la correspondiente rama **release**, o en caso de aplicar un parche que solucione una incidencia de producción, donde el commit resultará de la incorporación de una rama **hotfix**. Los commits a master solo los podrán hacer los coordinadores de los grupos, y tendrán que ser revisados por el resto de coordinadores para conseguir una aprobación unánime. De master se sacarán la rama **develop** común, y cuando se del caso, las **hotfix**.
* En cuanto a la rama **[develop](https://github.com/egc-guadalentin/decide/tree/develop)**, habrá una común a todo el proyecto, y una para cada uno de los módulos, que se nombrarán como **[nombredelmódulo-dev](https://github.com/egc-guadalentin/decide/tree/postprocesado-dev)** y se crearán a parir de la **develop** común. En esta rama estará el código en desarrollo de la siguiente versión del proyecto. En ellas se incluirán cada una de las nuevas características que se vayan desarrollando para la siguiente versión del proyecto. 
Cada grupo subirá sus funcionalidades acabadas a la rama **develop** de su grupo y posteriormente se incorporará el código a la **develop** común a todo el proyecto. **Quedará terminantemente prohibido subir a develop funcionalidades que no estén completamente terminadas, es decir, que se haya terminado todo lo especificado en la tarea, que se haya probado, que cuente con los respectivos test unitarios y que haya sido revisada por el coordinador.** A la **develop** de cada grupo se subirán cambios cuando una funcionalidad esté completamente terminada y con test unitarios que prueben su funcionamiento. Cada coordinador se encargará de gestionar la rama **develop** de su grupo, y se deberá supervisar los commits que se realicen a la misma. Preferiblemente será él mismo el que incorpore las ramas de funcionalidad de los desarrolladores de su grupo a su rama **develop** pero esta tarea podrá ser realizada por otro miembro del grupo siempre que el coordinador dé el visto bueno y se encargue posteriormente de revisar el trabajo realizado.
<br><p align="center">![Pull request a develop](https://i.imgur.com/VOjhReU.jpg)</p>
A la rama **develop** común solo harán commits los coordinadores, y será para incorporar los cambios desde la rama **develop** de su grupo, para aplicar un parche (**hotfix**) o para incorporar los cambios de una rama de lanzamiento (**release**). Los cambios subidos a esta **develop** tendrán que ser revisados por al menos otro coordinador a parte del que suba el cambio.
* Las ramas **feature** se crearán a partir de las ramas **develop** de cada grupo y se nombrarán como **[nombredelmodulo-#issueasociada](https://github.com/egc-guadalentin/decide/tree/postprocesado-%2342)**, cuando sea para una funcionalidad nueva cuyo desarrollo haya sido planificado por el módulo sobre el que se va a desarrollar, o como **[nombredelmodulo-moduloquesolicitaelcambio-#issueasociada](https://github.com/egc-guadalentin/decide/tree/postprocesado-visualizacion-%23146)**, cuando es para una tarea que resulta de una solicitud de cambio realizada por otro módulo. Estas ramas serán usadas por los desarrolladores para subir el código en progreso de su funcionalidad. En ellas podrán hacer commit cualquiera de los integrantes del equipo. Se debe hacer commit del progreso de la funcionalidad con la mayor frecuencia posible para evitar posibles pérdidas y asegurar que cualquier integrante del equipo tenga accesible la versión más actualizada del código de los compañeros en caso de necesitarlo. Todos los commits que se realicen a las ramas **feature** seguirán el siguiente **[formato](https://github.com/egc-guadalentin/decide/tree/postprocesado-visualizacion-%23146)**: **nombredelmodulo - #issueasociada - Descripción del commit**. <br> <p align="center">![Commit](https://i.imgur.com/QlOn5CB.jpg)</p>
* Las ramas **hotfix** se crearán a partir de **master** y se nombrarán como **nombredelmodulo-hotfix-#issueasociada-identificadordeversion**. Estas ramas se crean cuando se necesita corregir un error urgentemente en una versión de producción. Una vez arreglado el error, se incorporan los cambios en las ramas **master** y **develop** tanto común como particular. Además, habrá que aumentar el número de la versión de **master**. Los commits hechos a estas ramas seguirán el siguiente formato: **postprocesado - hotfix #issueasociada - Descripción del parche**. Se permitirá subir cambios a estas ramas a los desarrolladores que pertenezcan al módulo donde se ha producido el error a corregir. Estos parches tendrán que ser revisados por el coordinador del grupo, y posteriormente, por el resto de coordinadores, para asegurar que el error ha sido corregido y probado antes de incorporarlo a producción.
* Las ramas de **release** se crearán partir de la rama **develop** común y se nombrarán como **release-identificadordeversion**. Estas ramas llevan el código de la versión que se va a liberar próximamente, sobre ellas se preparará todo el código y se terminarán de pulir los errores y funcionalidades de cara a la puesta en producción. Cualquier desarrollador puede añadir cambios a estas ramas, pero estos cambios tendrán que ser supervisados el coordinador de su respectivo módulo el cual se responsabilizará de que el cambio esté probado y sea funcional y estable. Los commits a estas ramas seguirán el siguiente formato para el caso de nuestro grupo: **nombredelmodulo - release #issueasociada - Descripción del commit**. Una vez finalizada la rama, esta se debe incluir tanto en la rama **develop** tanto común como particular del módulo y en la rama **master**. La incorporación de esta rama sobre las anteriormente mencionadas tendrá que estar supervisada por los coordinadores de todos los grupos.

### Solicitud de merge y resolución de conflictos
El procedimiento que se seguirá para cuando se pretenda hacer una incorporación de una rama a otra de las que necesitan la confirmación de los coordinadores de los módulos (**master** o **develop**) será el siguiente:
* Para el caso en el que es un desarrollador el que quiere incorporar su rama a una rama supervisada, primero deberá hacer el commit y subir todos los cambios a su rama cumpliendo con los requisitos y formatos anteriormente definidos. Posteriormente, deberá realizar una pull request para la incorporación de estos cambios a la rama supervisada. Finalmente, el coordinador revisará los cambios, dará el visto bueno y realizará la incorporación a la rama. La resolución de los conflictos que puedan darse durante el merge la realizarán en conjunto el coordinador y el desarrollador encargado del cambio, ya que el coordinador podría no conocer a fondo la nueva funcionalidad y cometer algún error durante la incorporación por falta de información.
<br><p align="center">![Pull request](https://i.imgur.com/iqpTY9x.jpg)</p>
* Para el caso en el que un coordinador quiera subir las funcionalidades de su grupo a la rama **develop** común, deberá preparar todos los cambios en la rama **develop** de su módulo y asegurarse de que no hay errores, luego tendrá que solicitar una pull request a la rama **develop** común, y por último, otro coordinador revisará los cambios y dará el visto bueno para que, posteriormente, el que ha solicitado la incorporación o él mismo incorporen los cambios. La resolución de conflictos la realizará el coordinador que ha solicitado el cambio y tendrá que ser revisada por otro coordinador, o, en el caso de que sea el coordinador que revisó el cambio el que vaya a realizar el merge, la resolución la hará él mismo junto al que solicitó la incorporación.
<br><p align="center">![Pull request a develop](https://i.imgur.com/Swl9ueA.jpg)</p>
* Para el caso en el que se quiera realizar un lanzamiento en **master**, todos los coordinadores deben revisar los cambios que han hecho en su módulo en la rama **develop** y asegurarse de que todo está en orden. Una vez hecho esto, uno de los coordinadores realizará una pull request, y todos ellos tendrán que revisar los cambios del resto de módulos y comprobar su correcto funcionamiento. Cuando todos los coordinadores estén de acuerdo, se pasará a incorporar todos los cambios en la rama **master**. En caso de que la incorporación venga de una rama **hotfix** el encargado de hacer la pull request será el coordinador del módulo sobre el cual se aplica el parche. La resolución de los conflictos deberá realizarse en conjunto con todos los coordinadores.

### Cliente de Git
Por último, se ha establecido como recomendación, aunque no como obligación el uso de **[GitKraken](https://www.gitkraken.com/)** como cliente para Git. Aunque, como se ha comentado, no es obligatorio, se intentará que la mayor parte de los desarrolladores lo usen, ya que brinda una gran accesibilidad de cara al uso de Git, la gestión de ramas y la resolución de conflictos, lo que facilita el seguimiento de los procesos de gestión de código definidos a personas que no están familiarizadas con esta herramienta de gestión de repositorios o con el uso de procesos como GitFlow, aparte de hacer más fácil el prestar soporte entre los miembros del grupo al trabajar todos con el mismo cliente y tener, por tanto, que lidiar con los mismos posibles problemas.
<br><p align="center">![GitKraken](https://i.imgur.com/CMl7yB1.jpg)</p>

Si no se desea hacer uso de ningún cliente también puede usarse la **[consola](https://codigofacilito.com/articulos/commits-administrar-tu-repositorio)** de Git.

## Gestión de la construcción e integración continua

### Introducción

Para implementar integración continua en el proyecto se han estudiado las diversas técnicas posibles que se podían implementar y las herramientas que se podían utilizar para ello.
  
Finalmente, se ha decidido implementar un sistema de integración continua que permitiera ejecutar un conjunto de instrucciones dentro del repositorio por cada push o pull de cada rama a este, realizando una build que procesa todos los tests del proyecto y los ejecuta, y que ha sido **Travis-CI**,  y otro sistema de integración continua que permitiera realizar un análisis continuo de código y aportar datos acerca de distintos factores de calidad de los que dispone el proyecto, para lo cual se ha optado por implementar la herramienta **Codacy**.
Con ello, se han cubierto diferentes principios de la integración continua, como son mantener un repositorio único para todos los grupos, automatizar los builds o hacer que sean auto-testeables.

### Configuración de Travis-CI
Respecto a la configuración para la implementación de la herramienta Travis-CI, primero se ha activado el uso de la herramienta en el repositorio del proyecto, tal y cómo se ha explicado en las clases prácticas, y tras realizar el primer build y obtener el esperado mensaje de ‘CODACY_PROJECT_TOKEN missing’, se ha obtenido el token que genera la plataforma Codacy y, de nuevo cómo se indica en la práctica, se ha editado las propiedades del build de Travis-CI para incluir esta variable de entorno.

El archivo más importante para la ejecución de Travis-CI, ‘.travis.yml’, que indica la configuración y las instrucciones que debe realizar Travis-CI cuando se lance una build, se ha configurado de forma que, antes de ejecutar el conjunto de instrucciones que se definirán posteriormente, instale las dependencias y librerías que necesita el proyecto y que están definidas en el fichero requirements.txt, la librería ‘codacy-coverage’, cuyo uso se explicará a continuación, y Selenium para las diferentes pruebas de vista integradas en el proyecto con la herramienta Selenium IDE. Tras esto, instala también ChromeDriver y GeckoDriver, que son los dos drivers utilizados en el proyecto para la ejecución de las pruebas de vista con Selenium. Así se permite comprobar el correcto funcionamiento de estas pruebas independientemente del driver usado para lanzarlas. Ambos drivers son descargados, descomprimidos y movidos a la carpeta /usr/bin, que es la ruta que toma por defecto estos drivers como ruta de instalación.

```
install:
  - pip install -r requirements.txt
  - pip install codacy-coverage
  - pip install selenium
  - sudo apt-get install chromium-browser
  - sudo apt-get install -y firefox
  - wget -N https://chromedriver.storage.googleapis.com/87.0.4280.88/chromedriver_linux64.zip
  - unzip chromedriver_linux64.zip 
  - rm chromedriver_linux64.zip
  - sudo mv -f chromedriver /usr/bin
  - sudo chmod +x /usr/bin/chromedriver
  - wget "https://github.com/mozilla/geckodriver/releases/download/v0.27.0/geckodriver-v0.27.0-linux64.tar.gz"
  - tar xfz geckodriver-v0.27.0-linux64.tar.gz
  - sudo mv -f geckodriver /usr/bin
  - sudo chmod +x /usr/bin/geckodriver
```

En siguiente lugar, se ha configurado para que antes de ejecutar los diferentes scripts que suponen el conjunto de instrucciones que debe seguir, cree un usuario y una base de datos únicamente para la ejecución de la build que se esté lanzando y copie el archivo creado denominado ‘local_settings.travis.py’ y le cambie el nombre a ‘local_settings.py’, para que este haga la función de ajuste local de la aplicación, conteniendo los módulos que usa la aplicación, la url de cada API, que será la de localhost, y los datos de la base de datos de la aplicación.

```
before_script:
  - psql -U postgres -c "create user decide password 'decide'"
  - psql -U postgres -c "create database test_decide owner decide"
  - psql -U postgres -c "ALTER USER decide CREATEDB"
  - cp decide/local_settings.travis.py decide/local_settings.py
  - "export DISPLAY=:99.0"
  - sleep 3
```

En el último paso, el script está configurado para que tras la instalación previa necesaria, entre en la carpeta ‘decide’ y ejecute un comando denominado ‘coverage run –branch –source=. ./manage.py test –keepdb –with-xunit’, que se encarga de lanzar todos los tests de la aplicación, realizando un análisis de la cobertura que tienen sobre el código fuente (coverage) e indicando que mantenga la base de datos después de terminar una prueba, con lo que la siguiente prueba no tendría que volver a crearla.

Tras esto, se ejecuta el comando ‘coverage xml’, para generar un informe acerca de la cobertura previamente analizada y, por último, se ejecuta la instrucción ‘python-codacy-coverage –r coverage.xml’, para que la cobertura previamente realizada actualice la que se ha realizado en la herramienta Codacy, actualizando sus datos.

Este script se ha configurado para que se ejecute 9 veces, una por cada módulo que contiene algún tipo de prueba, para así lanzar simultáneamente 9 jobs dentro de la build y que no se ejecute en un único job, ya que este se ejecutaría más lento y tardaría más de 50 minutos, siendo este el límite de Travis-CI para un job.

```
jobs:
  include:
    - script:
      - cd decide
      - coverage run --branch --source=. ./manage.py test authentication/ --keepdb --with-xunit
      - coverage xml
      - python-codacy-coverage -r coverage.xml
    - script:
      - cd decide
      - coverage run --branch --source=. ./manage.py test base/ --keepdb --with-xunit
      - coverage xml
      - python-codacy-coverage -r coverage.xml
    - script:
      - cd decide
      - coverage run --branch --source=. ./manage.py test booth/ --keepdb --with-xunit
      - coverage xml
      - python-codacy-coverage -r coverage.xml
    - script:
      - cd decide
      - coverage run --branch --source=. ./manage.py test census/ --keepdb --with-xunit
      - coverage xml
      - python-codacy-coverage -r coverage.xml
    - script:
      - cd decide
      - coverage run --branch --source=. ./manage.py test mixnet/ --keepdb --with-xunit
      - coverage xml
      - python-codacy-coverage -r coverage.xml
    - script:
      - cd decide
      - coverage run --branch --source=. ./manage.py test postproc/ --keepdb --with-xunit
      - coverage xml
      - python-codacy-coverage -r coverage.xml
    - script:
      - cd decide
      - coverage run --branch --source=. ./manage.py test store/ --keepdb --with-xunit
      - coverage xml
      - python-codacy-coverage -r coverage.xml
    - script:
      - cd decide
      - coverage run --branch --source=. ./manage.py test visualizer/ --keepdb --with-xunit
      - coverage xml
      - python-codacy-coverage -r coverage.xml
    - script:
      - cd decide
      - coverage run --branch --source=. ./manage.py test voting/ --keepdb --with-xunit
      - coverage xml
      - python-codacy-coverage -r coverage.xml
```

Para finalizar, se ha configurado para que al ejecutar un build cuyo resultado sea fallido envíe una notificación por correo electrónico a los coordinadores de los diferentes grupos, para informar a estos que la ejecución de las pruebas ha fallado, pero que no envíe un correo si se ha realizado correctamente, para evitar que la herramienta produzca demasiado spam.

```
notifications:
  email:
    recipients:
      - carsantir@alum.us.es
      - marmarser5@alum.us.es
      - marmolpen3@alum.us.es
      - josvilgar1@alum.us.es
      - ramonfernandez1999@gmail.com
    on_success: never 
    on_failure: always
```

Una vez se haya ejecutado el script, en el log del build realizado se mostrarán los resultados de la ejecución, realizando las instalaciones previas y mostrando el resultado de cada instrucción definida en el script, teniendo un valor de 0 si se ha ejecutado correctamente o un valor 1 si por el contrario ha fallado.

Si se han ejecutado correctamente las instrucciones previas al lanzamiento de las pruebas, realizará las pruebas y mostrará, en caso de que falle alguna, la prueba que ha fallado y la razón por lo que lo ha hecho y obtendrá un valor 1 la instrucción. 
Por el contrario, si se realizan correctamente, se obtendrá un valor 0 en esta instrucción y podrá generar el informe de cobertura y, con ello, el build se habría realizado correctamente.

Para finalizar la configuración, se ha modificado el README.md del proyecto en Github para que incluya gráficamente el resultado del último build ejecutado del proyecto.

Este es el [enlace](https://www.travis-ci.com/github/egc-guadalentin/decide) al repositorio de la asignatura en la herramienta Travis-CI.

#### Configuración de Travis-CI en el módulo de postprocesado
Se han realizado algunos cambios a la configuración de Travis en nuestro módulo para poder desplegar en [Heroku](https://www.heroku.com/) en la rama ``postprocesado``, además de ejecutar únicamente las pruebas de nuestro módulo. En concreto, se eliminan todos los jobs excepto el que ejecuta las pruebas de nuestro código, además de incluir las siguientes instrucciones para desplegar en Heroku:

````yaml
deploy:
  provider: heroku
  app: egc-guadalentin-postprocesado
  strategy: git
  api-key:
    secure: DdZNqdJgZKDMG5CYniwOdOSbtqT9p9R1NCejmHw+0iLR6p1KwMDOTXS7yGu89b7qf6H0SSMJzj/RQwgixwuKMkubbGUIrFTPhL14I+sVKHGXSCIl4TyqfW+QcM3GtulswqzG19FRnLI2GmGD4GP8seGOXwMexpVEYgFF8f74zTCroOq5m0+TWjYGcyoNsyWdZ73GjZn/aZkcTXWPzWX807F/wsbsHWH9XBA+Qnp9r4qLe9YC4HEAKsZhRp7s2a6RKfV6zHffkx0fOcQnSx08BxnEcm8UE3bUhV9JSEsByqOgltUb5dE+97jp18895I7sgDQkZf4Kh6mMfaBJuoJz/0qa5xL1fOzyRFx2k75U/16pSWbsygI8OF+wvmiDEsk0BFcEaFp7yOwVpmVDw2voWz0fPcKGsLjaXncA+P552fa6Q5jfhKXIt6GSQng+Eo0SLAeAvKfRSzpNqcdgnxxaTXwWm7PwWT1GFl/nu+mnpcj4R22+26geQmx/mWT13Fj+81HnnexjmV+pshxo4P61cQC/lLmVNt3BVJBFnAlXOu3+H/UKLHW8sOOWWsY5zg2FMm1B3r5vlUoZ5yFL4KpkeO17lfT+CLK1RX1qw4A/63Yi9ZYhcnG8ozQXD4UYfhl2/DgE7YbeeIJF5Uye7iuejQOmgUOKpI46W1cRH3Z+3Ng=
  on:
    branch: postprocesado
````
Además, se elimina el envío de notificaciones de Travis para todos los coordinadores excepto para el coordinador del módulo de postprocesado.

### Configuración de Codacy
En cuanto a Codacy, se ha habilitado la integración con el repositorio conjunto de todos los grupos. Se ha configurado para que el sistema analice de manera automática las ramas _master_ y _develop_, y las ramas equivalentes para cada subsistema. Además, se ha modificado la configuración acerca de la calidad del repositorio, concretamente la cobertura mínima de las pruebas: el valor requerido ha pasado de ser del 60% al 85%, para asegurar que el porcentaje de líneas de código probadas no disminuye del valor inicial del sistema previo a la modificación.

Este es el [enlace](https://app.codacy.com/gh/egc-guadalentin/decide) al repositorio de la asignatura en la herramienta.

También se ha llevado a cabo la integración de ambas herramientas, utilizando la Project API aportada por Codacy, y se ha modificado el README.md del proyecto para que muestre el estado de la integración aportado por Travis y Codacy.

Además de las build de integración, es necesario llevar a cabo **builds privadas** antes de subir cambios al repositorio para comprobar que los cambios realizados funcionan bien y no interfieren con otros componentes de los subsistemas modificados, con el objetivo de evitar futuros _hotfixes_. En ningún caso se deberán subir cambios sin antes haber realizado una build, por muy inocuos que pudieran parecer. Se recomienda también que, una vez se realice un merge en la rama dev del subsistema, se descargue dicha rama y se vuelvan a realizar las comprobaciones pertinentes. Deberá realizarse obligatoriamente en caso de que al hacerlo aparezcan conflictos que hayan que resolver manualmente, o si el merge se realiza en la rama develop general. Esto se debe a que, por muy bien desarrolladas que estén las pruebas, la cobertura nunca será del 100%.

Tras realizar el merge, aquellos que lo hayan llevado a cabo tendrán que verificar que tanto la build de Travis CI y el análisis de Codacy ha sido satisfactorio. En caso contrario, tendrán que observar qué metrica de Codacy no cumple con los requisitos de calidad o qué test/tests han fallado en la build de Travis.
En caso de que el error provenga de Travis, se deberá analizar las causas del mismo, y bien:

a)  abrir y resolver una incidencia, si el fallo de la(s) prueba(s) es causado por los cambios introducidos

b)  derivar una incidencia al debido subsistema, si el fallo es causado por una mala construcción de los tests por parte de un subsistema distinto al nuestro 

En caso de que el problema provenga de Codacy, se deberá identificar el causante del problema, y corregirlo (si no se trata de un falso positivo).

#### Herramientas usadas:
* [Travis](https://travis-ci.com/)
* [Codacy](https://www.codacy.com/)

#### Indicadores de calidad:
* Los indicadores de calidad de los builds utilizados.
* **Cobertura**: Porcentaje de líneas de código cubiertas por los test realizados
* **Código no usado**: Líneas de código que se han implementado pero que no se usan ni se llaman en ningún sitio
* **Complejidad**: Porcentaje de archivos con complejidad ciclomática. Codacy calcula esta complejidad analizando los bucles y el coste computacional del código
* **Duplicación**: Porcentaje de archivos duplicados en el código: archivos que tienen la misma funcionalidad y es innecesario mantener ambos.
* **Seguridad**: Total de archivos con posible código no seguro, por ejemplo: contraseñas fáciles de adivinar, código generado pseudoaleatoriamente que puede dar problema al codificar, etc
* **Code Style**: Declaraciones de código que varían de la forma estándar
* **Issue**: Cambios como problemas, mejoras o fallos que se detectan al analizar el código y se deben solucionar. Codacy cuenta los issues añadidos a cada commit y los que ya existian y se han resuelto.

## Gestión de liberaciones, despliegue y entregas

En este apartado se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto decide-full-guadalentín-postprocesado.
Para la gestión de liberaciones, despliegue y entregas hemos decidido coordinarnos la organización Full-Guadalentín completa y realizar un único despliegue de la aplicación en producción. El despliegue del sistema se hará de forma automática cuando en la rama `Master` del repositorio se detecte algún cambio. Para ello, haremos uso de herramientas de automatización de builds como Travis.

### Proceso definido para las liberaciones 

Las liberaciones son iteraciones de software implementables que se empaquetan y distribuyen con el objetivo de que la utilicen otras personas. 
Estas liberaciones se basan en los [tags](https://docs.github.com/en/github/administering-a-repository/viewing-your-repositorys-releases-and-tags) de Git, que señalan un punto específico en el historial del repositorio. A partir de un tag, se crea una nueva liberación.

![GIT BRANCH](https://i.ibb.co/Hd6jr05/git-branch.jpg)

Una liberación siempre vendrá de la rama `master `del proyecto. El desarrollo de cada modulo se da lugar en ramas diferentes, que se integran posteriormente para unificar todos los cambios, mejoras y solución de errores. Para que un cambio importante o solución de error que se realice en una rama externa llegue a la rama `master`, se tiene que realizar un mergeo de esa rama con master.

Se puede acceder al histórico de tags y liberaciones de nuestro repositorio a través del siguiente [enlace](https://github.com/egc-guadalentin/decide/releases).

Estas liberaciones se contienen en un entorno integración continúa. Con herramientas como [Travis CI](https://travis-ci.org/) se detectarán cambios en la rama `master `y desplegará el sistema en Heroku el cual se encargará de mantener el proyecto disponible para todo el mundo.

### Licencia de software

El proyecto decide-full-guadalentín-postprocesado hereda su licencia del proyecto [EGCETSII/decide](https://github.com/EGCETSII/decide), ya que es un fork del mismo. Este protecto usa la licencia [AGPL-3.0 License](https://github.com/EGCETSII/decide/blob/master/LICENSE). Esto implica que cualquier proyecto que use código de este debe poner a disposición el código fuente completo bajo esta misma licencia.
De esta forma, la licencia que usa decide-full-guadalentín-postprocesado también es _GNU Affero General Public License v3.0_

Este tipo de licencia copyleft tiene, entre otras, las siguientes condiciones a destacar:
* Poner a disposición el código fuente completo del proyecto y las modificaciones
* Deben conservarse los avisos de derechos de autor y licencias. 
* Los contribuyentes proporcionan una concesión expresa de derechos de patente. 
* En caso de  proporcionar un servicio a través de una red, el código fuente completo debe estar disponible.
* Se permite el uso privado y comercial
* Se permite la distribución y modificación del código bajo las mismas condiciones de licencia.

### Proceso definido para el despliegue
Aunque decide se contiene en un entorno de integración continua, el despliegue la aplicación decide se puede realizar en varios entornos. 

#### Despliegue en local
Para el despliegue en local se usarán equipos con sistema operativo Linux. También es posible ejecutarlo con [Windows Subsystem for Linux](https://es.wikipedia.org/wiki/Windows_Subsystem_for_Linux).  Es necesario seguir la siguiente [guía](https://docs.microsoft.com/es-es/windows/python/web-frameworks) para preparar el entorno WSL.

Para ejecutar decide, se debe cumplir una serie de requisitos recogidos en el fichero [requirements.txt](https://github.com/egc-guadalentin/decide/blob/master/requirements.txt). Los requisitos principales son contar con Python 3 y Django. Es preferible trabajar con entornos virtuales de Python ya que eso ayuda al desarrollo a la hora de pasar a diferentes ramas, ya que algunas ramas pueden tener requisitos de paquetes diferentes al `main `en algunos momentos del desarrollo.

Para desplegar decide en local, se debe seguir el apartado “Configurar y ejecutar el proyecto” en el fichero [README.md](https://github.com/egc-guadalentin/decide/blob/master/requirements.txt) de la liberación correspondiente.
Previamente debemos haber instalado una base de datos en nuestro equipo para que la aplicación funcione correctamente.
Para crear una base de datos con postgres se deben seguir los siguientes pasos:

`sudo su -postgres`

`psql-c "createuserdecide with password'decide'"`

`psql-c "createdatabasedecide ownerdecide"`

Se debe crear un fichero local_settings.py que contenga la información de la base de datos que acabamos de crear. También hay que tener en cuenta que la URL de la base de datos será localhost en este fichero.
Tras esto, el primer paso antes de ejecutar decide sería hacer las migraciones con el fichero manage.py contenido en la carpeta decide, y posteriormente crear el superusuario.

`python3 ./manage.py migrate`

`python3 ./manage.py makemigrations`

`python3 ./manage.py createsuperuser`


Tras estos pasos podemos lanzar decide en local como cualquier aplicación de django:

`python3 ./manage.py runserver`

#### Despliegue en máquinas virtuales.
De forma análoga, es posible desplegar decide en una máquina virtual. Es importante abrir los puertos correspondientes en la máquina virtual para permitir el acceso a la aplicación.
También es posible hacer uso de Vagrant y Ansible.
#### Despliegue en contenedores
Otra forma de desplegar decide es haciendo uso de contenedores. Es posible ejecutar decide con Docker o [Podman](https://podman.io/).
De forma análoga al despliegue en local, se puede seguir el apartado “Ejecutar con docker” en el fichero [README.md](https://github.com/egc-guadalentin/decide/blob/master/requirements.txt)para hacer el despliegue mediante contenedores.
Es necesario tener instalado [Docker](https://docs.docker.com/get-docker/)en Windows, Linux o Mac para ejecutar decide en contenedores siguiendo las instrucciones del proyecto. Las instrucciones para instalar en Ubuntu 20.04 se pueden encontrar en la [wiki de EGC](https://1984.lsi.us.es/wiki-egc/index.php/Despliegue_de_aplicaciones:_Contenedores):

> Desinstalamos versiones antiguas:

`sudo apt-get remove docker docker-engine docker.io containerd runc`


> Instalamos dependencias

`sudo apt-get update`

`sudo apt-get install \apt-transport-https \ca-certificates \curl \gnupg-agent \software-properties-common`

> Instalamos llave de cifrado

`curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`


> Añadimos el repositorio

`sudo add-apt-repository \"deb [arch=amd64] https://download.docker.com/linux/ubuntu \$(lsb_release -cs) \stable"`


> Instalamos docker

`sudo apt-get update`

`sudo apt-get install docker-ce docker-ce-cli containerd.io`


> Instalamos docker-compose

`sudo apt-get install docker-compose`


> Añadimos nuestro usuario al grupo docker

`sudo usermod -aG docker $USER`

#### Despliegue en la nube
Para el despliegue en la nube, hemos usado la herramienta [Heroku](https://devcenter.heroku.com/articles/heroku-cli#download-and-install), ya que es una plataforma como servicio (PaaS) que nos permite desplegar facilmente. La herramienta nos permite desplegar la aplicación desde cualquier rama de Git. En nuestro caso, se ha hecho un despliegue de la rama de postprocesado para, en vista a la defensa, no pisar el trabajo de otros grupos. Para ello se despliega el contenido de la rama ``postprocesado``. Gracias a la integración con [GIT](https://devcenter.heroku.com/articles/git) es fácil desplegar los cambios realizados en decide.
Las liberaciones que se envían a Heroku deben haber pasado todos los test de [Travis](https://docs.travis-ci.com/user/for-beginners)y Codacy.
Al actualizar la rama ``postprocesado`` en nuestro repositorio, Travis empezará a analizar la liberación y si pasa todas las pruebas mandará a Heroku el despliegue de la aplicación.

![Despliegue](https://i.imgur.com/taKrOwk.png)

Se puede acceder a la aplicación desplegada desde el siguiente enlace: [https://egc-guadalentin-postprocesado.herokuapp.com/](https://egc-guadalentin-postprocesado.herokuapp.com/)

El procedimiento para realizar el despliegue con Heroku puede encontrarse en la Wiki de EGC. Es necesario disponer de una cuenta gratuita de Heroku para desplegar la aplicación.

Es importante crear un fichero para guardar los valores del settings para la integración continua con travis como se indica en el apartado [Para travis](https://1984.lsi.us.es/wiki-egc/index.php/Integraci%C3%B3n_Continua_y_Despliegue_Continuo) y preparar el fichero .travis.yml 
Una vez cubiertos todos los requisitos de las guías, el despliegue es realizado automáticamente por Travis CI.

El primer paso una vez se despliega la aplicación en Heroku es crear un super usuario con el que poder acceder a la consola de administración. Esto se consigue con el siguiente comando:

`heroku run  -a YOUR APP NAME "sh -c 'cd decide && python manage.py createsuperuser'"`

Tras esto, la aplicación está desplegada en la url que hemos creado para el proyecto en Heroku. El siguiente paso sería acceder a la URL y loguearse con el super usuario que acabamos de crear.

### Proceso definido para las entregas
Las entregas han sido establecidas por el profesorado del departamento de lenguajes y sistemas informáticos de la universidad de Sevilla, siendo las fechas y objetivos de las mismas los siguientes:

* **M0**	Inscripción de los equipos	        _30 de Octubre_
* **M1**	Sistema funcionando con incremento	_6 de Noviembre_
* **M2**	Seguimiento	                        _7 de Enero_
* **M3**	Entrega y defensa de proyectos	        _Semana del 18 de enero_
* **M4**	Mejoras	                                _5 de  Febrero_

Tanto para la entrega M3 y M4 se entrega una liberación funcional extraída del [repositorio](https://github.com/egc-guadalentin/decide) del proyecto egc-guadalentín-decide, junto con la documentación del proyecto y la aplicación decide desplegada tanto en local, en los portátiles de los integrantes, como en la nube, pudiendo acceder desde cualquier navegador.

### Política de nombrado e identificación de los entregables
La política de versionado seguirá la siguiente estructura:

> X.Y

Donde X representa el milestone en concreto e Y representa el año en el que se realiza el despliegue.

## Ejercicio de propuesta de cambio
El cambio que se propone es modificar la implementación existente del tipo de recuento de votos **[Saint Lagüe Puro](https://es.wikipedia.org/wiki/M%C3%A9todo_Sainte-Lagu%C3%AB#M%C3%A9todo_Sainte-Lagu%C3%AB_Puro)** y cambiarla por la variante **[Saint Lagüe Modificado](https://es.wikipedia.org/wiki/M%C3%A9todo_Sainte-Lagu%C3%AB#M%C3%A9todo_Sainte-Lagu%C3%AB_Modificado_2)**. La implementación detallada del algoritmo puede encontrarse en los enlaces que llevan a cada uno de los tipos de recuentos por lo que no nos extenderemos en su explicación. Para realizar el cambio se debe seguir el proceso desde que se realiza la petición de cambio hasta el despliegue y puesta en producción.
### Creación de la incidencia
Tendrá que crearse una incidencia en el tablero del proyecto del módulo correspondiente siguiendo la **[plantilla para la gestión](https://github.com/egc-guadalentin/decide/wiki/Plantilla-para-la-gesti%C3%B3n-de-incidencias.)** por la persona que solicite el cambio. En este caso la haremos nosotros mismos, usando las siguientes etiquetas para la incidencia: prioridad **alta**, estado **abierto** y tipo **incremento funcional**.
### Asignación de la tarea
Lo primero que debemos hacer cuando llegue la solicitud de cambio será hablar con el coordinador para comunicar que nos vamos a asignar la tarea, y posteriormente asignárnosla desde el **[tablón de GitHub](https://github.com/egc-guadalentin/decide/projects/6)** o esperar a que él nos la asigne, según lo que nos diga. En este caso como es un ejercicio individual la figura de coordinador la desempeñaremos nosotros también. Después de esto tendremos que pasar la tarea a **en curso** y entonces nos pondremos a trabajar en ella.
### Preparación del entorno de trabajo
Lo siguiente será crearnos una rama en la que subiremos los cambios relativos a la implementación de la tarea. Esta rama se creará a partir de la rama **develop** del módulo correspondiente y será nombrada con la convención definida en la **[documentación del proyecto](https://github.com/egc-guadalentin/decide/wiki/Gesti%C3%B3n-del-c%C3%B3digo-fuente#usage-model-gesti%C3%B3n-de-ramas-gu%C3%ADa-para-hacer-commit-y-restricciones)**. 
### Implementación de la funcionalidad
Cuando ya tengamos la rama en local nos dispondremos a implementar el cambio en la funcionalidad. El cambio tendrá que hacerse en el archivo views.py del módulo de postprocesado. El método sobre el que se realizará el cambio será proportional_representation(). Donde tendremos que incluir un if() para que cuando el tipo de recuento sea Sainte-Lagüe, los votos se dividan por 1.4 antes de empezar a repatirlos. 
```
for i in range(0, len(options)):
    quotient = 1.4 if type == "SAINTE_LAGUE" else 1      #Se usa un cociente de 1.4 si en Saint Lagüe
    votes.append(options[i]["votes"]/quotient)           #Se divide por el nuevo cociente al crear la lista de votos
    points_for_opt.append(0)
```
Una vez implementado el cambio habrá que actualizar y volver a lanzar todos los test unitarios para comprobar que el cambio funciona. Una vez hecho esto haremos commit del cambio a nuestra rama siguiendo la política de formato de commits definidas en la **[documentación del proyecto](https://github.com/egc-guadalentin/decide/wiki/Gesti%C3%B3n-del-c%C3%B3digo-fuente#usage-model-gesti%C3%B3n-de-ramas-gu%C3%ADa-para-hacer-commit-y-restricciones)**. Después de hacer commit revisaremos que la herramienta de integración continua haya pasado todos los test y que hemos mantenido la cobertura de código. En caso de que no se cumplan estas condiciones, tendremos que revisar y arreglar lo que falte o falle antes de continuar.
### Solicitud de revisión
Una vez tenemos el cambio implementado debemos poner la tarea del tablón en **revisión** y hacer una pull request a la **develop** de nuestro módulo para que el coordinador pueda revisar nuestro trabajo y aprobarlo. Una vez el coordinador nos de el visto bueno podremos incorporar nuestro cambio a **develop** o esperar a que lo haga él, y cerrar la tarea. Después de esto el coordinador se encargará de mergear a **develop** como está estipulado en la documentación. En este caso, como ya hemos comentado, al ser un ejercicio individual seremos nosotros quien hagamos la incorporación del cambio a la rama **develop** común. En cada commit hemos de revisar que la herramienta de integración pasa los test correctamente antes de continuar.
### Preparación de la versión
A continuación tendremos, que crear la rama **release** en la cual terminaremos de preparar el cambio para incorporarlo a producción. En este caso al ser un cambio sencillo no tendremos nada más que hacer, por lo que cuando esté todo listo incorporaremos la rama a **develop** si finalmente se ha hecho algún otro cambio y posteriormente a **master**. Finalmente, crearemos un **tag** con la nueva versión.
### Despliegue
Si hemos hecho todo correctamente y los test han pasado en la herramienta de integración continua, esta detectará automáticamente los cambios realizados y se desplegará el sistema en el servidor.

## Conclusiones y trabajo futuro

### Conclusiones

La realización de este proyecto de seguro nos ha resultado a todos los integrantes del grupo una experiencia realista de lo que supondría trabajar realmente en nuestro campo. En primer lugar, hemos tenido que aprender a trabajar sobre código y entorno heredados, lo cual es muy diferente a construir un sistema desde cero. Además, gracias a que elegimos hacer el trabajo de manera completa (o 'full'), hemos tenido que aprender a coordinarnos y a comunicarnos con personas ya no solo de nuestro propio grupo y módulo, sino con las personas de otros cuatro grupos, sumando 30 personas en total. Toda esta coordinación debía ser lo más perfecta posible, pues todos los subsistemas están interconectados y el más mínimo error de entendimiento entre grupos podría suponer un retraso para el resto o el desencadenamiento de problemas, ya que todos los sistemas deben quedar integrados entre sí. Hay que admitir que en el momento del arranque resultó complicado el proceso de adaptación, puesto que había que ponerse de acuerdo en materia de organización, se requería el estudio del sistema, etc. Sin embargo, a medida que fue pasando el tiempo, todos comenzaron a aclimatarse al trabajo y todo fue mucho mejor.

Conseguir lo anterior no hubiera sido posible si no hubiésemos tenido también que formular un plan para la gestión de la configuración, indicando cómo gestionar el repositorio de git de manera más o menos global para los 5 grupos de trabajo, para permitir que todos pudiésemos convivir en el mismo repositorio.

Por tanto, por parte de los integrantes del módulo de postprocesado, consideramos que todo el trabajo ha sido desempeñado satisfactoriamente, fruto del gran trabajo de todos y cada uno de los miembros de los distintos equipos de trabajo, y por supuesto también gracias al gran trabajo de coordinación de los responsables de cada equipo, quienes han sido fundamentales en la resolución de conflictos y en la guía de los grupos hacia un punto común.

### Trabajo futuro

Para un posible trabajo futuro planteamos la inclusión de más métodos de recuento, tales como el sistema de *Voto único transferible*, el de *Voto paralelo*, o bien la *cuota o cociente Hagenbach-Bischoff*. Además, una mejora a implementar podría ser el mejorar el postprocesado permitiendo al usuario establecer un número de escaños distinto para cada una de las preguntas con recuento basado en el reparto de escaños, ya que actualmente sólo se puede establecer una única cantidad de escaños a repartir para todas las preguntas dentro de una misma votación. Otra mejora, esta vez más compleja, sería hacer la fase de postprocesado más usable, con su propia vista, en la que se pueda elegir el recuento a aplicar a cada pregunta de la votación una vez finalizada.