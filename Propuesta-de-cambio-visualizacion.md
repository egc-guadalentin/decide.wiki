# Propuesta de cambio
El cambio que proponemos realizar es la creación de un nuevo tipo de gráficas especializados en el tipo de postprocesado borda, en el estado actual al ver las gráficas del tipo de votación borda te muestra unas gráficas idénticas a las del tipo identity, con este cambio las gráficas mostradas serán diferentes. El proceso para la implementación de este cambio es el siguiente:

## Creación de la nueva incidencia
En este paso se creara una nueva issue en el tablero de github siguiendo el formato utilizado durante todo el desarrollo, en este caso la nueva issue sera:
043 - Implementación del tipo de gráficas BORDA con la etiqueta de incremento y prioridad media
Esta issue sera asignada a una persona encargada de esa parte del proyecto, en el caso de no tener claro a quien asignar esa tarea se hablara con el coordinador y este se la asignara a una persona.

## Preparación de la rama y el entorno
La persona asignada deberá crear una rama con el nombre estipulado en la documentación, en nuestro caso seria **visualizacion-nombredelapersona**. En el caso de que la rama este creada este se traerá todos los cambios que haya en la rama **develop** de nuestro modulo, en este caso se tendría que traer los cambios de la rama **Visualizacion**, una vez creada la rama la persona implicada se la traerá a su entorno de desarrollo local. En el caso que lo requiera deberá realizar la creacion de la base de datos y la migración de los datos con los siguientes comandos:

`sudo su - postgres`

`psql`

`create database decide owner decide;`

`./manage.py makemigrations`

`./manage.py migrate`

## Implementación del cambio
Un vez preparado el entorno, se hará los cambios necesarios para la creación de un nuevo tipo de gráficas para el tipo borda:

En views.py añadimos el siguiente método:

```def statistics_borda(self, context, voting):
        labels = []
        postproc = []
        votes = []
        points = voting['postproc'][0]['options'][0]['points']
        question = voting['postproc'][0]['options'][0]['question']
        type = voting['postproc'][0]["type"]
        name = voting["name"]
        desc = voting["desc"]
        for option in voting['postproc'][0]['options']:
            labels.append(option['option'])
            postproc.append((option['postproc']))
            votes.append(option['votes'])

        context['labels'] = labels
        context['postpro'] = postproc
        context['votes'] = votes
        context['name'] = name
        context['desc'] = desc
        return context
```

En visualizer.html añadimos dentro del html:

```<script>
        var ctx = document.getElementById('borda_chart').getContext('2d');
        var chart = new Chart(ctx, {
            type: 'bar',
            data: {
                labels: {{labels|safe}},
                datasets: [
                    {
                        label: 'Postproduccion',
                        backgroundColor: 'rgba(0, 143, 251, 0.85)',
                        borderColor: 'rgba(0, 143, 251, 0.85)',
                        borderWidth: 1,
                        data: {{postpro|safe}}
                    },
                ]
            },
            options: {
                responsive: true,
                maintainAspectRatio: true,
                legend: {
                    position: "left"
                },
                title: {
                    display: true,
                    fontSize: 30,
                    padding: 30,
                    text: "Number of votes according to gender and options",
                    fontColor:  'rgb(38, 50, 56)'
                },
                scales: {
                    yAxes: [{
                        ticks: {
                        beginAtZero: true,
                        stepSize: 1
                        }
                    }]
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
```{% elif postproc_type == 'BORDA' %}
                        <div style="width: 100%; margin: 0 auto; position: relative;">
                            <canvas id="borda_chart"></canvas>
                        </div>
```

## Commit y push
Una vez implementado se realizara un commit con el formato descrito en la documentación en este caso seria de la siguiente manera:
043 - Implementación del tipo de gráficas
Cuerpo del commit. Ej: Se han realizado los cambios correspondientes para la visualización del tipo de gráficas borda
Posteriormente se realizara el push.

## Pull request
Una vez subido al repositorio se pondra en contacto con el coordinador para que este realice el pull request a la rama **Visualizacion** si este lo viera oportuno.

## Despliegue 
Una vez todo realizado, el encargado de realizar el despliegue se llevara todos los cambios mediante un pull request de la rama **visualizacion **a la rama **visualizacion-deployment** y ahí dicha persona se encargara de realizar el despliegue mediante el comando:

`git push heroku visualizacion-deployment:main`
