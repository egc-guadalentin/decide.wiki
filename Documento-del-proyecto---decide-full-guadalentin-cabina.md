## Resumen ejecutivo

El presente proyecto se integra en el proyecto global decide-full-guadalentin, en concreto se centra en el desarrollo de incrementos funcionales del módulo de cabina, por los que el proyecto ha quedado identificado bajo el nombre decide-full-guadalentin-cabina.

El trabajo se ha ejecutado en el contexto de la asignatura de Evolución y Gestión de Configuración (EGC) de la titulación de Grado en Ingeniería del Software y ha ocupado buena parte del primer cuatrimestre del curso 2020/2021 (octubre-enero).

Esta actividad ha tomado como punto de partida un software heredado: la plataforma de votación “Decide”.

El equipo que se ha encargado de gestionar, implementar y testear los incrementos del módulo de cabina ha estado formado por seis personas, representadas por una de ellas con el rol de coordinadora. Este rol ha tenido la responsabilidad de organizarse y sincronizarse con el resto de los equipos que integraban el proyecto global, cada uno de ellos a través de sus correspondientes coordinadores.

El ciclo de vida que se ha seguido en esta ejecución ha sido un ciclo clásico en cascada. Antes de dar comienzo, el equipo necesitó formarse en las tecnologías en las que estaba basado el producto heredado, esto es, principalmente Python en proyectos web y el framework Django. También se decidió que se continuaría trabajando con el framework de Bootstrap-Vue. Este periodo de formación ocupó varias semanas, por lo que el proyecto no se inició hasta bien entrado el mes de noviembre.

En primer lugar, se comenzó discutiendo las ideas que podrían ser llevadas a la práctica y que serían candidatas para formar parte de los incrementos implementados. Se realizaron tareas de investigación y documentación, se elaboraron algunos mockups de interfaces gráficas de usuario y se organizaron los grupos de trabajo.

El equipo de cabina se ha organizado principalmente por parejas, que en ocasiones se han apoyado en un tercer compañero. Se ha trabajo, en la mayoría de los casos aplicando pair-programming, ya que esta técnica ayudaba a reducir el hecho de que todo el equipo contaba con conocimientos básicos sobre las tecnologías de “Decide” y mejoraba el avance.

En segundo lugar, fue necesario redefinir algunas de las propuestas de incrementos a implementar, debido a la fuerte dependencia que existía con otros grupos del proyecto global. Ante el posible riesgo de quedar atrasados con respecto al resto de grupos, se plantearon más funcionalidades que complementaran el trabajo propuesto inicial. Las labores de desarrollo siguieron ejecutándose principalmente durante la segunda mitad del mes de diciembre.

Por último, aunque al tiempo que se implementaban algunos de incrementos se iban generando varios tests unitarios, hacia el final se complementó la suite de tests con más pruebas unitarias, así como con pruebas de interfaz gráfica de usuario y pruebas de carga. Los resultados obtenidos fueron satisfactorios.

Estas tareas estuvieron compaginadas con la integración con el trabajo y las funcionalidades realizadas por otros grupos del proyecto global. Para muchas de las implementaciones de cabina fue necesario la integración con otros grupos. Por lo general, las funcionalidades que han implementado finalmente se han materializado en interfaces gráficas de usuario que el equipo de cabina ha implementado.

A modo de resumen, los principales incrementos que se han llevado a cabo en el proyecto decide-full-guadalentin-cabina han sido:

* Desarrollo de una interfaz gráfica para votaciones:
    * Votaciones de una única pregunta, pudiendo seleccionar el votante una sola opción de entre las posibles respuestas.
    * Votaciones de una única pregunta, pudiendo seleccionar el votante varias opciones de entre las posibles respuestas.
    * Votaciones de una única pregunta, pudiendo seleccionar el votante el orden de preferencia de las posibles respuestas.
    * Votaciones de más de una pregunta, donde se presenta un conjunto de los distintos tipos de votaciones anteriormente citadas.
* Desarrollo de una interfaz gráfica adaptable para personas con daltonismo.
* Implementar las interfaces cuidando aspectos como la accesibilidad.
* Validar que solo sea posible votar una única vez y no se repita el voto.
* Dashboard de usuario, previa autenticación del mismo, donde se listan las votaciones disponibles, gráficas de participación, etc.
* Formulario de sugerencias de votación para que los usuarios propongan temáticas y asuntos por los que votar o decidir.

De este modo, el proyecto de cabina ha desarrollado un entorno pensado para el usuario al que va dirigida la plataforma de votación “Decide”. Contemplando un punto de acceso para la autenticación que le permite acceder a un panel de control personalizado, desde el que gestionar su participación en las diferentes votaciones en las que se encuentra censado o proponer nuevas votaciones mediante el envío de propuestas.

### Indicadores del proyecto

Miembro del equipo  | Horas | Commits | LoC | Test | Issues | Incremento |
------------- | ------------- | ------------- | ------------- | ------------- | ------------- |  ------------- |
[Andrea Molina, Jorge](https://github.com/jorandmol) | 60 | 41 | 2665 | 6 | 11 | Desarrollo de interfaz gráfica adaptable, con pruebas de interfaz.
[Cortés Muñoz, Juan Carlos](https://github.com/juacormun) | 60 | 27 | 1463 | 12 | 14 | Desarrollo de una interfaz gráfica para votaciones, con cambios en el módulo de store. 
[Molino Peña, María Elena](https://github.com/marmolpen3) | 60 | 39 | 1537 | 9 | 9 | Desarrollo de una interfaz gráfica para votaciones, con cambios en el módulo de store.
[Muñoz Aranda, Alejandro José](https://github.com/alemunara) | 60 | 19 | 502 | 7 | 8 | Desarrollo de un dashboard de usuario, con las gráficas de datos.
[Ruano Fernández, Mario](https://github.com/mrf1989) | 60 | 21 | 1043 | 14 | 8 | Desarrollo de un dashboard de usuario, con el formulario de sugerencias
[Ruiz Robles, Fernando](https://github.com/ferruirob) | 60 | 21 | 467 | 7 | 11 | Desarrollo de interfaz gráfica adaptable, con pruebas de interfaz.
**TOTAL** | 360  | 168 | 7677 | 55 | 32 | Desarrollo de una interfaz gráfica adaptable, de una interfaz gráfica para votaciones y de un dashboard de usuario.

Debido a que los miembros del proyecto no han llevado el conteo de horas se ha estimado que, al menos, se han cumplido las 60 horas de trabajo necesarias. En cuanto al número total de tareas, estas no coinciden con la suma de cada miembro porque existen varias que han sido realizadas por dos o más personas. Para obtener el número de líneas de código (LoC) y de commits hemos usado el siguiente comando, lanzado dentro del repositorio:

```
git log --all --numstat --pretty="%H" --author="author" --since=1.year | awk 'NF==3 {plus+=$1; minus+=$2} NF==1 {total++} END {printf("lines added: +%d\nlines deleted: -%d\ntotal commits: %d\n", plus, minus, total)}'
```

Simplemente sustituímos la cadena "author" por el nombre de cada uno de los integrantes. En el caso del integrante Mario Ruano Fernández ha sido necesario ejecutarlo para sus dos usuarios, "mrf1989" y "mruano", ya que con ambos ha realizado tareas de desarrollo.

### Integración con otros equipos

El equipo de cabina de votación se ha integrado principalmente con el subsistema de votaciones e indirectamente con el grupo de postprocesado.

El objetivo principal de trabajar junto a estos equipos era poder simular un proceso real de votación, crear una serie de preguntas asignando un método de recuento, añadir dichas preguntas a una votación, entrar en la cabina de votación, acceder a la votación disponible, responder a las preguntas propuestas, almacenar los votos de una votación por preguntas, cerrar la votación y realizar el recuento satisfactoriamente de la misma.

La integración de los incrementos producidos por nosotros se da a nivel de controlador y vista con respecto al módulo de cabina y, a nivel de controlador y modelo con respecto al módulo de store.

* [Votaciones](https://github.com/egc-guadalentin/decide/wiki/M%C3%B3dulo-votaciones): Dar soporte a preguntas de múltiple opción y rank order.

Para abordar esta propuesta se hace uso de los datos enviados en una votación, en contreto, el subsistema de votaciones añadió un atributo en su modelo que representaba el tipo de pregunta a tratar. A continuación, nosotros, según lo seleccionado por el creador de la pregunta, permitíamos seleccionar una opción, más de una opción o todas las opciones en un orden de preferencia.

* [Votaciones](https://github.com/egc-guadalentin/decide/wiki/M%C3%B3dulo-votaciones): Modificar el guardado de los votos para soportar preguntas de múltiple opción y rank order.

Tras añadir diferentes tipos de preguntas, tuvimos que modificar el almacenamiento de los votos. Por tanto, para que el equipo de votaciones realizase el recuento correctamente, acordamos enviar tantas a y b como opciones seleccionadas hubiera, es decir, los atributos a y b del modelo fueron modificados por una cadena de texto que separaba las a y las b por la coma.

* [Votaciones](https://github.com/egc-guadalentin/decide/wiki/M%C3%B3dulo-votaciones): Dar soporte a votaciones de múltiples preguntas.

En este caso, se hace uso de la primary key de las preguntas enviadas en la votación. Para realizar la integración realizamos una especie de votación guiada, es decir, el usuario cuando accede a una votación solicita la primera pregunta, tras realizar un voto, le aparecerá un botón que le llevaría a la siguiente pregunta etc.

* [Votaciones](https://github.com/egc-guadalentin/decide/wiki/M%C3%B3dulo-votaciones): Modificar el guardado de los votos para soportar votaciones de múltiples preguntas.

Para que el equipo de votaciones pudiera realizar correctamente el recuento de votaciones con múltiples preguntas, acordamos almacenar un voto por pregunta asociado a una votación. Por lo tanto, fue necesario almacenar en store la primary key de la pregunta vinculada a ese voto.

## Descripción del sistema

El proyecto en el que se ha trabajado consiste en un sistema de votaciones. Este es el software heredado Decide. El equipo de cabina se ha centrado principalmente en el desarrollo y mejora de la aplicación "booth", es decir, el módulo de cabina de votaciones. Tal y como se indicó en el resumen ejecutivo, se han añadido varios incrementos funcionales.

Decide es una aplicación web escrita en Python, basada en la arquitectura MVC (Modelo - Vista - Controlador), aunque está construida sobre el framework Django. A nivel arquitectónico, en este framework encontramos los modelos en los archivos ``models.py``, los controladores se escriben en los archivos ``views.py`` y se registran en los archivos ``urls.py``, para finalmente servir vistas que, en Django, son conoceidas como templates.

De forma resumida, el funcionamiento de la aplicación es sencillo. El usuario realiza una petición HTTP a una dirección URL registrada en el archivo ``urls.py``, lo que lleva a la ejecución de un método del archivo ``views.py``. En este método se desencadenará la lógica de negocio, principalmente la que está más directamente relacionada con los datos y los modelos que persisten en base de datos. Finalmente, se sirve un template, es decir, un archivo html, donde también se mandan los datos necesarios del modelo para renderizar el documento.

El equipo de cabina se ha integrado con el equipo de votaciones dando soporte a diferentes interfaces gráficas de usuario para los diferentes tipos de votaciones que estos han implementado. Esto no solo se ha basado en generar una vista html para cada votación, sino también tratar la forma en la que los datos son enviados y quedan almacenados. Esta ha sido la principal labor de integración con otro equipo en el proyecto.

A continuación, se pasan a describir cada uno de los incrementos que se han llevado a cabo en el proyecto decide-full-guadalentin-cabina.

### Formulario de sugerencias

El formulario de sugerencias de votación cumple la función de dar voz a los usuarios de Decide para que propongan votaciones a realizar. Estas propuestas deben estar debidamente argumentadas y acompañadas de una fecha en la que se propone la realización de dicha votación.

Los administradores de Decide reciben, del lado del panel de administración, las sugerencias que los usuarios van enviando, pudiendo valorarlas y marcándolas como aprobabas o rechazadas.

Esta funcionalidad está ligada al dashboard de cada usuario. Desde el mismo, el usuario puede hacer clic en un botón que lo lleva al formulario de sugerencias. En el dashboard también tiene un listado con las sugerencias más recientes que ha enviado a título personal. El criterio de "reciente" está estipulado en 30 días de antigüedad. Por último, en el dashboard también se listan las propuestas que le han sido aprobadas.

El usuario también puede hacer clic en las sugerencias listadas, lo que le lleva de vuelta a la vista de formulario en modo de  "solo lectura". Ahí también se le indica el estado de su sugerencia (aprobada, rechazada o pendiente de valoración).

A nivel téncico, el formulario de sugerencias se sirve a través de una petición GET HTTP a la url ``/booth/suggesting/``. Esto desencadena la ejecución de la clase ``SuggestingFormView``. Desde aquí se comprobará que el usuario cuenta con su token de usuario, es decir, ya está autenticado, o se le envía de vuelta al formulario de login. Aquí se tiene en cuenta también el hecho de que se llegue por una redirección motivada por un error de validación de envío previo del formulario de sugerencia. Se comprueba la existencia de informción en la sesión y, de ser así, se recupera con el método auxiliar ``check_unresolved_post_data`` que se muestra a continuación.

```
def check_unresolved_post_data(session):
    context = {}

    if 'title' in session and 'suggesting_date' in session and 'content' in session and 'errors' in session:
        context['title'] = session['title']
        context['suggesting_date'] = session['suggesting_date']
        context['content'] = session['content']
        context['errors'] = session['errors']

        # Una vez que se añaden los datos al contexto, se eliminan de la sesión

        del session['title']
        del session['suggesting_date']
        del session['content']
        del session['errors']

    return context
```

En el caso que los datos introducidos por el usuario sean correctos (principalmente que la fecha propuesta para la votación sea siempre posterior a la fecha actual, es decir, debe ser una fecha futura), se realiza una petición HTTP POST a ``/booth/suggesting/send``. Se desencadena entonces el método ``send_suggesting_form``, donde tiene lugar toda la lógica de negocio del envío.

En este método se van a tomar los datos de la vista y se van a guardar en variables. Se validará la fecha sugerida, gracias al método auxilar ``is_future_date``, y se procede a persistir en base de datos la inforamación que manda el usuario.

```
def send_suggesting_form(request):

    if request.method == 'POST':
        user_id = request.session['voter_id']
        title = request.POST['suggesting-title']
        str_s_date = request.POST['suggesting-date']
        content = request.POST['suggesting-content']
        send_date = timezone.now().date()

        s_date = datetime.datetime.strptime(str_s_date, '%Y-%m-%d').date()

        if is_future_date(s_date):
            s = SuggestingForm(user_id=user_id, title=title, suggesting_date=s_date, content=content, send_date=send_date)
            s.save()
            return HttpResponseRedirect(reverse('dashboard'))
        else:
            request.session['title'] = title
            request.session['suggesting_date'] = str_s_date
            request.session['content'] = content
            request.session['errors'] = "La fecha seleccionada ya ha pasado. Debe seleccionar una posterior al día de hoy."
            return HttpResponseRedirect(reverse('suggesting-form'))
    else:
        return HttpResponseRedirect(reverse('dashboard'))
```

Se observa que, en caso de que la petición realizada a ``/booth/suggesting/send`` sea GET, entonces se redirige al usuario al dashboard.

Por último, para ver los formularios enviados, el usuario debe hacer una petición HTTP GET a la ruta ``/booth/suggesting/<suggesting_id>``. Esto invoca a la clase ``SuggestingDetailView``. Aquí simplemente se piden los datos relacionados con el id y se comprueba el valor del atributo is_approved.

```
if suggesting.is_approved:
    context['suggesting_state'] = "Su sugerencia ha sido aprobada."
elif suggesting.is_approved is None:
    context['suggesting_state'] = "Su sugerencia está pendiente de revisión."
else:
    context['suggesting_state'] = "Su sugerencia ha sido rechazada."
```

Esto permite mostrar al usuario un mensaje del estado en el que se encuentra su sugerencia.

### Dashboard ###

Una vez ingresadas nuestras credenciales el sistema comprueba que los datos ingresados están registrados en la base de datos, si no es así, la aplicación lanza un mensaje de error indicando que los datos no se corresponden a los de ningún usuario registrado en el sistema. En caso de que los datos ingresados por el usuario sean correctos, se recoge en la variable de la sesión tanto el token como el identificador del usuario, y se le redirige a la vista del Dashboard. A continuación, se muestra un ejemplo de la función que comprueba que el usuario está registrado en el sistema y guarda su token e id:

```
def autenticacion(request, username, password):
    token= mods.post('authentication', entry_point='/login/', json={'username':username, 'password':password})
    request.session['user_token']=token
    voter = mods.post('authentication', entry_point='/getuser/', json=token)
    voter_id = voter.get('id', None)
    request.session['voter_id'] = voter_id

    if voter_id == None:
        return False, voter_id

    return True, voter_id
 ```

La vista del Dashboard está controlada por la función dashboard_details, y está dividida en tres partes principalmente:

* **Votaciones:**
En la parte superior encontramos un listado de aquellas votaciones en las que el usuario esté censado, no haya votado aún y estén abiertas para votar. La información que se muestra sobre cada votación del listado son el nombre, donde puedes el usuario puede hacer clic para acceder a ella y votar, una breve descripción sobre la votación y la fecha en la que se inició la votación. La siguiente función es la encargada de filtrar las votaciones:

```
def available_votings_user(list_vid, voter_id):
    available_votings=[]
    votings = Voting.objects.filter(id__in=list_vid).filter(end_date__isnull=True).exclude(start_date__isnull=True)
    for v in votings:
        if Vote.objects.filter(voting_id=v.id, voter_id=voter_id).count()==0:
            available_votings.append(v)

    return available_votings
```

* **Sugerencias:**
Justo debajo del listado de votaciones encontramos la sección de las sugerencias, en la cual encontramos un botón a partir del cual es usuario puede acceder a un formulario para sugerir una nueva votación. Justo bajo este botón encontramos dos nuevos listados, el primero de ellos que está situado a la izquierda, contiene aquellas sugerencias que el usuario ha realizado en los últimos 28 días, el listado a su derecha muestra todas las sugerencias de votaciones que han sido aprobadas por el administrador de Decide. En ambos listados se muestra el nombre de la sugerencia y la fecha en la que se realizó la sugerencia, el usuario puede hacer click en el nombre de la sugerencia para acceder a ella, pero no podrá editarla. La siguiente función es la encargada de filtrar las sugerencias aprobadas:

```
def suggestions_approved(voter_id):
    suggestions = SuggestingForm.objects.filter(user_id=voter_id).filter(is_approved=True)
    return suggestions
```

* **Gráficas:**
Por último, en la parte inferior de la vista encontramos dos gráficas que resumen la actividad en la aplicación del usuario. La primera de ellas muestra en cuantas votaciones a participado el usuario en cada uno de los doce últimos meses sin contar el mes actual. La segunda gráfica, situada a la derecha, muestra los tres tipos de preguntas existentes en la aplicación y hace un recuento de aquellas en las que el usuario haya votado y la votación esté finalizada.

### Votaciones

Cuando el usuario está censado en alguna votación abierta, esta se muestra en un listado en la vista del dashboard. Esta lista contiene la fecha de inicio, una breve descripción y el nombre de la votación, haciendo clic en el nombre de la votación el usuario puede acceder a la misma. Cuando el usuario entra en la votación se realiza una petición con el identificador de la votación y de la pregunta, esta petición es procesada por la clase "BoothView" que se encuentra en el controlador de nuestro módulo. El propósito de esta clase consiste en conseguir los datos relacionados con la pregunta que está solicitando el usuario y obtener el id de la siguiente pregunta dentro de la votación, todo ello, con el fin de que el usuario pueda obtener las preguntas de forma guiada y además el guardado de los votos se realice por pregunta. El método con el cual se consigue el identificador de la siguiente pregunta es:

```
def check_next_question(context, current_question_position, number_of_questions, r):
    if current_question_position == number_of_questions-1:
        context['last_question']=True
    else:
        next_question_id = r[0]['question'][current_question_position+1]['id']
        context['next_question_id'] = next_question_id
```

Si la pregunta solicitada es la última de la votación, se almacenará en "last_question" el valor True, que activará en la vista un botón para finalizar la votación que le retornará al dashboard. En caso contrario, se consultará al json de la votación el id de la siguiente pregunta.

Existen tres tipos de preguntas posibles en las votaciones y son los siguientes:

* **Únicas:**
En este tipo de preguntas el usuario solo puede seleccionar una opción, la opción seleccionada es resaltada. A continuación, se muestra el código de las preguntas únicas.

```
<b-form-radio :disabled="voteSuccess"
		v-model="selected"
		:id="'q' + opt.number"
		class="choice-question pb-3"
		v-bind:class="{dp: csspd, trit: csstrit}"
		name="question"
		button
		size="lg"
		:value="[opt.number]">
	[[ opt.option ]]
</b-form-radio>
```

* **Múltiples:**
Se puede seleccionar más de una opción para responder este tipo de preguntas y todas las seleccionadas son resaltadas. El código de la pregunta es el siguiente.

```
<b-form-checkbox :disabled="voteSuccess"
		v-model="selected"
		:id="'q' + opt.number"
		class="choice-question pb-3"
		v-bind:class="{dp: csspd, trit: csstrit}"
		name="question"
		button
		size="lg"
		:value="opt.number">
	[[ opt.option ]]
</b-form-checkbox>
```

* **Rango:**
En este último tipo de pregunta el usuario debe seleccionar las opciones en el orden de preferencia y todas ellas deben estar seleccionas para poder enviar la votación.

```
<b-form-checkbox :disabled="voteSuccess"
		v-model="selected"
		:id="'q' + opt.number"
		class="choice-question pb-3"
		v-bind:class="{dp: csspd, trit: csstrit}"
		name="question"
		button
		size="lg"
		:value="opt.number">
	[[ opt.option ]]
</b-form-checkbox>
```

Cuando se pulsa el botón de enviar se realiza una encriptación de las opciones que ha seleccionado de tal forma que el voto obtenido tiene la siguiente forma:
```
[{a: "47946357912967300985278192473668405783911329657218415121204858909139692100314", b: "2141778443714218463256020099457103556531251522669291111258452431770669367813"},
{a: "11081153149721489155435614891733524871593714195668426416265019671600720031492", b: "56409832369607258421370947011803629936387160553116978553187337753204387786805"}]
```
Una vez se envía el voto, tanto las opciones como el botón de enviar aparecerán en modo solo lectura y el usuario podrá acceder a la siguiente pregunta.

### Adaptar la interfaz gráfica a usuarios con daltonismo y a personas con escasa o nula visibilidad

Una de nuestras tareas principales era hacer que el proceso de voto fuese accesible para cualquier tipo de persona. Por ello nos decidimos por adaptar la interfaz gráfica de cabina tanto a personas con daltonismo como a aquellas con problemas de visión que no dispongan de un asistente.

Para la implementación de este incremento ha sido necesario realizar un estudio previo sobre los dos temas que nos ocupan en estas líneas. Se puede obtener más información sobre este proceso visitando las entradas [daltonismo](https://github.com/egc-guadalentin/decide/wiki/Documentaci%C3%B3n-de-la-interfaz-para-personas-dalt%C3%B3nicas) y [discapacidad visual](https://github.com/egc-guadalentin/decide/wiki/Documentaci%C3%B3n-para-personas-con-discapacidad-visual).

Las personas con problemas de visión que usan cualquier tipo de aparato tecnológico requieren de algún tipo de software que traduzca la imagen a la que se apunta a un lenguaje hablado. Por ello, hemos completado aquellos elementos de la interfaz de cabina que consideramos esenciales para realizar el voto con descripciones siguiendo el estándar [WAI-ARIA](https://www.w3.org/WAI/standards-guidelines/aria/). A continuación se muestra un ejemplo muy representativo:

```
<a aria-labelledby="salirHelp" class="btn btn-danger" v-bind:class="{dp: csspd, trit: csstrit}" href="{% url 'dashboard' %}">Salir de la votación</a>
<div id="salirHelp" style="display: none">Botón para salir de la votación y volver a la página del dashboard</div>
```

Usamos el atributo aria-labelledby para otorgar una etiqueta descriptiva a un elemento de la vista, en este caso, el botón que se usa para salir de la cabina y volver a la interfaz del dashboard del módulo. Cuando el individuo señale dicho botón, el intérprete de texto de su equipo realizará la lectura del elemento cuyo identificador se referencia en el atributo aria. Otro ejemplo puede ser:

```
<div aria-describedby="questionHelp">

…

<div id="questionHelp" style="display: none">Pregunta de elección múltiple con [[ question.options.length ]] opciones. A continuación se presenta la pregunta que has de responder, las instrucciones para el voto y las opciones.</div>
```

En este caso se utiliza el atributo aria-describedby ya que tratamos de describir una parte de la vista, no solo buscamos introducirla. Como se ha explicado en el párrafo anterior, el intérprete del usuario del sistema traducirá a voz el elemento seleccionado.


Para la otra parte del incremento ha sido necesario crear dos hojas de estilo adicionales a la original, por lo que existen tres: style.css, deuteranopia_protanopia.css y tritanopia.css. Los tipos de daltonismo deuteranopía y protanopía se han incluido en un mismo “paquete” debido a que las diferencias presentes entre ambos son mínimas. En cada una de esas hojas se ha dotado de distintos colores a todos los elementos relevantes de todas las interfaces del módulo de cabina: barra de navegación, fondo, letras, botones, … Pero en cada fichero css se ha usado una paleta de color distinta.
En primer lugar, se ha realizado una manipulación de las clases de forma dinámica. Gracias al uso (heredado) de BootstrapVue en el módulo de cabina podemos dotar a los elementos de nuestras vistas de clases de forma dinámica. Esto se consigue con v-bind:class, ofrecido por la tecnología Vue.js. Como se puede ver en la documentación del [objeto](https://es.vuejs.org/v2/guide/class-and-style.html), a un elemento html se le incluye una clase determinada en función de unos atributos que definamos en la aplicación de Vue.js. Aquí tenemos un ejemplo:

```
<td><a v-bind:class="{dp: csspd, trit: csstrit}" href="{% url 'voting' votacion.id votacion.question.first.id%}">{{votacion.name}}</a></td>
```

Según la línea de código ejemplo, si la variable csspd toma el valor true y trit es falsa, dicha línea se traduciría a:

```
<td><a class="dp" href="{% url 'voting' votacion.id votacion.question.first.id%}">{{votacion.name}}</a></td>
```

Por lo que ese elemento tomaría recibiría el siguiente estilo:
```
a.dp {
    color: #E3CA26;
}
```

Una vez explicado como se han incorporado las diferentes paletas de colores, se ha de describir la implementación de la elección de un tipo de visualización determinado. Esta se hace mediante un menú desplegable que realiza una llamada a la siguiente función de JavaScript:

```
change_css(v1,v2) {
	if (v1 & !v2) {
	    this.csspd = true;
	    this.csstrit = false;
	    document.cookie = 'cssMode=pd; path=/;';
	} else if (!v1 & v2) {
	    this.csspd = false;
	    this.csstrit = true;
	    document.cookie = 'cssMode=trit; path=/;';
	} else {
	    this.csspd = false;
	    this.csstrit = false;
	    document.cookie = 'cssMode=; expires=Thu, 01 Jan 1970 00:00:00 UTC; path=/;';
	}
```

Dependiendo de los valores de entrada de la función (los cuales varían en función del tipo de visualización) se asigna true o false a las variables que controlan la selección de clases y se inserta un parámetro en la sesión del navegador. De esta forma, mediante otro método que se ejecuta antes de que se monte la aplicación de Vue.js, se mantiene la elección del usuario. Esta última función se presenta a continuación:

```
checkDaltCookie() {
        var cookies = document.cookie.split("; ");
        cookies.forEach((c) => {
            var cs = c.split("=");
            if (cs[0] == 'cssMode' && cs[1]) {
                if (cs[1] == 'pd') {
                    this.csspd = true;
                    this.csstrit = false;
                } else if (cs[1] == 'trit') {
                    this.csspd = false;
                    this.csstrit = true;
                }
            }
        });
```

## Visión global del proceso de desarrollo

Para el desarrollo de los cambios realizados en el proyecto, el equipo ha seguido un proceso definido internamente en el modulo de cabina. En este apartado, se dará una visión general de este proceso seguido a la hora de realizar cambios, en concreto, se expondrá el ejemplo del cambio relacionado con la creación de sugerencias en el módulo de cabina (https://github.com/egc-guadalentin/decide/issues/115). Este proceso consta de ciertos apartados y herramientas que veremos a continuación:

La incorporación de los cambios a la rama de producción de cabina, consta de 4 fases a seguir, las cuales son Solicitud, Realización, Testeo e Integración. 
### Solicitud
La solicitud del cambio, es el primer punto que veremos, puesto que es donde se realiza la propia propuesta del cambio a realizar. Este escueto proceso, resulta de vital importancia puesto que es donde se definirá el propio cambio a realizar, como afecta al módulo, y de que partes se compone. 

Este proceso se lleva a cabo mediante las herramientas de comunicación: Telegram y Discord. En telegram es donde el equipo propone el cambio en primera instancia, definiendolo de forma detallada y acordando sobre en que consistirá el cambio, si realmente es útil para el módulo de decide y los requisitos que cubre. En este momento, el cambio ha realizar puede variar mucho de la propuesta incial, y ha modo de brainstorming, se pueden incoporar o no modificaciones al mismo. 
No es hasta que se realiza una reunión por parte del equipo en la plataforma de discord, que el cambio ha sido definido por completo y se ha llegado a un concenso común. En esta reunión, se termina de definir y se establece el cambio ha realizar.
### Realización
En la realización del cambio, GitHub toma mucha importancia puesto que es la herramienta de gestión de versiones que el equipo va a usar. 
Lo primero que se realiza llegados a este punto, es la creación de una nota en el proyecto de cabina, especificamente en la columna To Do. Esta nota una vez creada, se transforma en issue o tarea, se asigna a un integrante del equipo y se le colocan las etiquetas pertinentes, en el caso de la tarea de ejemplo la de "tipo: incremento funcional".

A continuación, la persona encargada de realizar la tarea, una vez se ponga a trabajar, pasa la tarea a la columna In Progress y comienza con la implementación de la misma.
Para ello, crea una rama en GitHub a partir de cabina-dev. La rama a crear deberá seguir la política de ramas establecida por el equipo en https://github.com/egc-guadalentin/decide/wiki/Pol%C3%ADtica-de-ramas-del-repositorio-de-cabina. Una vez creada la rama, se hará uso de la herramienta que el programador decida para el despliegue de decide, ya sea máquina virtual, distribución linux, o wsl2. En este ejemplo, se usará wsl2 y se integrará a través de visual studio code. 
Desde el terminal de visual studio code, con wsl2 en el sistema, el usuario deberá acceder al repositorio en local o clonar el repositorio en caso de que no lo tuviese ya clonado. Una vez en el proyecto, el usuario deberá usar el commando git fetch para descargarse la rama creada (para nuestro ejemplo cabina-014) y a continuación hacer git checkout cabina-014 para traerse la rama de trabajo.

A estas alturas, el programador puede empezar a trabajar en la implementación de la tarea, para esta tarea de ejemplo, se debe incluir el modelo de la propia suggesting para incluir una tabla en la base de datos, se incluyeron tambien los métodos pertinentes en el controlador y en la vista de dashboard se incorporó el listado de suggesting creadas y un botón para acceder al formulario de creación de las sugerencias.
Para comprobar que funcione todo, el usuario deberá incializar la base de datos lanzando el servicio de postgresql, crear la base de datos, un usuario y realizar las migraciones del sistema. Una vez desplegada la aplicación, se comprueba que el cambio haya sido integrado correctamente y en ese caso, se comitean los cambios realizados.

Finalmente, en este apartado vamos a incluir la realización de los test unitarios puesto que ha sido establecido que se deben incorporar a la misma rama donde se ha integrado el cambio para poder realizar las pruebas de forma más eficiente.
Para la realización de los test unitarios se hará uso de la APIClient para realizar peticiones http en las que se compruebe que se esperá y que el acceso a las sugerencias, creación y listado es correcto. 

Una vez realizadas la pruebas, integradas y lanzadas usando el comando ./manage.py test booth/tests.py, el usuario deberá comitear los cambios y realizar un git push de la rama.
Finalmente, pasar la tarea a Done en el proyecto de cabina de GitHub.
### Testeo
En el siguiente apartado, se realizarán las pruebas de interfaz y las pruebas de carga. Para la realización de las mismas, se ha de crear una nueva tarea asociada a las pruebas, en este caso https://github.com/egc-guadalentin/decide/issues/143 para las pruebas de interfaz y https://github.com/egc-guadalentin/decide/issues/382 para las pruebas de carga, asignar esas tareas y etiquetarlas es un proceso que también se deberá llevar a cabo. También se deberá crear una rama nueva a partir de la rama cabina-dev en caso de que se haya mergeado ya la rama en la que se realizó el cambio. Para la tarea de pruebas de interfaz, se creo la rama cabina-017 y para las pruebas de carga, la rama cabina-027.

Las pruebas de interfaz, usan la herramienta de selenium para su integración. El encargado de realizar las pruebas se deberá bajar la rama como se mencionó anteriormente y trabajar sobre el fichero tests_interface.py que se encuentra dentro del directorio del proyecto booth. Las pruebas de interfaz, como se ha mencionado con anterioridad, se realizan con la herramienta selenium y se han grabado mediante la extensión Selenium IDE. Una vez grabadas las pruebas, se exportarán desde la extensión y añadirán al archivo de pruebas. En este caso se han realizado pruebas para la creación de sugerencias de forma correcta y para la creación de sugerencias incorrectamente añadiendo datos de fechas pasadas o dejando algún dato del formulario en blanco. Una vez exportadas las pruebas, en el documento se ha de crear una clase donde se incluyan estas pruebas y un setUp y tearDown que den soporte a dichas pruebas al igual que en las pruebas unitarias,  para este ejemplo en concreto, un setUp que cree un usuario, lo añada a un censo y asi el usuario de prueba podrá acceder al dashboard donde está el botón de acceso al formulario de sugerencias además del listado de sugerencias.

Las pruebas de carga, por otro lado usan la herramienta Locust, la cual nos permite replicar una acción con un gran número de usuarios para ver como se comporta la base de datos y si está acción a replicar falla al recibir tantas consultas. Para esta tarea en concreto, una vez que la persona asignada se baje la rama de la tarea, deberá incluir las pruebas en el archivo locustfile incluido en el directorio loadtest, dentro del directorio booth. Estas pruebas, deben ejecutar un script para la creación de los usuarios mencionados previo a su testeo, este script en concreto ha sido mofidicado para la realización de esta tarea incluyendo los datos necesarios que se han añadido para dar de alta a usuarios. Cabe destacar, que para lanzar estas pruebas, será necesario tener la aplicación desplegada, haber creado previamente un superusuario con las credenciales que aparecen en el script mencionado, o en su defecto, modificar dichas credenciales en el script por las de nuestro superusuario. Por último, para lanzar la prueba, ejecutar el comando locust Suggestions y usar la herramienta.

Una vez realizadas ambas pruebas y haberlas lanzado, las personas asigandas a las tareas deberán hacer commit y push del trabajo realizado, dando paso a la última parte, la integración.

### Integración
Finalmente, tras haber realizado commit de la tarea, el encargado de la misma deberá realizar un pull request hacia cabina-dev desde sus ramas y asignar a una persona que supervise el trabajo realizado. Las herramientas de control de errores y depuración del código usadas son Travis y Codacy. El equipo ha establecido que si se asigna la tarea a revisar, no se debe mergear a menos que al menos no tenga issues en Codacy, por lo cual este proceso podría llevar a que el revisor de la tarea, solicite revisar el analisis de Codacy de cara a correguir ciertos errores en el código. Esto se realiza mediante la sección de comentarios de la propia pull request solicitada y la persona asignada deberá bajarse la rama de trabajo y correguir estos errores antes del mergeo.

Finalmente, y con el cambio realizado, las ramas probadas y mergeadas en cabina-dev, finalmente se podrán pasar las tareas del proyecto de cabina a la columna Done.
Previamente el paso a producción, el equipo deberá asegurarse de que la rama de desarollo cabina-dev, sea funcional, no tenga errores al haberse mergeado el código y que todas las pruebas se lancen sin problemas. Una vez que el equipo ha verificado que nno hay problemas en desarollo, se solicita un merge a la rama de produción.

## Entorno de desarrollo

Para la realización del proyecto, el equipo de cabina valoró, en un primer lugar, que todos los integrantes del equipo trabajaran con el mismo entorno de desarrollo a efectos de reducir los problemas que pudieran surgir a la hora de compartir código o desplegar el propio proyecto.

Finalmente, y también debido a la manera en la que cada uno de los miembros del equipo habían estado siguiendo las sesiones prácticas de la asignatura, se optó por que se utilizara tanto una instalación nativa de Linux o Windows Subsystem for Linux (WSL).

En ambos casos se utilizó una instalación de [Ubuntu 20.04 LTS](https://ubuntu.com/download/desktop). De manera resumida:

* Se trabajó con Git como sistema de control de versiones.
* Python 3, para trabajar con entornos virtuales, donde se instalaban las dependencias que se requerían por la aplicación, y para trabajar con el framework.
* Django 2.0, framework con el que está desarrollado el software heredado “Decide”.
* PostgreSQL como base de datos para trabajar en local.
* Visual Studio Code como editor de código. Aquí se utilizaron algunas extensiones de apoyo para enriquecer las funcionalidades básicas del editor, como la extensión de soporte de Python, GitLens (integración con Git), Remote WSL (integración con WSL 2) y Trailing Spaces (eliminación de espacios blancos en el código).

En los casos en los que se ha trabajado con WSL, se ha hecho en concreto con la versión 2. Se facilita [enlace](https://docs.microsoft.com/es-es/windows/wsl/install-win10) a la documentación oficial de Microsoft donde se explica cómo instalar WSL en Windows 10.

Otro requisito a cumplir es la instalación de Visual Studio Code. En el siguiente [enlace](https://code.visualstudio.com/) se puede descargar el software y consultar las indicaciones de instalación.

A continuación, se explica cómo instalar el sistema Decide para poder trabajar y tener un entorno de desarrollo listo para realizar modificaciones en el código.

Se ha seguido el mismo procedimiento que se explicó y que se mostró en la Práctica 1 de EGC ([Instalación de Decide](https://1984.lsi.us.es/wiki-egc/index.php/Instalaci%C3%B3n_de_Decide)). Es necesario tener instalado Python 3 y PostgreSQL.

1. Se crea un entorno virtual en el que se instalarán las dependencias

```
# python3Env es el nombre que se le da al entorno virtual
$ python3 -m venv python3Env

# Activa el entorno virtual
$ source python3Env/bin/activate

# Pasa a ejecutar los comandos en dicho entorno
(python3Env)$
```

2. Se crea un usuario para PostgreSQL y una base de datos

```
# Pasa al super usuario de la base de datos PostgreSQL
(python3Env)$ sudo su - postgres

# Crea un usuario con contraseña
postgres$ psql -c "create user decide with password 'decide'"

# Crea una base de datos que se asigna al usuario creado
postgres$ psql -c "create database decide owner decide"

# Otorga permiso de creación de base de datos al usuario creado
postgres$ psql -c "alter user decide createdb"
```

3. Se clona el repositorio del proyecto y se crea una rama para desarrollo siguiendo la política de gestión del código fuente.

```
# Clona el repositorio con Git
(python3Env)$ git clone https://github.com/egc-guadalentin/decide.git

(python3Env)$ cd decide

# Crea una nueva rama para implementar la funcionalidad XXX
(python3Env)$ git checkout -b cabina-XXX
```

4. Se instalan las dependencias necesarias para el proyecto.

```
(python3Env)$ pip install -r requirements.txt
(python3Env)$ cd decide
(python3Env)$ cp local_settings.example.py local_settings.py
```

5. Se edita la configuración del archivo local_settings.py
    * Estable un BASEURL (e.g. 'http://localhost:8000')
    * Asigna ese BASEURL a todas las claves del diccionario APIS
    * Configura el diccionario DATABASES con los datos de la creación de la base de datos realizada en el punto 2.
6. Se realizan las migraciones de modelos para la creación de las tablas en la base de datos.

```
(python3Env)$ ./manage.py makemigrations
# ...
(python3Env)$ ./manage.py migrate
```

7. Se crea un super usuario para el sistema Decide

```
(python3Env)$ ./manage.py createsuperuser

# Sigue los pasos del prompt interactivo que aparece (nombre de usuario, email, password...)
```

Tras estos pasos, el entorno estaría listo para poder comenzar con la implementación de cualquier funcionalidad o para la resolución de cualquier problema detectado y reportado.

Desde el equipo de desarrollo de cabina se ha recomendado encarecidamente a sus miembros trabajar en un entorno nativo de Linux. Esto es, una instalación de Ubuntu 20.04 LTS bien como sistema operativo único del dispositivo o como sistema operativo instalado en una partición del disco duro.

Sin embargo, algunos miembros no tenían la posibilidad de contar con Linux como única instalación en su dispositivo y el hecho de particionar el disco duro causaba problemas a la hora de realizar el proceso de instalación de Ubuntu. En estos casos, se ha utilizado WSL 2 como alternativa, resolviendo el problema notablemente y permitiendo trabajar sin problemas desde Visual Studio Code como única herramienta a ejecutar. Gracias a la extensión Remote WSL de este software, desde el editor de código se tenía un punto de entrada a la instalación de Linux.

En el caso de tener que trabajar con WSL 2, es necesario realizar una serie de configuraciones, con respecto a Google Chrome, para poder utilizar ChromeDriver y ejecutar pruebas de interfaz gráfica de usuario. De lo contrario, al lanzar la suite de tests se produce un error y se interrumpe la ejecución. En el siguiente [enlace](https://www.gregbrisebois.com/posts/chromedriver-in-wsl2/) se explica la forma de instalar las dependencias necesarias y realizar la configuración en unos simples pasos.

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

### Ejecución del proceso definido

En este apartado se va a mostrar cómo se ha ejecutado el proceso de gestión de incidencias definido anteriormente en una incidencia gestionada por el grupo Decide Guadalentín.  Para este ejemplo hemos seleccionado la incidencia relacionada con el guardado de un voto, en la cual, participan los subsistemas cabina de votación y votaciones.

Una tarea del equipo de cabina era soportar preguntas de múltiple opción y de orden de preferencia. Al añadir los diferentes tipos de preguntas, fue necesario modificar [el encriptado y guardado de votos](https://github.com/egc-guadalentin/decide/commit/8e6a4392efb1f616862ed0b65d40bc2cf4c77534). Hasta el momento, solo se recibía un par de valores, alpha y una beta, correspondiente a la encriptación de una opción seleccionada, pero tras la modificación, podían enviarse tantas alphas y betas como opciones fueran seleccionadas. Esto, dio lugar a que el recuento de los votos (tally) diera un error al ejecutarse, pues no soportaba más de una opción encriptada.

Una vez detectado el problema, el equipo de la cabina se lo comunicó al subsistema de votaciones a través de una incidencia ([Issue 145](https://github.com/egc-guadalentin/decide/issues/145)) que cumple con la plantilla anteriormente definida.

Puesto que estaba siendo compleja la resolución de la incidencia, el coordinador de votaciones se puso en contacto con la coordinadora de cabina de votación para concertar una reunión a través de una videollamada. Todo ello, con el fin de detectar cuál era el problema y darle una posible solución.

Tras un largo rato de debate, sacamos en claro que era necesario que el voto almacenara una cadena de texto formada por las alphas separadas por comas, una cadena de texto formada por las betas separadas por comas y la primary key de la pregunta, para que al implementar las votaciones con múltiples preguntas, el [recuento](https://github.com/egc-guadalentin/decide/commit/1e5ea9828a0b3b0861c2a29e23e8e547face41df) no se tuviera que modificar de nuevo.

Finalmente, gracias al proceso de gestión de incidencias y a la integración continua entre los equipos, al unir las implementaciones de los distintos subsistemas el flujo referido a las votaciones funcionaba correctamente.

### Gestión de incidencias internas

Las incidencias internas se llevan a cabo cuando un miembro del equipo detecta un error en la documentación referente a la cabina o un error en el código relacionado con el módulo booth o store.

En primer lugar, el error será notificado al equipo a través de la herramienta principal de comunicación del grupo, Telegram. Tras esto, será necesario añadir una issue al proyecto de la cabina siguiendo las siguientes directrices.

Será obligatorio generar una nota que represente al fallo. Al Convertir dicha nota en issue, se deberá añadir en la descripción quien la envía y quien es el encargado de realizarla. Por último, será necesario detallar el problema y, si fuera posible, enumerar los pasos a seguir para obtenerlo.

Asimismo, se agregarán los elementos (prioridad, estado y tipo) que sean necesarios en dicha incidencia. Ellos, se deberán definir a través de las etiquetas generadas en el proyecto. La prioridad define la importancia de la incidencia, es decir, cuán de necesario es que se resuelva. Esta, puede tomar los valores alta, media y baja. El estado de la incidencia indica en qué fase se encuentra la incidencia, que puede ser abierta o cerrada. Por último, el tipo determina a qué parte del proyecto se refiere la incidencia, documentación o código; incremento funcional, resolución de un error, informativa o test.

Esta tarea se asignará al compañero que se ofrezca voluntario o al que se estime oportuno (es favorable que se trate del encargado o que haya trabajado en la funcionalidad en cuestión). El miembro asignado deberá crearse una rama para resolver el problema y denominarla tal y como se indica en la política de ramas de nuestro módulo. En esa rama, se resolverá el problema encontrado y se realizarán los test correspondientes si se tratase de solventar una funcionalidad.

Una vez se finaliza el arreglo, el miembro asignado será el encargado de realizar un pull request desde su rama a la rama de desarrollo de nuestro módulo y añadir como responsable al emisor de la incidencia. El responsable de la incidencia, deberá comprobar que el funcionamiento es correcto y que supera todos los aspectos de integración continua añadidos hasta el momento, que pueden ser Codacy y Travis.

En el caso de que existan errores en alguna de estas herramientas, el revisor deberá comunicarlo a través del propio pull request y será el miembro asignado a la incidencia el encargado de solucionarlos. Si en su defecto, todas las herramientas completan su ejecución de manera correcta, el revisor deberá unir la rama de la incidencia a la rama cabina-dev.

Por último, el miembro asignado será el encargado de modificar los elementos de la tarea.

A continuación, se detallan algunas tareas que han sido creadas siguiendo la estructura antes mencionada:

* Se encuentra un error en un test de suggesting debido a una fecha estática [Issue 297](https://github.com/egc-guadalentin/decide/issues/297) y [Pull request](https://github.com/egc-guadalentin/decide/pull/302).

* Se encuentra un error en el panel de control de la cabina. Se trata de modificar que, si un usuario no pertenece a un censo, no se le limite el acceso al resto de funcionalidades [Issue 471](https://github.com/egc-guadalentin/decide/issues/471) y [Pull resquest](https://github.com/egc-guadalentin/decide/pull/486).

* Se propone añadir algunos test de interfaz negativos al intentar realizar una votación  [Issue 315](https://github.com/egc-guadalentin/decide/issues/315) y [Pull request](https://github.com/egc-guadalentin/decide/pull/381).

### Ejecución del proceso definido

En este apartado se va a mostrar cómo se ha ejecutado el proceso de gestión de incidencias internas definido anteriormente en una incidencia gestionada por el subsistema de cabina de votación. El ejemplo de incidencia seleccionado está relacionado con la [Issue 387](https://github.com/egc-guadalentin/decide/issues/387).

Una tarea del equipo de cabina era [Issue 317](https://github.com/egc-guadalentin/decide/issues/317). Cuando el miembro del grupo estaba ejecutando los test antes de subir sus arreglos a la rama de la tarea anteriormente mencionada, se percató de que el coverage no se completaba y decidió añadir una incidencia.

Este error fue notificado a través de Telegram y añadido como tarea en el tablón del grupo ( [Issue 387](https://github.com/egc-guadalentin/decide/issues/387)). El encargado de realizarla, generó una rama siguiendo el formato propuesto [cabina-028](https://github.com/egc-guadalentin/decide/tree/cabina-028), añadió sus resoluciones y generó un [Pull request](https://github.com/egc-guadalentin/decide/pull/499) asignando como revisor al miembro que creó la incidencia.

El revisor comprobó que la integración continua se completaba y acepto la unión, pudiéndose visualizar a través de los comentarios del propio pull request.

## Gestión del código fuente

### Herramienta de gestión de repositorio

La tecnología de gestión de repositorios que se usará para el seguimiento y control del código será [Git](https://git-scm.com/), y el repositorio se alojará en [GitHub](https://github.com/) ([Decide Guadalentin](https://github.com/egc-guadalentin/decide)). Este repositorio contendrá el proyecto sobre el que trabajaremos todos los grupos. 

### Usage Model: Gestión de ramas, guía para hacer commit y restricciones

El proceso que simularemos para la gestión de las ramas será [GitFlow](https://www.atlassian.com/es/git/tutorials/comparing-workflows/gitflow-workflow) adaptado a las particularidades del proyecto. Contaremos con cinco tipos de ramas, la rama master, la rama develop(cabina-dev), las ramas de funcionalidad (cabina-XXX) y las ramas de parches (cabina-hXXX). A nivel de proyecto se comparte la gestión de las ramas master y develop, mientras que la gestión del resto de ramas será específica de nuestro módulo (cabina):

La rama [master](https://github.com/egc-guadalentin/decide/tree/master) contendrá las versiones estables del proyecto. Todo commit que hagamos a esta rama debe ser estable y estar listo para su despliegue y puesta en producción. Únicamente se subirán cambios a esta rama en los dos siguientes casos: En el lanzamiento de una nueva versión, en cuyo caso el commit realizado será resultado de la incorporación a master de la correspondiente nueva rama , o en caso de aplicar un parche que solucione una incidencia de producción, donde el commit resultará de la incorporación de una rama hotfix. Los commits a master solo los podrán hacer los coordinadores de los grupos, y tendrán que ser revisados por el resto de coordinadores para conseguir una aprobación unánime. De master se sacarán la rama develop común, y cuando se de el caso, las hotfix.

En cuanto a la rama [develop](https://github.com/egc-guadalentin/decide/tree/develop), habrá una común a todo el proyecto, y una para cada uno de los módulos, que se nombrarán como [nombredelmódulo-dev](https://github.com/egc-guadalentin/decide/tree/cabina-dev) y se crearán a parir de la develop común. En esta rama estará el código en desarrollo de la siguiente versión del proyecto. En ellas se incluirán cada una de las nuevas características que se vayan desarrollando para la siguiente versión del proyecto. 
Cada grupo subirá sus funcionalidades acabadas a la rama develop de su grupo y posteriormente se incorporará el código a la develop común a todo el proyecto previo al paso a la master. Quedará terminantemente prohibido subir a develop funcionalidades que no estén completamente terminadas, es decir, que se haya terminado todo lo especificado en la tarea, que se haya probado, que cuente con los respectivos test unitarios y que haya sido revisada por el coordinador o la personaje asignada a su revisión. A la develop de cada grupo se subirán cambios cuando una funcionalidad esté completamente terminada y con test unitarios que prueben su funcionamiento. Cada coordinador se encargará de gestionar la rama develop de su grupo, y se deberá supervisar los commits que se realicen a la misma. Preferiblemente será él mismo el que incorpore las ramas de funcionalidad de los desarrolladores de su grupo a su rama develop pero esta tarea podrá ser realizada por otro miembro del grupo siempre que el coordinador dé el visto bueno y se encargue posteriormente de revisar el trabajo realizado.

A la rama develop común solo harán commits los coordinadores, y será para incorporar los cambios desde la rama develop de su grupo(cabina-dev en nuestro caso) o para aplicar un parche/hotfix. Los cambios subidos a esta rama develop común tendrán que ser revisados por al menos otro coordinador a parte del que suba el cambio.

Las ramas feature se crearán a partir de las ramas develop de cada grupo y se nombrarán como [nombredelmodulo-#issueasociada](https://github.com/egc-guadalentin/decide/tree/cabina-025), cuando sea para una funcionalidad nueva cuyo desarrollo haya sido planificado por el módulo sobre el que se va a desarrollar. Estas ramas serán usadas por los desarrolladores para subir el código en progreso de su funcionalidad. En ellas podrán hacer commit cualquiera de los integrantes del equipo. Se debe hacer commit del progreso de la funcionalidad con la mayor frecuencia posible para evitar posibles pérdidas y asegurar que cualquier integrante del equipo tenga accesible la versión más actualizada del código de los compañeros en caso de necesitarlo. Todos los commits que se realicen a las ramas feature seguirán el siguiente [formato](https://github.com/egc-guadalentin/decide/commit/09f992d1292c4add712f9003db0baf1a09ff2667): nombredelmodulo - #issueasociada - Descripción del commit.

Las ramas hotfix se crearán a partir de cabina-dev y se nombrarán como nombredelmodulo-hotfix-#issueasociada-identificadordeversion. Estas ramas se crean cuando se necesita corregir un error urgentemente en una versión de producción. Una vez arreglado el error, se incorporan los cambios en las ramas master y develop tanto común como particular. Además, habrá que aumentar el número de la versión de master. Los commits hechos a estas ramas seguirán el siguiente formato: cabina - hotfix #issueasociada - Descripción del parche. Se permitirá subir cambios a estas ramas a los desarrolladores que pertenezcan al módulo donde se ha producido el error a corregir. Estos parches tendrán que ser revisados por el coordinador del grupo, y posteriormente, por el resto de coordinadores, para asegurar que el error ha sido corregido y probado antes de incorporarlo a producción.

Las ramas de release se crearán partir de la rama develop común y se nombrarán como release-identificadordeversion. Estas ramas llevan el código de la versión que se va a liberar próximamente, sobre ellas se preparará todo el código y se terminarán de pulir los errores y funcionalidades de cara a la puesta en producción. Cualquier desarrollador puede añadir cambios a estas ramas, pero estos cambios tendrán que ser supervisados el coordinador de su respectivo módulo el cual se responsabilizará de que el cambio esté probado y sea funcional y estable. Los commits a estas ramas seguirán el siguiente formato para el caso de nuestro grupo: nombredelmodulo - release #issueasociada - Descripción del commit. Una vez finalizada la rama, esta se debe incluir tanto en la rama develop tanto común como particular del módulo y en la rama master. La incorporación de esta rama sobre las anteriormente mencionadas tendrá que estar supervisada por los coordinadores de todos los grupos.

### Solicitud de merge y resolución de conflictos

El procedimiento que se seguirá para cuando se pretenda hacer una incorporación de una rama a otra de las que necesitan la confirmación de los coordinadores de los módulos (master o develop) será el siguiente:

Para el caso en el que es un desarrollador el que quiere incorporar su rama a una rama supervisada, primero deberá hacer el commit y subir todos los cambios a su rama cumpliendo con los requisitos y formatos anteriormente definidos. Posteriormente, deberá realizar una pull request para la incorporación de estos cambios a la rama supervisada. Finalmente, el coordinador revisará los cambios, dará el visto bueno y realizará la incorporación a la rama. La resolución de los conflictos que puedan darse durante el merge la realizarán en conjunto el coordinador y el desarrollador encargado del cambio, ya que el coordinador podría no conocer a fondo la nueva funcionalidad y cometer algún error durante la incorporación por falta de información.

Para el caso en el que un coordinador quiera subir las funcionalidades de su grupo a la rama develop común, deberá preparar todos los cambios en la rama develop de su módulo (cabina-dev) y asegurarse de que no hay errores, luego tendrá que solicitar una pull request a la rama develop común, y por último, otro coordinador revisará los cambios y dará el visto bueno para que, posteriormente, el que ha solicitado la incorporación o él mismo incorporen los cambios. La resolución de conflictos la realizará el coordinador que ha solicitado el cambio y tendrá que ser revisada por otro coordinador, o, en el caso de que sea el coordinador que revisó el cambio el que vaya a realizar el merge, la resolución la hará él mismo junto al que solicitó la incorporación.

Para el caso en el que se quiera realizar un lanzamiento en master, todos los coordinadores deben revisar los cambios que han hecho en su módulo en la rama develop y asegurarse de que todo está en orden. Una vez hecho esto, uno de los coordinadores realizará una pull request, y todos ellos tendrán que revisar los cambios del resto de módulos y comprobar su correcto funcionamiento. Cuando todos los coordinadores estén de acuerdo, se pasará a incorporar todos los cambios en la rama master. En caso de que la incorporación venga de una rama hotfix el encargado de hacer la pull request será el coordinador del módulo sobre el cual se aplica el parche. La resolución de los conflictos deberá realizarse en conjunto con todos los coordinadores.

### Cliente de Git

Por último, se ha establecido como recomendación, aunque no como obligación el uso de [GitKraken](https://www.gitkraken.com/) como cliente para Git. Aunque, como se ha comentado, no es obligatorio, se intentará que la mayor parte de los desarrolladores lo usen, ya que brinda una gran accesibilidad de cara al uso de Git, la gestión de ramas y la resolución de conflictos, lo que facilita el seguimiento de los procesos de gestión de código definidos a personas que no están familiarizadas con esta herramienta de gestión de repositorios o con el uso de procesos como GitFlow, aparte de hacer más fácil el prestar soporte entre los miembros del grupo al trabajar todos con el mismo cliente y tener, por tanto, que lidiar con los mismos posibles problemas.

Si no se desea hacer uso de ningún cliente también puede usarse la [consola](https://codigofacilito.com/articulos/commits-administrar-tu-repositorio) de Git.

Por último, el equipo cabina-dev ha recurrido a la propia consola de git bash y al comando git desde la consola de visual studio code para la gestión de ramas.

## Gestión de la construcción e integración continua

Para implementar integración continua en el proyecto se han estudiado las diversas técnicas posibles que se podían implementar y las distintas herramientas que se podían utilizar para ello.

Finalmente, todos los subgrupos del proyecto han llegado a un acuerdo y se ha decidido implementar un sistema de integración continua que permitiera ejecutar un conjunto de instrucciones dentro del repositorio por cada push o pull request de cada rama a este, realizando una build que procesa todos los tests del proyecto y los ejecuta, y que ha sido **Travis-CI**, y otro sistema de integración continua que permitiera realizar un análisis continuo de código y aportar datos acerca de distintos factores de calidad de los que dispone el proyecto, para lo cual se ha optado por implementar la herramienta **Codacy**. Con ello, se ha conseguido cubrir diferentes principios de la integración continua, como son mantener un repositorio único para todos los grupos, automatizar los builds o hacer que las pruebas se ejecuten de manera automática.

### Configuración de Travis-CI

Tal y como se ha explicado y trabajado en las clases prácticas, se ha procedido a la configuración de la herramienta Travis-CI, activándola en primer lugar en el repositorio común del proyecto. Tras realizar el primer build y obtener el esperado mensaje de ‘CODACY_PROJECT_TOKEN missing’ se ha accedido a la herramienta Codacy, en la cual se ha conseguido generar el token que se citaba en la primera build. Tras conseguir el token se han editado las propiedades del build de Travis incluyendo el token obtenido anteriormente en las variables de entorno.

El archivo más importante para la ejecución de Travis-CI es ‘.travis.yml’, el cual indica la configuración y también las instrucciones que debe realizar Travis-CI cuando se lance una build. Este archivo se ha configurado de forma que, antes de ejecutar el conjunto de instrucciones que se definirán más adelante, instale todas las dependencias y las librerías que necesita el proyecto y que están definidas en el fichero requirements.txt, la librería ‘codacy-coverage’, cuyo uso se explicará a continuación, y por último Selenium para las diferentes pruebas de interfaz integradas en el proyecto con la herramienta Selenium IDE. Tras esto, instala también ChromeDriver y GeckoDriver, que son los dos drivers utilizados en el proyecto para la ejecución de las pruebas de vista con Selenium. Así se permite comprobar el correcto funcionamiento de estas pruebas independientemente del driver usado para lanzarlas. Ambos drivers son descargados, descomprimidos y movidos a la carpeta /usr/bin, que es la ruta que toma por defecto estos drivers como ruta de instalación.

Tras instalar las dependencias necesarias, se ha configurado el proyecto para que antes de ejecutar los diferentes scripts que suponen el conjunto de instrucciones que debe seguir, se cree un usuario y una base de datos que utiliza la ejecución del build que se esté lanzando en ese momento y copie el archivo creado denominado ‘local_settings.travis.py’ y le cambie el nombre a ‘local_settings.py’, para que este haga la función de ajuste local de la aplicación, conteniendo los módulos que usa la aplicación, la url de cada API, que será la de localhost, y los datos de la base de datos de la aplicación.

En el último paso, el script está organizado en etapas que realizan un build para cada subsistema. Por tanto, por cada etapa está configurado para que, tras la instalación previa necesaria, entre en la carpeta ‘decide’ y ejecute un comando denominado ‘coverage run –branch –source=. ./manage.py test <subsistema> –keepdb –with-xunit’, que se encarga de lanzar todos los tests de la aplicación, realizando un análisis de la cobertura que tienen sobre el código fuente (coverage) e indicando que mantenga la base de datos después de terminar una prueba, con lo que la siguiente prueba no tendría que volver a crearla. Tras esto, se ejecuta el comando ‘coverage xml’ para generar un informe acerca de la cobertura previamente analizada y, por último, se ejecuta la instrucción ‘python-codacy-coverage –r coverage.xml’ para que la cobertura previamente realizada actualice la que se ha obtenido en la herramienta Codacy, actualizando sus datos. Todos los comandos mencionados se ejecutan en scripts como etapas separadas para cada subsistema.

Para finalizar, se ha configurado que al ejecutar un build cuyo resultado sea fallido envíe una notificación por correo electrónico a los coordinadores de los diferentes grupos, para informar a estos que la ejecución de las pruebas ha fallado, pero que no envíe un correo si se ha realizado correctamente, para evitar que la herramienta produzca demasiado spam.

Una vez se haya ejecutado el script, en el log del build realizado se mostrarán los resultados de la ejecución, realizando las instalaciones previas y mostrando el resultado de cada instrucción definida en el script, teniendo un valor de 0 si se ha ejecutado correctamente o un valor 1 si por el contrario ha fallado.

Si se han ejecutado correctamente las instrucciones previas al lanzamiento de las pruebas, realizará las pruebas y mostrará, en caso de que falle alguna, la prueba que ha fallado y la razón por lo que lo ha hecho y obtendrá un valor 1 la instrucción. Por el contrario, si se realizan correctamente, se obtendrá un valor 0 en esta instrucción y podrá generar el informe de cobertura y, con ello, el build se habría realizado correctamente.

Para finalizar la configuración, se ha modificado el README.md del proyecto en Github para que incluya gráficamente el resultado del último build ejecutado del proyecto.

Este es el [enlace](https://www.travis-ci.com/github/egc-guadalentin/decide) al repositorio de la asignatura en la herramienta Travis-CI.

### Cabina de votación
Aunque el conjunto de los subgrupos nos hemos coordinado para llegar a acuerdos en las políticas de integración continua, en el subsistema de cabina se decidió realizar un script propio de Travis-CI para las pruebas internas de nuestro módulo durante el proceso de desarrollo. Una vez se generó el común del grupo, este se dejó en desuso. A continuación, se muestra el script que hemos utilizado y las diferencias con el script usado finalmente en el proyecto conjunto.

```
	dist: xenial

	services:
		- postgresql
	addons:
		postgresql: "9.4"
		google: stable
	before_script:
		- psql -U postgres -c "create user decide password 'decide'"
		- psql -U postgres -c "create database test_decide owner decide"
		- psql -U postgres -c "ALTER USER decide CREATEDB"
		- cp decide/local_settings.travis.py decide/local_settings.py
	language: python
	python:
		- "3.6"
	install:
		- pip install -r requirements.txt
		- pip install codacy-coverage
		- pip install selenium
		- sudo apt-get install libxss1 libappindicator1 libindicator7
		- sudo apt-get install chromium-browser
		- wget -N https://chromedriver.storage.googleapis.com/83.0.4103.39/chromedriver_linux64.zip
		- unzip chromedriver_linux64.zip
		- rm chromedriver_linux64.zip
		- sudo mv -f chromedriver /usr/bin
		- sudo chmod +x /usr/bin/chromedriver
	script:
		- cd decide
		- ./manage.py makemigrations #Se realiza para solucionar un error del proyecto
		- ./manage.py migrate
		- coverage run --branch --source=. ./manage.py test --keepdb
		- coverage xml
		- python-codacy-coverage -r coverage.xml
```

Las principales diferencias de nuestro script con respecto al usado en el proyecto general son varias. Por un lado, hemos prescindido de la instalación de Geckodriver y de una versión del navegador de Firefox pues para nuestros test de interfaz no eran necesario y nos bastaba con Chromedriver. Tampoco hemos paralelizado los builds de los tests, ya que en nuestra rama trabajábamos solo con los tests de nuestro subsistema. Por último, debido a que se obtenía errores en el despliegue de Travis por culpa de dependencias entre módulos de la aplicación, decidimos crear las migraciones al inicio de la build en lugar de añadirlas al proyecto como ha decidido finalmente el conjunto de subgrupos.

### Despliegue continuo

El equipo completo de decide-full-guadalentin ha decidido completar el proceso de construcción e integración continua con el lanzamiento o despliegue continuo de la aplicación. Esto es posible gracias al trabajo conjunto de las tecnologías Travis y Heroku, las cuales permiten que tras cada construcción de la aplicación se pueda realizar un lanzamiento en la nube y, de esta manera, poder llevar un seguimiento del proceso de despliegue desde etapas tempranas del desarrollo.

Cada subsistema se encargará de desplegar su “propio” servicio con el fin de que, para futuros cambios o mejoras, se pueda hacer uso de este procedimiento. Desde decide-full-guadalentin-cabina hemos editado el script de configuración de Travis del equipo para que únicamente se realice una build con las pruebas unitarias y de controlador del módulo de cabina y, tras obtener un resultado satisfactorio, se despliegue la aplicación en la web en https://decide-full-guadalentin-cabina.herokuapp.com/. A continuación, exponemos la implementación de este proceso de despliegue continuo en nuestro subsistema.

El procedimiento se recoge en la [guía de la práctica](https://1984.lsi.us.es/wiki-egc/index.php/Integraci%C3%B3n_Continua_y_Despliegue_Continuo) de integración y despliegue continuo. Es importante haber desplegado con anterioridad la aplicación en Heroku, actividad realizada tal y como se explica en la sección Gestión de liberaciones, despliegue y entregas. En primer lugar, la herramienta Travis requiere una clave de Heroku para realizar el proceso que, como buena práctica, ha sido encriptada. Esto requiere de la descarga de Travis CLI en nuestro entorno la cual es muy sencilla de realizar. Tras estos primeros pasos únicamente se necesita editar el fichero .travis.yml para incluir el nombre de la aplicación, la clave encriptada y las condiciones para el despliegue.

Nuestra intención es que se realice un despliegue siempre que se haga algún cambio en las ramas que se generan en nuestro subsistema. Es decir, la condición será, en un principio, para todas las ramas pero estas deberán de cumplir la condición de que comiencen por la cadena “cabina”. Las líneas de código que se añaden son las siguientes:

```
deploy:
   provider: heroku
   app: decide-full-guadalentin-cabina
   strategy: git
   api_key: 
     secure: <<apikey_encriptada>>
   on:
     all_branches: true
     condition: $TRAVIS_BRANCH =~ ^cabina.*
```

La información para hacer una construcción con condiciones se obtiene de la [página de documentación de Travis](https://docs.travis-ci.com/user/deployment/). 


## Gestión de liberaciones, despliegue y entregas
La gestión de liberaciones, despliegue y entregas es un proceso conjunto de toda la organización de decide-full-guadalentín, por lo que cada una de las partes que componen este epígrafe ha sido resultado de discusiones y acuerdos por parte de los coordinadores de los subsistemas.

### Liberaciones
Las liberaciones son iteraciones de software implementables que se empaquetan y distribuyen con el objetivo de que la utilicen otras personas. En nuestro caso, las liberaciones se destinan a las entregas de la asignatura Evolución y Gestión de la Configuración. Este proceso se detalla en próximas secciones.
Estas liberaciones se basan en los [etiquetados](https://docs.github.com/en/github/administering-a-repository/viewing-your-repositorys-releases-and-tags) de Git, que señalan un punto específico en el historial del repositorio. A partir de una etiqueta o tag, se crea una nueva liberación.
El software preparado para la liberación se obtiene siempre de la rama master o principal del repositorio, una vez se haya considerado que todos los incrementos, pruebas y correcciones necesarias se han incluido correctamente. El desarrollo de cada modulo se da lugar en ramas diferentes para cada uno de los subsistemas de nuestro equipo, que se integran posteriormente para unificar todos los cambios, mejoras y solución de errores. Para que un cambio importante o solución de error que se realice en una rama externa llegue a la rama master, se tiene que realizar un mezclado de esa rama con la rama master. Se puede acceder al histórico de tags y liberaciones de nuestro repositorio a través del siguiente [enlace](https://github.com/egc-guadalentin/decide/releases).
Estas liberaciones se contienen en un entorno integración continua. Con herramientas como [Travis CI](https://travis-ci.org/) se detectarán cambios en la rama principal y, si esta rama no presenta errores (lo que depende del resultado de las pruebas del sistema) desplegará el sistema en Heroku. Este servicio, el cual se presenta en la sección de Despliegue, se encargará de mantener el proyecto disponible para cualquier usuario de la red.

#### Licencia
El proyecto decide-full-guadalentín ha decidido mantener la licencia heredada del proyecto [EGCETSII/decide](https://github.com/EGCETSII/decide), ya que es un fork o copia del mismo.  Este proyecto usa la licencia [AGPL-3.0 License](https://github.com/EGCETSII/decide/blob/master/LICENSE), lo que implica que cualquier proyecto que use código de este debe poner a disposición de cualquier usuario el código fuente completo bajo esta misma licencia. Nosotros queríamos ofrecer a cualquier desarrollador estas mismas prestaciones.
De esta forma, la licencia que usa decide-full-guadalentín también es _GNU Affero General Public License v3.0_

Se trata de un tipo licencia copyleft la cual tiene, entre otras, las siguientes condiciones a destacar:
* Poner a disposición el código fuente completo del proyecto y las modificaciones que se hayan realizado.
* Deben conservarse los avisos de derechos de autor y licencias. 
* Los contribuyentes proporcionan una concesión expresa de derechos de patente. 
* En caso de  proporcionar un servicio a través de una red, el código fuente completo debe estar disponible.
* Se permite el uso privado y comercial del sistema.
* Se permite la distribución y modificación del código bajo las mismas condiciones de licencia.

### Despliegue
El despliegue de la aplicación, en cualquiera de las modalidades que presentaremos más adelante, es  un proceso esencial a la hora de asegurar que el desarrollo de un sistema ha conseguido los resultados esperados. Sirve para hacer el producto accesible para los usuarios y otros desarrolladores y provee de la infraestructura necesaria para que cualquier individuo pueda hacer uso del mismo. En decide-full-guadalentín y, en particular para el subsistema de cabina, se distinguen tres modalidades de despliegue de la aplicación desarrollada.

#### Despliegue en local
La aplicación debe ser desplegada en la máquina de cualquiera de los trabajadores con el fin de desarrollar los incrementos establecidos, crear pruebas, corregir fallos, etc. La forma de realizar este proceso se describe en la sección Entorno de desarrollo.

#### Despliegue en contenedores
Como hemos aprendido en la asignatura que nos ocupa, los contenedores son formas de almacenar todas las necesidades y dependencias de una aplicación para hacerla funcionar correctamente. Permiten que el sistema se ejecute dentro de una máquina sin interferir en los procesos que pudiesen estar funcionando en ella. Existen varias alternativas en cuanto a software para la gestión de contenedores, siendo Podman y Docker los dos proveedores de este tipo de servicios que hemos conocido en EGC. 
Para este proyecto hemos escogido Docker, en particular, Docker Compose. En su [documentación] (https://docs.docker.com/compose/) podemos entender que se trata de una herramienta para definir y ejecutar aplicaciones formadas por varios contenedores. Su incorporación en decide-full-guadalentín-cabina se realizó mediante la [guía de la práctica](https://1984.lsi.us.es/wiki-egc/index.php/Despliegue_de_aplicaciones:_Contenedores) de la asignatura donde se explicaban este tipo de tecnologías. 
El despliegue mediante Docker Compose es sencillo siguiendo los pasos mencionados en la guía anterior. Basta con editar el fichero docker-compose.yml para que se construya una imagen de una versión de postgres determinada, actualizar el archivo Dockerfile para que clone la rama pertinente y crear un docker-settings.py que será el encargado de actuar como el local-settings.py dentro del contenedor.
Únicamente debimos tener en cuenta un pequeño cambio: debido a dependencias existentes entre la aplicación authentication del sistema y algunos módulos de Django, el despliegue con Docker Compose erraba al migrar los contenidos. La solución es sencilla, sustituimos la línea del archivo docker-compose.yml donde se realizaba el proceso por el siguiente código:

```
command: ash -c "python manage.py makemigrations && python manage.py migrate && gunicorn -w 5 decide.wsgi --timeout=500 -b 0.0.0.0:5000"
```
#### Despliegue en la nube
Este es el último paso para hacer que un producto software esté a disposición de cualquier usuario de la web. Para realizar el despliegue de nuestra aplicación ha sido hacer uso de un servicio Pass, es decir, plataforma como servicio. En nuestro caso, nos hemos decantado por Heroku.
Este software permite desplegar nuestra aplicación de manera gratuita en la web de una forma sencilla y, además, incluir un proceso de integración continua en el proceso de despliegue haciendo uso de Travis.
Heroku requiere que el desarrollador esté registrado en su base de datos. Una vez cumplido dicho requisito, puede crear una aplicación y relacionarla con un repositorio git remoto. Para que la construcción se realice de manera satisfactoria es necesario añadir un archivo llamado Procfile a la carpeta del repositorio donde se prepara el repositorio para el despliegue y, a continuación, se lanza. Como se mencionó anteriormente en el apartado Despliegue en contenedores, nuestra aplicación tiene una serie de dependencias por las cuales se encuentran fallos si no se generan migraciones iniciales antes de hacerlas. Por ello, en el archivo mencionado hemos de añadir la orden makemigrations al preparar el despliegue. Acto seguido se han de incluir sentencias necesarias al fichero settings.py del sistema, así como la dirección web donde estará disponible la aplicación. Para finalizar el proceso de configuración hemos de añadir un par de dependencias al fichero de requisitos.
Una vez desarrollados todos esos pasos basta con hacer un push al repositorio de heroku relacionado con nuestro despliegue y este servicio se encargará de poner a disposición la aplicación. Para poder hacer uso de ella es necesario introducirse en la máquina de despliegue mediante el siguiente comando
```
heroku run -a nombre_app bash
```
para realizar, si fuese necesario, las migraciones y crear un usuario administrador del sistema. 
Es importante mencionar que, debido a que el servicio del que se hace uso es gratuito, las prestaciones no son las más adecuadas. Debido a este hecho, cuando un usuario intenta enviar su voto, se produce un error interno del servidor. El error ocurre porque la encriptación de los datos consume una cierta cantidad de tiempo la cual consume el tiempo de timeout de las peticiones del servidor gratuito de heroku. Desde el subsistema decide-full-guadalentín-cabina hemos decidido relacionar, al menos, una de las cuentas de github estudiante de los integrantes del subgrupo con Heroku para disponer de servidores con mejor rendimiento. Los pasos necesarios para la vinculación de cuentas vienen detallados en la web del servicio, en esta [dirección web](https://www.heroku.com/github-students/signup). Nuestra aplicación desplegada se puede visitar en https://decide-full-guadalentin-cabina.herokuapp.com.  
Este proceso se ha completado siguiendo [la guía de la práctica](https://1984.lsi.us.es/wiki-egc/index.php/Despliegue_de_aplicaciones:_PaaS) de despliegue de aplicaciones. Los contenidos relativos a la integración y despliegue continuo se explican en la sección Gestión de la construcción e integración continua.

### Entregas
Las entregas han sido establecidas por el profesorado de la asignatura Evolución y Gestión de la Configuración, siendo las fechas y objetivos de las mismas los siguientes:

* **M0**	Inscripción de los equipos	        _30 de Octubre_
* **M1**	Sistema funcionando con incremento	_6 de Noviembre_
* **M2**	Seguimiento	                        _7 de Enero_
* **M3**	Entrega y defensa de proyectos	        _Semana del 18 de enero_
* **M4**	Mejoras	                                _5 de  Febrero_

Tanto para la entrega M3 y como la M4 se dispone una liberación funcional extraída del [repositorio](https://github.com/egc-guadalentin/decide) del proyecto egc-guadalentón-decide, junto con la documentación del proyecto y la aplicación decide desplegada tanto en local, en los portátiles de los integrantes, como en la nube, pudiendo acceder desde cualquier navegador.

### Nombrado e identificación de entregables
La política de versionado seguirá la siguiente estructura:

> X.Y

Donde X representa el milestone en concreto e Y representa el año en el que se realiza el despliegue.


## Ejercicio de propuesta de cambio

Para la solicitud del cambio propuesto, el equipo de cabina ha pensado en modificar la gráfica de votaciones realizadas por usuarios durante los últimos doce meses que aparece en el dashboard de cabina. La idea es incluir en esa misma gráfica el porcentaje de participación asociado al usuario que esté logeado en ese momento. Para la inclusión del cambio, se asignarán distintos roles a cada miembro del equipo para la realización de las tareas que comprendán dicho cambio. Los distintos procedimientos que se realizarán son:

### Gestión de la tarea en GitHub
Uno de los miembros del equipo será el encargado de la gestión de la tarea durante su realización. Esto incluye:

- Crear de la tarea en el proyecto de GitHub, redactar la descripción y asignarla a las personas encargadas de la misma.
- Revisión del pull request

Para ello, esta persona deberá crear una nota en la columna "To Do" del tablero de GitHub del proyecto Cabina, transformarla en issue, y añadir una descripción acorde a la propuesta. Esta tarea se la asignará a tres personas, que serán las encargadas de implementar los cambios y realizar las correspondientes pruebas.

### Realización de la tarea
Dos integrantes del equipo se encargarán de implementar las modificaciones de código correspondientes a la propuesta de cambio solicitada. Por otro lado, la tercera persona asignada, se dedicará a realizar las pruebas de código. De modo resumido, los pasos son:

- Creación de rama de trabajo
- Implementación de la propuesta
- Desarrollo de pruebas unitarias

En primer lugar, uno de los encargados de implementar la tarea, creará la rama de trabajo desde `cabina-dev`. Puede hacerlo a través de GitHub o ejecutando los siguientes comandos desde la terminal:

-`git clone https://github.com/egc-guadalentin/decide.git`, en caso de que no tenga ya clonado el repositorio en local

-`git checkout cabina-dev` y `git pull`, para tener la rama cabina-dev actualizada en local

-`git checkout -b nueva-rama`, para crear la rama a partir de la rama en la que nos encontramos, en nuestro caso, cabina-dev

Esta misma persona, en su entorno de trabajo, activará el entorno virtual con el comando `source egc/bin/activate`, y el servicio de postgresql mediante `sudo service postgresql start`, si no los tiene ya activados y realizará las migraciones a la base de datos que debe tener previamente creada, ejecutando los comandos `python manage.py makemigrations` y `python manage.py migrate` (estando situado en el directorio `decide/decide` del proyecto). A partir de este momento se pueden empezar a realizar las modificaciones pertinentes.

Estas modificaciones se hacen principalmente sobre el archivo `views.py`, en concreto en los métodos `last_12_months_votings_user` y `votings_user_by_type`. Además se creará un nuevo método denominado `get_participation_percentage` que devuelva la participación porcentualmente.

También se añadirán al archivo `dashboard.html` las modificaciones necesarias del código JavaScript donde se genera la gráfica que se solicita cambiar.

Una vez que se haya verificado que la implementación de los cambios es correcta, se ejecutará el comando `git add .` para añadir todos los cambios registrados hasta el momento. A continuación, se realizará un commit a la rama con el [formato](https://github.com/egc-guadalentin/decide/wiki/Pol%C3%ADtica-de-ramas-del-repositorio-de-cabina) establecido por el módulo (cabina - título de la issue y  Descripción del commit), a través del comando `git commit -m "Mensaje de commit"`. Acto seguido, se ejecutará `git push` y se subirán los cambios realizados al repositorio remoto.

La persona encargada de realizar la prueba unitaria en el archivo `tests.py`, abrirá su entorno de trabajo y seguirá los procedimientos anteriormente mencionados para descargarse los cambios que se hayan implementado, configurar su entorno virtual y hacer las migraciones. Tras comprobar que los test sean correctos, deberá subir los cambios al repositorio remoto.

Una vez finalizados los cambios y lanzados los test, uno de estos miembros creará un pull request en GitHub, en el que se asignará a otro integrante del equipo para que realice la revisión de la solicitud de mergeo y la acepte.

### Despliege en Docker
Otro miembro se encargará de realizar el despliegue mediante Docker.

Para el despliege en Docker, se debe editar el archivo `Dockerfile`, cambiando la versión de Python a la 3.7 y haciendo referencia a la rama actual en la que se haya hecho el cambio.

Posteriormente, hemos de modificar el archivo `docker-compose.yml`. En él se añadirá la versión 10.15 de postgres y añadiremos la contraseña como variable de entorno.

Antes de finalizar, debemos editar el archivo `docker-settings.py` para introducir la contraseña de postgres.

Por último, ejecutamos el comando `docker-compose up`, que construirá las imágenes y contenedores necesarios. Una vez desplegado, lanzamos `docker run -it container_id ash`, introduciendo el id del contenedor de decide_web. Desde ahí podemos crear el superusuario.

### Despliegue en la nube
El miembro restante se encargará de desplegar la aplicación en la nube.

El primer paso para desplegar la aplicación es iniciar sesión en Heroku desde la terminal usando el comando `heroku login`. Una vez realizado este paso, es necesario establecer la rama remota de la tecnología de despliegue mediante `heroku git:remote -a decide-full-guadalentin-cabina`.

Comprobaremos que los archivos `Procfile`, `settings.py` y `requirements.txt` incluyen las líneas de código necesarias para el despliegue en la nube. Si es el caso, basta con ejecutar el comando `git push heroku nombre_rama:main` para que el estado de la rama se suba al servidor donde está nuestra aplicación.

Es posible que, una vez haya terminado el proceso, sea necesario crear un superusuario para navegar correctamente por Decide. Para ello, es útil el comando `heroku run -a decide-full-guadalentin-cabina bash`, que nos permitirá hacer las operaciones que estimemos oportunas en la bash del equipo en el que está desplegada la aplicación. Una vez terminada la defensa podremos proceder a apagar el servidor con el comando `heroku ps:scale -a decide-full-guadalentin-cabina web=0`.
    

## Conclusiones y trabajo futuro

El módulo cabina de votación, está bastante satisfecho con el trabajo realizado, la asignatura nos ha permitido profundizar en los conceptos de evolución del software en general y en concreto, en la gestión de la configuración, viendo técnicas, procesos y herramientas para un manejo eficaz y sistemático de la evolución. Aunque muchas de estas herramientas ya las hemos visto a lo largo de nuestra trayectoria académica, la libertad que se nos brinda y la oportunidad de integrarnos con otros equipos, ha sido una experiencia innovadora para el equipo de cabina que, siendo un equipo que lleva trabajando unido desde hace unos años, ha podido encontrar retos y problemas que de forma satisfactoria hemos podido resolver. 

Como aspecto a resaltar, la gestión del tiempo y la libertad a la hora de trabajar en los incrementos a realizar ha dado lugar a aspectos sobre el proyecto que el equipo habría querido refinar pero que, por falta de tiempo, no han sido posibles. Por todo esto, el equipo piensa que hay muchos aspectos a mejorar en el proyecto, como futuros incrementos y aspectos a pulir dentro del propio equipo, además, se comentarán aspectos que el equipo piensa que pueden mejorarse en la propia asignatura de cara al próximo curso.

Mejoras en el proyecto
- **Trabajo con la API integrada de decide**, puesto que el equipo piensa que no se ha trabajado todo lo bien que se habría podido con la propia API de decide, este aspecto a mejorar es más interno ya que las funcionalidades han sido realizadas de igual modo.
- **Integrar correctamente el inicio de nuestra cabina**, el equipo opina que el login y logout que se realiza en nuestro dashboard, debería integrarse al acceder a decide puesto que la propia aplicación ya tiene muchas opciones y tendría más sentido que el inicio fuese en esa vista de home que integra el mismo decide.
- **Mejorar la validación de las votaciones**, aunque se han validado muchos aspectos en la votación, el equipo cree que todavía hay aspectos a tener en cuenta que se podrían validar de cara a futuros incrementos, uno de ellos es que, si se deja una votación de múltiples preguntas con alguna de ellas sin responder, no es posible acceder a la misma. Esto nos lleva a siguiente punto.
- **Las votaciones únicamente salen disponibles si en ninguna pregunta se ha votado**, este aspecto consiste en que si se vota en una pregunta la votación desaparece. La propuesta del equipo es realizar una validación interna y en el mejor de los casos que se pudiese acceder a la pregunta restante de esa votación.
- **Realizar la votación desde el controlador en vez de realizarlo desde la vista**, finalmente, el equipo piensa que una integración de la votación que se realice en el controlador en vez de realizarlo en la vista sería una mejor implementación del incremento realizado. Aunque opinamos que esta arquitectura es a la que el equipo está acostumbrado de anteriores proyectos.


Mejoras en el equipo
- **Mejor simulación de gitFlow**, aunque el equipo ha realizado una aceptable simulación de gitflow, en momentos de depurar algún error o realizar alguna modificación sobre el código, se podría haber seguido gitflow de forma más eficiente.
- **Mejor gestión de las incidencias**, la gestión de las incidencias ha sido desde un principio un aspecto importante en el equipo y aunque la integración con otros equipos se ha realizado correctamente, la propia gestión interna se podría haber realizado mejor y no haber recurrido tanto a herramientas de mensajería interna al equipo.
- **Arranque con la tecnología muy lento**, el equipo al principio ha tenido dificultades puesto que se enfrentaba a una tecnología y framework nuevos, por lo cual esto ha ralentizado el arranque del proyecto. Por suerte el esfuerzo y trabajo del equipo ha permitido afrontar este tipo de dificultades de carácter técnico.

Mejoras en la asignatura
- **Gestión de la configuración del entorno**, el equipo opina que no se deja bien claro la configuración del entorno de trabajo y esto deriva en que a la larga, en el equipo haya integrantes trabajando con distintos entornos de trabajo, ya sea con wsl2, una máquina virtual o una distribución de ubuntu, unificar este aspecto desde el inicio y concretar qué único entorno de trabajo se ha de usar en la asignatura, resolvería muchos problemas de tiempo y errores en el despliegue del proyecto.
