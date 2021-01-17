En este apartado se explica el sistema desarrollado desde un punto de vista funcional y arquitectónico. En concreto, nuestro módulo visualización, es el encargado de coger los datos obtenidos tras el post procesado de las votaciones que se han implementado, además de la básica que ya estaba implementada en decide, y poder mostrarlos de distintas maneras, como gráficas o tablas, de manera limpia y clara. Estas visualizaciones van cambiando para ajustarse al tipo de votación que se está mostrando, pudiendo acceder además a distintos datos y estadísticas interesantes sobre las votaciones. 

A continuación se detallan las mejoras funcionales que se han añadido al proyecto:
* Se ha añadido la visualización de una lista en la que se muestren todas las votaciones en las cuales estás censado, pudiendo mostrarlas todas si eres el administrador del sistema. Estas se pueden filtrar por empezadas, sin empezar, finalizadas sin recuento y finalizadas con recuento.
* Se ha añadido la visualización de estadísticas, el cual muestra con tablas unos datos u otros dependiendo del tipo de recuento del que se trate. Además, se muestran estadísticas como el censo o las fechas de la votación en el transcurso de esta, sin que haya finalizado aún.
* Se ha añadido una visualización de estadísticas globales del sistema en forma de tabla, las cuales incluyen pero no se limita a: número total de votaciones, número total de votos, número total de personas censadas, el porcentaje de voto y de abstención, la media de votos y de censo, etc.
* Se ha añadido una visualización de gráficas para el tipo de votación EQUALITY, donde mostraremos los resultados de dicha votación, el número de hombres y mujeres que han votado según la opción y el porcentaje de hombres y mujeres censados.
* Se ha añadido una visualización de gráficas para el tipo de votación IDENTITY, mostrando únicamente los resultados de este tipo de votación, y el resto de recuentos que tienen el mismo tipo de datos que esta.
* Se ha añadido una visualización de gráficas para el tipo de votación HONDT, donde se muestran los resultados y el atributo point, que es un atributo especifico que se obtiene en este tipo de recuento.

Desde el punto de vista arquitectónico, el módulo de visualización recibe los datos de postprocesado en forma de un JSON junto con el campo de postproc, en el cual se indica el número de votos o escaños correspondientes a cada opción tras el postprocesado. En visualización cogemos todos estos datos y les damos forma, mostrándolos mediante gráficas o tablas, para que puedan verse los resultados de una forma clara y limpia. Estos datos finalmente se muestran al usuario. 

Para la visualización de gráficas, se ha usado Chart.js y ApexCharts.js, las cuales son unas bibliotecas JavaScript gratuitas de código abierto para la visualización de datos. Estas nos permiten generar gráficas de forma fácil y mostrar los datos de una forma mucho más clara y visual que solo con tablas.
Hemos hecho uso de un populate para poder tener datos mientras el resto de módulos realizaban sus modificaciones y algunas funciones básicas de decide aún no estaban disponibles. Este populate se encuentra en `/visualizer/migrations/populate.json`

La estructura del proyecto es muy simple, en primer lugar, todas las vistas están situadas en `/visualizer/templates/visualizer/`. Ahora se pasara a detallar el contenido de cada una de las vistas que están dentro y su funcionalidad.

* `/visualizer/templates/visualizer/visualizerBase.html`: Esta plantilla es la que hace de "plantilla base" desde la que extienden las demás. Sirve para aplicar el mismo estilo a todas las vistas.

* `/visualizer/templates/visualizer/listVisualizer.html`: Esta vista seria la principal, puesto que su url es `/visualizer/`. En ella se muestra el listado de las votaciones en la cual estas censado, pudiendo filtrar entre las distintas opciones antes comentadas. Además, cada votación, dependiendo de si esta finalizada o no, muestra hasta 2 enlaces. 
    1. Si la votación no ha finalizado: Se muestra un enlace que lleva a las estadísticas actuales de la votación, que los datos a mostrar dependerán del 
    progreso de la misma.

    2. Si la votación ha finalizado: Se muestran dos enlaces, uno para mostrar los resultados con graficas, y otro para mostrar las estadísticas finales.

    Además, desde esta vista se puede acceder a las estadísticas globales de la aplicación.

* `/visualizer/templates/visualizer/statistics.html`: En esta vista la cual se sitúa en la url `/visualizer/<int:voting_id>/statistics` y muestra varias estadísticas sobre la votación, como el censo, el numero total de votos, el porcentaje, la abstención, el porcentaje de hombres y mujeres, el tipo de recuento, fechas importantes, etc.

* `/visualizer/templates/visualizer/globalVisualizer.html`: Esta vista se sitúa en la url `/visualizer/global` y muestra las estadísticas globales del sistema, como se comentó anteriormente, dando una visión global de todas las votaciones que se han ido realizando mediante decide. En esta vista solo se tienen en cuenta las votaciones finalizadas.

* `/visualizer/templates/visualizer/visualizer.html`: Esta vista se sitúa en la url `/visualizer/<int:voting_id>/` y muestra mediante graficas los datos de la votación. Esta grafica cambia dependiendo del tipo de votación, siendo `equality`, `identity` o `hondt`.

En resumen, la estructura finalmente seria:

> ```
> /visualizer/
> /visualizer/<int:voting_id>/
> /visualizer/<int:voting_id>/statistics
> /visualizer/global
> ```

Para el estilo se ha usado bootstrap, y se ha expendido en todas las vistas mediante la etiqueta:
```
{% extends "visualizer/visualizerBase.html" %}
```
Y en visualizerBase.html se han añadido todas las extensiones que usaban las vistas:
```html
    <link type="text/css" rel="stylesheet"
         href="https://unpkg.com/bootstrap/dist/css/bootstrap.min.css" />
    <link type="text/css" rel="stylesheet" href="{% static 'booth/style.css' %}" />
    <script src="https://cdn.jsdelivr.net/npm/apexcharts"></script>
    <script src="https://cdn.jsdelivr.net/npm/chart.js@2.9.3/dist/Chart.min.js"></script>
    <link type="text/css" rel="stylesheet" href="{% static 'booth/style.css' %}" />
    <link type="text/css" rel="stylesheet"
         href="https://unpkg.com/bootstrap-vue@latest/dist/bootstrap-vue.css" />
```
Además de la cabecera de decide, la cual se ha dejado estática gracias a esta misma página:
```html
<header>
     <nav class="navbar navbar-expand-lg navbar-dark bg-primary">
      <div class="container-fluid">
        <a class="navbar-brand" href="/visualizer">Decide</a>
        <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
          <span class="navbar-toggler-icon"></span>
        </button>
        <div class="collapse navbar-collapse" id="navbarNav">
        </div>
      </div>
     </nav>
    </header>
```
La mayoría de la funcionalidad que tienen estas vistas esta implementado en `views.py` del módulo de visualización. Todas siguen un esquema similar, por lo que se va a enseñar la estructura del pintado de graficas al considerarla de mayor complejidad.

Para el pintado de graficas se ha rediseñado el método `get_context_data`. En este, ahora se hace una comprobación entre 3 tipos de recuentos, `identity`, `equality` y `hondt`, y dependiendo del tipo de recuento, redirecciona a un método concreto para ese tipo de recuento. Estos son `statistics_identity`, `statistics_equality` y `statistics_points`. Además, se comprueba que efectivamente puedes acceder a la visualización de esa gráfica comprobando que estas en el censo o eres un administrador, y teniendo en cuenta que esa gráfica este finalizada y se haya realizado ya el recuento.

```python
    def get_context_data(self, **kwargs):  
        context = super().get_context_data(**kwargs)  
        vid = kwargs.get('voting_id', 0)  
  
        try:  
            r = mods.get('voting', params={'id': vid})  
            voting = r[0]  
              
            # Obtenemos el censo de la votación en la que el usuario está registrado.  
            print(self.request.user.id)  
  
            # Se verifica que el usuario es un superuser o pertenece al algún censo de la votación.   
            if self.request.user.is_superuser is False:   
                try:  
                    census = Census.objects.filter(voting_id=vid, voter_id=self.request.user.id)  
                  
                except:  
                    raise PermissionDenied  
  
            # Solo se mostrarán las gráficas de aquellas votaciones finalizadas y postprocesadas.  
            if voting['end_date'] != None and voting['postproc'][0] != None:  
                postproc = voting['postproc'][0]  
  
                if postproc['type'] == 'IDENTITY' or postproc['type'] == 'BORDA':  
                    self.statistics_identity(context, voting)  
  
                elif postproc['type'] == 'EQUALITY':  
                    self.statistics_equality(context, voting)  
  
                else:  
                    self.statistics_points(context, voting)  
              
                context['postproc_type'] = voting['postproc'][0]['type']  
  
            context['voting'] = voting  
  
        except PermissionDenied:  
            raise HttpResponseForbidden  
  
        except:  
            raise Http404  
  
        return context  
```

En el caso de `statistics_equality`, la cual es la que muestra los resultados en forma de grafica de las votaciones `equality`, se obtienen las opciones de la votación, después se obtiene el numero de votos y el censo según el genero, y por ultimo se obtiene el resultado de la votación para mostrarlo gráficamente.

```python
    def statistics_equality(self, context, voting):
        options = []
        votes_men = []
        votes_women = []
        gender_census = []
        results = []
        men_census = 0
        women_census = 0

        # Obtenemos las opciones de la votación
        aux = voting['question'][0]['options']
        for opt in aux:
            options.append(opt['option'])
        
        # Obtenemos el número de votos según el género
        for votes in voting['postproc'][0]['options']:
            votes_men.append(votes['votes_masc'])
            votes_women.append(votes['votes_fem'])
        

        # Obtenemos el censo según el género
        census = Census.objects.filter(voting_id=voting['id']).all()
        for c in census:
            user = UserProfile.objects.get(id=c.voter_id)
            gender = user.sex
            if gender == 'F':
                women_census += 1

            else:    
                men_census += 1

        gender_census.append(men_census)
        gender_census.append(women_census)

        # Obtenemos el resultado de la votación para mostrarlo graficamente
        total = 0
        postproc = voting['postproc'][0]['options']
        print(postproc)
        for opt in postproc:
            total += opt['postproc']
        
        for i in range(len(postproc)):
            results.append(round((postproc[i]['postproc']/total)*100, 2))

        # Agregamos todos los parámetro que necesitamos al context

        context['options'] = options
        context['votes_men'] = votes_men
        context['votes_women'] = votes_women
        context['gender_census'] = gender_census
        context['results'] = results
```
A la hora de mostrarlo en el `visualizer.html`, hay que invocar un script en el cuerpo del mismo. Como se ha usado la misma vista para las distintas graficas, en el modelo se tiene en cuenta que datos mostrar y cuales no, de la forma que se muestra a continuación. En este caso, cuando es `equality`, se muestran los valores de `gender` y `genderCensus`.
```html
              {% if postproc_type == 'EQUALITY' %}
              <div class="container">
                  <div  id="resultsChart" style="width: 90%; margin: 0 auto; position: relative;  padding-top: 50px;"></div>
                    
                  <div style="width: 90%; margin: 0 auto; position: relative;">
                      <canvas id="genderChart" class="bg-light" ></canvas>
                  </div>

                  <div style="width: 90%; margin: 0 auto; position: relative;">
                      <canvas id="genderCensusChart" class="bg-light"></canvas>
                  </div>
              </div>
```
Los scripts para poder visualizarlo están en el propio html, teniendo los anteriormente mencionados Chart.js y ApexChart.js. A continuación se pasa a mostrar un ejemplo de cada uno de los scripts.
* Chart.js
```html
<script>
        var ctx = document.getElementById('genderCensusChart').getContext('2d');
        var chart = new Chart(ctx, {
            type: 'doughnut',
            data: {
                labels: [
                    'Men',
                    'Women'
                ],
                datasets: [{
                    backgroundColor: [
                        'rgba(254, 176, 25, 0.85)',
                        'rgba(0, 227, 150, 0.85)',
                    ],
                    borderColor: [
                        'rgba(254, 176, 25, 0.85)',
                        'rgba(0, 227, 150, 0.85)',
                    ],
                    borderWidth: 1,
                    data: {{gender_census|safe}}
                }]
                
            },
            options: {
                responsive: true,
                maintainAspectRatio: true,
                legend: {
                    position: "right"
                },
                rotation: 1 * Math.PI,
                circumference: 1 * Math.PI,
                title: {
                    display: true,
                    fontSize: 30,
                    padding: 20,
                    text: "Census according to gender",
                    fontColor:  'rgb(38, 50, 56)'
                },
                layout: {
                    padding: {
                        left: 50,
                        right: 0,
                        top: 70,
                        bottom: 70
                    }
                }
            }
        });
    </script>
```
* ApexChart.js
```html
<script>
        var options = {
        series: {{results|safe}},
        chart: {
        height: 500,
        type: 'radialBar',
        },
        title: {
            text: 'Voting results',
            align: 'center',
            margin: 10,
            padding: 30,
            offsetX: 0,
            offsetY: 0,
            floating: true,
            style: {
            fontSize:  '32px',
            fontWeight:  'bold',
            fontFamily:  undefined,
            color:  '#263238'
            },
        },
        plotOptions: {
        radialBar: {
            offsetY: 0,
            startAngle: 0,
            endAngle: 270,
            hollow: {
            margin: 20,
            size: '25%',
            background: 'transparent',
            image: undefined,
            },
            dataLabels: {
            name: {
                show: false,
            },
            value: {
                fontSize: '25px',
                show: true,
                fontWeight:  'bold',
                offsetY: 0,
            }
            }
        }
        },
        labels: {{options|safe}},
        legend: {
        show: true,
        floating: true,
        fontSize: '18px',
        position: 'right',
        offsetX: 50,
        offsetY: 150,
        fontWeight:  'bold',
        labels: {
            useSeriesColors: true,
        },
        markers: {
            size: 0
        },
        formatter: function(seriesName, opts) {
            return seriesName
        },
        itemMargin: {
            vertical: 11
        }
        },
        responsive: [{
        breakpoint: 480,
        options: {
            legend: {
                show: false
            }
        }
        }]
        };

        var chart = new ApexCharts(document.querySelector("#resultsChart"), options);
        chart.render();
</script>
```
Para el resto de graficas, los scripts y métodos siguen un esquema similar. En el caso del resto de incrementos, como el la lista con el filtrado, las estadísticas individuales de cada votación y las globales del sistema, tienen un método en `views.py` tal y como en el ejemplo, en el cual se consiguen los datos necesarios y estos se pasan con `render`. A estos datos se accede en el html correspondiente mediante las variables declaradas de la siguiente forma. El ejemplo seria para `visualizerGlobal`
* Este seria el render en `views.py` con todos los datos necesarios:
```python
    return render(request, 'visualizer/globalVisualizer.html',
                  {'votes': vt, 'votesm': vtm, 'census': ct, 'censusm': ctm, 'nvoting': nvs,
                   'abst': tabst, 'abstm': abstm, 'porvot': tporvot, 'porvotm': porvotm, 'porvotr': porvotr,
                   'abstr': abstr, 'votesr': vtr, 'censusr': ctr})
```
* Y esta sería la parte del html con las variables declaradas:
```html
    <script>
        var votes = {{votes|safe}};
        var votesm = {{votesm|safe}};
        var votesr = {{votesr|safe}};
        var census = {{census|safe}};
        var censusm = {{censusm|safe}};
        var censusr = {{censusr|safe}};
        var nvoting = {{nvoting|safe}};
        var abst = {{abst|safe}};
        var abstm = {{abstm|safe}};
        var abstr = {{abstr|safe}};
        var porvot = {{porvot|safe}};
        var porvotm = {{porvotm|safe}};
        var porvotr = {{porvotr|safe}};
        var app = new Vue({
            delimiters: ['[[', ']]'],
            el: '#app-visualizer',
            data: {
                votes: votes,
                votesm: votesm,
                votesr: votesr,
                census: census,
                censusm: censusm,
                censusr: censusr,
                nvoting: nvoting,
                abst: abst,
                abstm: abstm,
                abstr: abstr,
                porvot: porvot,
                porvotm: porvotm,
                porvotr: porvotr
            }
        })
    </script>
```