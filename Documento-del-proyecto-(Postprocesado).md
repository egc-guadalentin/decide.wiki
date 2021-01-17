## Resumen ejecutivo
Nuestro equipo usó como base para las propuestas de mejora el [documento publicado en el repositorio](https://github.com/EGCETSII/decide/blob/master/doc/issues.md#post-procesado) con las posibles tareas a desarrollar. En un principio se propusieron todos los cambios incluidos para nuestro módulo en el documento, pero una vez inmersos en el proceso de desarrollo nos dimos cuenta que estos cambios eran insuficientes para llegar a la métricas mínimas exigidas en la asignatura, por lo que añadimos nuevas funcionalidades. A continuación se detallan brevemente los incrementos introducidos. Estos cambios se explican con mayor detalle en la descripción del sistema.
#### Recuento de votaciones por orden de preferencia
Para dar soporte a las votaciones por orden de preferencia diseñadas por el módulo de votaciones, nuestro equipo ha tenido que adaptar nuestro módulo para poder realizar el recuento de estas votaciones. En este tipo de preguntas, el parámetro ``votes`` del JSON, que contiene los votos emitidos para cada opción, es una lista en vez de un número, cambio que se ha tenido que gestionar e implementar.
#### Recuento de votaciones con múltiples preguntas
Para dar soporte a las votaciones con múltiples preguntas diseñadas por el módulo de votaciones, nuestro equipo ha tenido que adaptar nuestro módulo para poder realizar el recuento de estas votaciones. En este tipo de preguntas, el JSON es una lista de objetos pregunta en vez de un único objeto pregunta, cambio que se ha tenido que gestionar e implementar.
#### Recuento igualitario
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
| [García de la Poza, Raúl](https://github.com/raugarde) | 25* | [1](https://github.com/egc-guadalentin/decide/commits/develop?author=raugarde)* | 57* | 1* | [3](https://github.com/egc-guadalentin/decide/projects/6?card_filter_query=assignee%3Araugarde) | Este miembro del equipo ha incluido el recuento de Hondt al módulo de postprocesado |
| [Fernández de la Rosa, José Ramón](https://github.com/josferde5) | 85 | [38](https://github.com/egc-guadalentin/decide/commits/develop?author=josferde5)* | 382* | 7 | [9](https://github.com/egc-guadalentin/decide/projects/6?card_filter_query=assignee%3Ajosferde5) | Este miembro del equipo ha incluido el recuento Imperiali al módulo de postprocesado, ha dado soporte a recuento de votaciones con múltiples preguntas y ha incluido el atributo ``sexo`` en los usuarios |
| [Raposo Díaz, Jorge](https://github.com/jorrapdia) | 67 | 15 | 569 | 10 | [8](https://github.com/egc-guadalentin/decide/projects/6?card_filter_query=assignee%3Ajorrapdia) | Este miembro del equipo ha incluido el recuento de igualdad y el recuento Droop al módulo de postprocesado, y ha realizado refactorización de código |
| [Ruiz-Mateos Ruiz de Lacanal, José Manuel](https://github.com/Pruizma) | 45* | [1](https://github.com/egc-guadalentin/decide/commits/develop?author=pruizma)* | 46* | 1* | [4](https://github.com/egc-guadalentin/decide/projects/6?card_filter_query=assignee%3Apruizma) | Este miembro del equipo ha incluido el recuento de Hare al módulo de postprocesado |
| [Sánchez Baleyrón, Daniel](https://github.com/danimilles) | 68 | [13](https://github.com/egc-guadalentin/decide/commits/develop?author=danimilles)* | 491 | 9 | [9](https://github.com/egc-guadalentin/decide/projects/6?card_filter_query=assignee%3Adanimilles) | Este miembro del equipo ha incluido el recuento Borda y el recuento Sainte-Laguë al módulo de postprocesado  |
| **TOTAL** | 290* | 64* | 1545* | 28 | 32 | |

#### Evidencias de las métricas
##### Evidencias de líneas de código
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