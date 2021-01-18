# Decide-Full-Guadalentin-Usabilidad

* Grupo 1
* Curso escolar: 2020/2021
* Asignatura: Evolución y gestión de la configuración
* Milestone en el que se entrega la documentación: M3

### Miembros del equipo:

* [Díaz Fernández, Marta](https://github.com/mardiafer13) 7
* [Ferández González, Marco Antonio](https://github.com/marfergon23) 8
* [Marín Serrano, María](https://github.com/Seelenfur) 9
* [Parras Moreno, Alberto](https://github.com/albparmor2) 8
* [Romero Romo, Moisés](https://github.com/moiromrom) 8
* [Sánchez León, Sergio](https://github.com/sersanleo) 10

### Documentación del proyecto
* [Documento del proyecto](https://github.com/egc-guadalentin/decide/wiki/Documento-del-proyecto-(Usabilidad-y-Dise%C3%B1o))
* [Diario del equipo](https://github.com/egc-guadalentin/decide/wiki/Diario-del-Equipo-(Dise%C3%B1o-y-Usabilidad))

### Enlaces de interés:
* [Repositorio de código](https://github.com/egc-guadalentin/decide)
* [Sistema desplegado](https://egc-guadalentin-usabilidad.herokuapp.com/)
* [Estudio de accesibilidad](https://github.com/egc-guadalentin/decide/wiki/Estudio-accesibilidad-(Dise%C3%B1o-y-Usabilidad))
* [Estudio de usabilidad](https://github.com/egc-guadalentin/decide/wiki/Estudio-usabilidad-(Dise%C3%B1o-y-Usabilidad))

## Resumen ejecutivo

### Indicadores del proyecto

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| [Díaz Fernández, Marta](https://github.com/mardiafer13)  | 24  | 32  | 917  | 2  | 10  | **Editar css actual y css para daltónicos** según los estudios de accesibilidad e **Implementar** la traducción de la web al español y pop up de administración |
| [Fernández González, Marco Antonio](https://github.com/marfergon23)  | 28  | 15  | 551  | 6  | 7  | **Implementar ventanas emergentes** de alertas y confirmaciones para incrementar la usabilidad  |
| [Marín Serrano, María](https://github.com/Seelenfur)  | 58  | 75  | 2654  | 5  | 16  | **Implementar vista home**, para dirigir al usuario a esta vista cuando abran la web, **Implementar nuevo menu** que contenga el logo para navegar fácilmente a home desde cualquier vista de la web e **Implementar dos nuevos estilos**, uno nocturno y otro para daltónicos con tritanopia |
| [Parras Moreno, Alberto](https://github.com/albparmor2)  | 40  | 28  | 739  | 10  | 7  | **Asegurar que las vistas son legibles por ordenador**, añadiendo una vista para ayudar a los usuarios a usar este lector e **Implementar vista de registro**  |
| [Romero Romo, Moisés](https://github.com/moiromrom)  | 24  | 20  | 1198  | 1  | 7  | **Cambio del tamaño de la letra** para incrementar la accesibilidad a usuarios con problemas de visión e **Implementación de vista para modificar los datos del perfil**  |
| [Sánchez León, Sergio](https://github.com/sersanleo)  | 45  | 55  | 1865  | 6  | 13  | **Implementar atributo estilo en los usuarios** para guardar si un usuario es daltónico o no, **Editar vista home** añadiendo el contenido, botones, enlaces necesarios y un pequeño *dashboard* e **Implementar selección automática de estilo en todas las páginas** dependiendo del nuevo atributo |

La tabla contiene la información de cada miembro del proyecto y el total de la siguiente forma:
* Commits: solo contar los commits hechos por miembros del equipo, no lo commits previos
* LoC (líneas de código): solo contar las líneas producidas por el equipo y no las que ya existían o las que se producen al incluir código de terceros
* Test: solo contar los test realizados por el equipo nuevos
* Issues: solo contar las issues gestionadas dentro del proyecto y que hayan sido gestionadas por el equipo. En nuestro caso, para contar las issues, hemos tenido en cuenta que cualquier issue abierta sobre una documentación, cuenta como una sola para cada miembro (1 issue por documento en el que se ha participado). Además, hemos contado todos los test como una issue de pruebas en general para cada miembro. En cuanto a las issues para hotfix, solo se han contado si son sobre código que no pertenece a la misma persona (pues, si pertenece a la misma, se cuenta como una sola tarea aunque la haya hecho en varias partes).
* Incremento: principal incremento funcional del que se ha hecho cargo el miembro del proyecto

**Evidencias**
* [Evidencias del conteo de horas](https://drive.google.com/file/d/1tX6E0YNmQZWIs3RtXpkJsu7eTm0plXYd/view?usp=sharing)
* [Evidencias de las issues](https://github.com/egc-guadalentin/decide/projects/5)
* Evidencias del número de líneas de código y commits:
  ![](https://i.postimg.cc/nVmPLRWG/LoC.jpg)
* Evidencias del número de tests:
  * **Marta**: test_popup_admin.py y test_translation.py del módulo authentication.
  * **Marco**: TestUI04_popup_login.py, TestUI07_login_success.py, TestUI08_login_fail.py y TestUI09_login_logout del módulo decide; tests de carga: Login, Logout y HelpVoiceAssisstant.
  * **María**: "TestUI01_main_logo_main.py", "TestUI02_main_cambio_idioma.py", "TestUI03_main_voice_main.py" del módulo decide, "test_changestyle_tritanopia" y "test_changestyle_night" de "test.py" del módulo authentication.
  * **Alberto**: Módulo decide: TestUI05_sign_up_success.py y TestUI06_sign_up_fail.py. Módulo authentication: test_signin_username_required, test_signin_password_required, test_signin_sex_required, test_signin_style_required, test_signin_email_format_invalid, test_signin_password_format_invalid, test_signin_user_already_exist y test_signin_success.
  * **Moisés**: "TestUI_10_modify_success.py" del módulo decide.
  * **Sergio**: tests de carga Register y ModifyUser; test "test_getuser" de voting; tests "test_changestyle", "test_changestyle_inexistent_style" y "test_changestyle_inexistent_token" de authentication.

#### Herramientas usadas para medir los indicadores:
* **Clockify** para medir el tiempo empleado en cada tarea y en total por cada miembro del equipo.
* **GitHub y consola de comandos** para controlar las tareas, medir los commits hechos por cada miembro y las líneas de código añadidas y eliminadas por estos. (Comando usado: git log --all --numstat --pretty="%H" --author="author" --since=1.year | awk 'NF==3 {plus+=$1; minus+=$2} NF==1 {total++} END {printf("lines added: +%d\nlines deleted: -%d\ntotal commits: %d\n", plus, minus, total)}')

### Integración con otros equipos
Nos hemos integrado con otros cuatro equipos, pues hemos optado por intentar sacar la mayor nota y ponernos a prueba a nosotros mismos. Estos cuatro equipos son los siguientes:

* [Decide-Full-Guadalentin-Votacion](https://github.com/egc-guadalentin/decide/wiki/M%C3%B3dulo-votaciones): implementan nuevos tipos de votaciones para el sistema Decide, como votaciones de múltiples respuestas y votaciones en las que enumerar la preferencia de las opciones. Nos hemos integrado con ellos a través de incidencias. En concreto, nos pidieron:
  * Indicar las posibles opciones para rellenar el campo de "Sexo" y "Estilo" al crear un usuario.
* [Decide-Full-Guadalentin-Postprocesado](https://github.com/egc-guadalentin/decide/wiki/M%C3%B3dulo-de-Postprocesado): se han encargado de añadir distintos tipos de recuentos de votos en el backend.
* [Decide-Full-Guadalentin-Cabina](https://github.com/egc-guadalentin/decide/wiki/M%C3%B3dulo-cabina-de-votaci%C3%B3n): crean unas vistas donde los usuarios acceden para ver las votaciones y participar en ellas. Se accede a la cabina de votación desde la página principal "home" creada por nuestro equipo. Además, hemos incluido en las vistas de Cabina el logotipo de decide (creado por nosotros), el cual, al clicarlo, te redirige a nuestra página principal. También nos hemos integrado con este grupo mediante incidencias. Concretamente, nos pidieron:
  * Añadir el logotipo a sus vistas.
  * Arreglar algunas ventanas emergentes que no eran responsive.
* [Decide-Full-Guadalentin-Visualizacion](): muestran los resultados de las votaciones realizadas. Se accede a la visualización de resultados desde la página principal "home" creada por nuestro equipo. Además, hemos añadido a sus vistas el logotipo de decide, creado por nosotros, para acceder mediante él a la página principal y agilizar la navegación.

En cuanto a la integración de los miembros del equipo, hemos estado todos en comunicación. Para hacer más ameno esta comunicación, cada equipo ha elegido a uno de ellos como coordinador, para reunirse con el resto de coordinadores de una a dos veces a la semana para facilitar la integración y estar todos al día del avance de cada equipo.

#### Herramientas usadas para la integración:
* **Slack** para la comunicación entre todos los miembros del equipo.
* **Discord** para las reuniones entre coordinadores y las reuniones de nuestro equipo.
* **Whatsapp** para comunicación más urgente o fluida entre coordinadores y entre los miembros de nuestro equipo.
* **Github** para la integración del código entre equipos.

#### Lecciones aprendidas:
* Es muy complicado integrar el trabajo de 30 personas, sobre todo cuando trabajan en grupos independientes en los que cada uno busca su propio beneficio.
* Para que un trabajo de integración funcione, todos los miembros deben cooperar y estar de acuerdo. Es importante buscar el bien común para que el resultado final sea bueno.
* Es muy importante tener claro qué va a hacer cada equipo desde el primer momento para que no se pisen las tareas.

## Descripción del sistema
En este apartado se explicará el sistema desarrollado desde un punto de vista funcional y arquitectónico. Decide-Full-Guadalentín-Usabilidad se trata de un proyecto que añade funcionalidad extra al proyecto ya existente en Django de Decide. La funcionalidad esencial de nuestro proyecto es hacer que la interfaz existente sea más accesible para los usuarios, en nuestro caso, nos hemos centrado en hacerla más accesible a usuarios con problemas de visión como el daltonismo o dificultad de visión en general.

Este proyecto está formado mayoritariamente por código HTML, Bootstrap y archivos .css, haciendo uso también de Python para la comunicación con otros subsistemas o con la base de datos.

En primer lugar se ha creado una vista de registro de usuarios para facilitar dicha actividad. En esta vista se proporciona al usuario la opción de seleccionar si tiene algún tipo de problema relacionado con el daltonismo, alojándose dicha información en la base de datos para su posterior consideración a la hora de mostrar todo el contenido de la web.

![](https://i.postimg.cc/3xKYsmcG/imagen1.png) 


Las opciones son las siguientes:
*	N. Estilo normal, para usuarios sin problemas de visión.
*	T. Estilo x, para usuarios que tengan este tipo de daltonismo.	
*	O. Modo nocturno, para usuarios que deseen usar este modo.
*	C. Modo Color Blind, para usuarios que tenga daltonismo común.


La página de registro envía los datos de igual forma que el formulario de modificación de datos cuyo funcionamiento está detallado más adelante. Los envía a través de la url que se encuentra en urls.py en el subsistema authentication. Para insertar los datos del nuevo usuario en la base de datos, primero inicializamos las variables correspondientes con los valores obtenidos del formulario con UserProfile(username=username, sex=sex, style=style, email=email). A continuación haces un user.set_password(pwd) para insertar en la base de datos la contraseña seleccionado por el usuario y luego guardamos esta información mediante user.save(). Por último, creado el token para el nuevo usuario mediante Token.object.get_or_create(user=user), de esta manera asignamos el token creado al usuario en cuestión.
Se consideró también necesaria la creación de un index dónde el usuario sea redirigido cuando inicia decide, haciendo más fácil el uso de la aplicación y el inicio de sesión en esta.
Se tuvo también en cuenta a las personas con dificultad de visión, para las que la letra por defecto de Decide pueda resultar complicada de ver. Para ello incorporamos dos botones para poder aumentar y disminuir el tamaño de la fuente al gusto del usuario. Para incorporar esta funcionalidad se utilizó código Javascript.
Estos botones llaman a una función Javascript (cada uno de ellos tiene una función propia) que accede a los campos del estilo de cada elemento de texto de la vista en la que se encuentre el usuario en ese momento y los modifica aumentando o disminuye el valor actual según desee el usuario. Se estableció un máximo y un mínimo fijo, evitando así que la vista en cuestión perdiese su forma, ya que el aumento del tamaño de fuente ocasionaba el desorden de los elementos.


![](https://i.postimg.cc/zBDh3yvH/imagen2.png) 


Ambas funciones tienen el mismo funcionamiento. El aumento o disminución será de 0.04 cada vez que el usuario haga click. Para cada elemento de texto de la página se crea un array que contiene todos los elementos con dicha etiqueta (en el primer bucle for se trabaja con la etiqueta HTML body) mediante un bucle for. Dentro del bucle se aumenta cada elemento de la página que contenga dicha etiqueta modificando el atributo style.fontSize de dicho elemento, que afecta al tamaño de la fuente.


![](https://i.postimg.cc/L8dZLChp/imagen3.png)


Tanto la función de aumento como la de disminución llaman a otras dos funciones Javascript. Dichas funciones hacen lo siguiente: comprueban si se ha alcanzado el máximo que se ha establecido para el atributo “font-size” de la etiqueta <body>, que es la métrica que hemos seleccionado; si el font-size de <body> ha alcanzado dicho máximo o mínimo, la función coloca la propiedad disabled=disabled en el elemento HTML <button> correspondiente, de lo contrario, si no se ha alcanzado dicho máximo elimina dicha propiedad del elemento mencionado; en el caso de que no exista esa propiedad, este último paso no tiene ningún efecto sobre el elemento. Deshabilitando el botón impedimos que el usuario modifique la letra haciéndola demasiado pequeña o demasiado grade.
Se ha incorporado también una guía para el uso de asistentes de voz recomendados. En todas las vistas se ha incorporado un botón para dicha función. El botón mencionado lleva a una nueva vista dónde el usuario podrá encontrar una guía detallada de instalación y uso de varios asistentes de voz recomendados para nuestra página.


![](https://i.postimg.cc/YCfjgtJ6/imagen4.png)


El botón declarado mediante Bootstrap redirige de forma directa mediante el atributo onclick y href a la vista “helpvoiceassistant”.


![](https://i.postimg.cc/tC65Vmp3/imagen5.png)


Dicha vista, además de contener texto plano explicativo e imágenes como guía de instalación de un asistente proporcionan links directos de instalación mediante el atributo href para instalar los asistentes recomendados.
En cuanto a la nueva página de inicio creada, se ha incorporado un pop up de login, ya que atendiendo a la parte de diseño que también engloba este subsistema se creía que era más estético.


![](https://i.postimg.cc/cJxM2xYh/imagen6.png)


Utilizando Bootstrap se ha creado el formulario que muestra el botón login una vez que el usuario hace click en él. Una vez el usuario envía el formulario, username y password se envían a la vista “/login", la cual creará una sesión con los datos requeridos por cabina para la identificación de los usuarios y una cookie para descargar información del usuario en el índice de manera dinámica con Vue a través de las API.


![](https://i.postimg.cc/d3KP0zmg/Login.jpg)


La vista login en Python toma los datos del formulario haciendo uso de request.data.get y comprueba que corresponden a los datos de un usuario en la base de datos. Si no lo es, redirige a la página de inicio con el parámetro GET 'failedlogin', que muestra una notificación de inicio de sesión fallido. En caso de ser correcto, inicializa las variables de sesión requeridas por el módulo de cabina para funcionar y crea una cookie para que Vue pueda realizar las llamadas que requiera a la API.

Para cerrar sesión, el usuario solo deberá de pulsar sobre Logout, llevándole a la vista '/logout'. Básicamente limpia todas las variables de sesión creadas y la cookie con el token de nuestro usuario.

![](https://i.postimg.cc/dtpRTwT7/Logout.jpg)

Como es difícil hacer que una cookie y una sesión solo existan a la misma vez, para que no se produzcan discordancias entre el índice de Decide y el módulo de cabina, se ha creado la función check_session en el módulo de decide. Todas las vistas de dicho módulo llaman a esa función y, si encuentra que una sesión existe pero no lo hace una cookie o viceversa, fuerza al usuario a cerrar sesión redirigiéndolo a la vista de logout.

![](https://i.postimg.cc/tCZWbwm9/Ultima.jpg)

Una vez que el usuario se ha logueado, se muestra la página principal de Decide. En la barra superior, se ha incorporado un selector que permite cambiar el modo de vista entre los estilos disponibles.


![](https://i.postimg.cc/mgbH2dD2/imagen10.png)


El desplegable declarado mediante Bootstrap muestra todos los estilos disponibles en Decide recorriéndolos mediante el for indicado en la imagen y mostrando cada uno de ellos. Mediante la propiedad :active se muestra cuál es el que el usuario tiene ahora mismo asignado. Si el usuario selecciona un nuevo estilo, mediante la propiedad v-on:click:onChangeStyle, el desplegable llama a la función onChangeStyle que asignará el nuevo estilo seleccionado al usuario en cuestión.


![](https://i.postimg.cc/zXkyMnjm/imagen11.png)


La función a la que se le pasa como parámetro el nuevo estilo seleccionado por el usuario en el desplegable envía dicha información junto al token del usuario almacenado en la variable de sesión a la url indicada en el método postData.
En el fichero urls.py del subsistema authentication, se encuentra la url dónde se ha enviado la información anterior. Dicha url tiene asignada la función ChangeStyleView que se encuentra en views.py del mismo subsistema.


![](https://i.postimg.cc/T10TkcXC/imagen12.png)


En primer lugar se valida tanto el token como el estilo seleccionado. De esta forma utilizando Python y JSON comprobamos que el estilo seleccionado pertenece a los disponibles en Decide y que el usuario está registrado en la plataforma como votante. A continuación, obtenemos mediante Python el usuario almacenado en la base de datos correspondiente al id obtenido mediante el token que se ha enviado en el postData anterior (UserProfile.objects.get(pk=user_id)) y accedemos a la propiedad style del usuario y la modificamos, asignando de esta forma el nuevo estilo seleccionado por el usuario en el desplegable y actualizamos de nuevo utilizando Python la propiedad en la base de datos mediante u.save(update_fields=[‘style’]).
Además, no solo hemos querido hacer una aplicación más accesible para los votantes de la propia plataforma sino también para aquellos administradores que puedan hacer uso de la misma y no sepan con exactitud a que se refiere cada módulo de la aplicación decide. Hemos tenido esto muy presente a lo largo del desarrollo de nuestros estudios y es por ello que decidimos implementar en la vista de administración un pop up o también conocido como ventana emergente que hace referencia a un elemento a modo de publicidad con un objetivo principal el cual es aportar información extra en esa vista.


![](https://i.postimg.cc/RZpfqc2r/imagen13.png)

Para realizar el pop up hemos hecho uso de etiquetas HTML donde se especifica el contenido que tendrá y además también hemos hecho uso de JavaScript que reaccionará a los eventos producidos. 

![](https://i.postimg.cc/3NZ0hp2c/imagen14.png)

Hemos creado dos funciones, una con la que mostrar el contenido, es decir la ventana en sí con el contenido y otra que reacciona al darle al simbolo de cerrar para retirar de la vista, la ventana emergente.
Con document.getElementById() recogemos una referencia a ese elemento por su id. Si existe el elemento cuyo id es btn-abrir-popup, y por tanto es distinto a null significa que se ha pulsado el botón de la ventana emergente. Con la etiqueta HTML <div class=”overlay”> pretendemos mostrar un fondo con el que provocar una sensación óptica donde el único elemento que debe destacar es el pop up en el centro de la vista por ello oscurecemos dicho overlay con css. 
Cuando se produce el evento de pulsa el botón automáticamente se añade el atributo active en las etiquetas HTML que se corresponden con overlay y popup haciendo así que se visualice tanto el fondo de la vista como la ventana emergente en sí. Cuando se le da al boton de elliminar que tiene un simbolo de una x, se hace el mismo proceso pero inversamente, eliminando de la clase “activate” para que desaparezca de la vista inicial.

En este [enlace](https://github.com/falconmasters/codigo-base-tutorial-popup-animado) podrá ver el repositorio del que hemos obtenido la información necesaria para adaptarlo a nuestro proyecto.

Por otro lado, no solo hemos pensado en aquellas personas que tienen dificultades visuales, modificando los colores de la web, sino que también hemos contemplado la idea de implementar traducciones en el proyecto. Para ello hemos utilizado JSON, JavaScript y hemos importado los recursos necesarios de jQuery. 

![](https://i.postimg.cc/nrTrgxJ8/imagen15.png)

Ambos botones tienen como clase “translate” y en el script JavaScript podemos ver que cuando uno de los dos es accionado se podrece a guardar en la variable lang el id del botón que se ha pultando para saber si es ingles o español. Después se van obteniendo todos los elementos que tienen “lang” como clase y se cambiará su contenido según el id asociado en el fichero JSON.

![](https://i.postimg.cc/DyHnZ05j/imagen16.png)

En este [enlace](https://github.com/Orick08/Multilenguaje-JSON) podrá ver el repositorio del que hemos obtenido la información necesaria para realizar esta funcionalidad en nuestro proyecto.

## Visión global del proceso de desarrollo
Cuando se trabaja en equipo es importante seguir un proceso de desarrollo claro e idéntico para la realización de todos los cambios en el proyecto. Seguir cada miembro un proceso distinto, puede conseguir que el proyecto no finalice o que no se consiga con la calidad esperada. Para ello, en nuestro subsistema hemos realizado siempre una serie de pasos para conseguir disminuir lo máximo posible el número de conflictos cuando se realiza un nuevo cambio.

En este punto trataremos todo el proceso de desarrollo con detalle, explicando todos los pasos realizados desde que se plantea un cambio hasta que se pone realmente en producción. Esta política ha sido seguida en todo momento por el equipo, para mejorar la comunicación de este, promoviendo que los cambios que se vayan a realizar sean aprobados por todos los miembros del equipo. De esta forma, si algún miembro del equipo no considera uno de los cambios planteados viable para el proyecto puede dar su opinión y su pensamiento sobre modificaciones para este cambio.

Estos pasos se describen en el gráfico siguiente, lo cual se explicará después cada paso del gráfico detalladamente, con las herramientas que se utilizan, cómo se realiza y de qué manera cada punto del gráfico:

![](https://i.postimg.cc/sx8hMQxK/egc-1.png)

En el gráfico aparece cada uno de los bloques/pasos numerados, para explicarlos a continuación. Los pasos a seguir que aparecen en el gráfico son los siguientes:
<ol>
<li><strong>Cambio:</strong> Identificamos el cambio que queremos realizar en el sistema.</li>
<li><strong>Comentar el cambio a los miembros del equipo:</strong> Comunicamos al grupo, ya sea convocando una reunión en caso de ser muy importante, o mensajería para cambios más leves. Este cambio se comentará con el grupo para que todos los integrantes aporten el visto bueno en un principio al cambio.</li>
<li><strong>Realizar un estudio sobre el cambio:</strong> Se estudia si el cambio es viable o no y si de verdad lo requiere el producto, y se determina su respuesta.</li>
<li><strong>No se hace el cambio:</strong> Tras realizar el estudio sobre el cambio, se determina que el cambio no es viable para el sistema, por lo que no se admite y acabaría la acción de cambio.</li>
<li><strong>Comentar al equipo cómo se implementará el cambio:</strong> Se comenta el estudio realizado sobre el cambio con el equipo, de esta forma los integrantes podrán aportar nuevas ideas y su opinión sobre cómo se va a implementar el cambio.</li>
<li><strong>Dividir el cambio en tareas:</strong> Se crean las diversas tareas que se requieren para alcanzar la solución del cambio, y se llevan a cabo.</li>
<li><strong>Tarea n:</strong> Se definen las “n” tareas requeridas para llegar a la solución del cambio o añadido. Estas tareas se definen en el tablero de GitHub, donde se administrarán y se llevará en todo momento un control de sí estas tareas han sido finalizadas o no. Cada una de estas tareas será asignada a un miembro del equipo para que este se encargue de la siguiente acción (Proceso de realización de una tarea).</li>
<li><strong>Proceso de realización de una tarea:</strong> En el gráfico aparece un paso, cuyo nombre es proceso de realización de una tarea. Para ello se ha creado un nuevo gráfico para explicarlo en profundidad. 

![](https://i.postimg.cc/DfYsjD6s/egc-2-1.png)
<ol>
<li><strong>Crear rama para la tarea:</strong> Se crea una rama a través de la web de GitHub en nuestro repositorio(también se podría crear desde la ventana de comandos), con el nombre de “usabilidad-xxx” (usabilidad ya que ese es el grupo en el que estamos) donde “xxx” representa el id de la tarea escogida en el sprint backlog. Esta rama debe de salir de nuestra rama “usabilidad-dev”.</li>
<li><strong>Descargar la rama:</strong> Clonamos la rama en local para trabajar con ella. Trabajaremos con ella por medio del entorno de desarrollo “Visual Studio Code”, el cual nos proporciona todo lo necesario para hacer las tareas del equipo.</li>
<li><strong>Subir la tarea al repositorio:</strong> Una vez realizados todos los cambios pertinentes, realizamos un commit con los cambios realizados y su mensaje debe de ser “usabilidad-xxx” de cabecera y de cuerpo debe de ser un breve resumen de los cambios que hemos realizado. Una vez realizado el commit, hacemos un push para subir los cambios al repositorio.</li>
<li><strong>Subir los cambios a la rama develop:</strong> Una vez hayamos subido todos los cambios a nuestra rama, deberemos hacer “merge” con la rama principal develop de “usabilidad” (“usabilidad-dev”). En el caso de que estemos trabajando en tareas muy independientes probablemente no de errores de conflicto al hacer el merge, pero en cuyo caso de que nos de conflictos al realizar esta acción, deberemos solucionarlos a mano, ya sea en la interfaz de GitHub o desde la ventana de comandos.</li>
</ol>
</li>
<li><strong>Comprobar que el cambio es correcto:</strong> Comprobamos que el cambio que hemos realizado, es decir, el conjunto de todas las tareas, proporciona lo que queríamos y sin errores. Si este tiene errores, habrá que tomar acciones para arreglar esos errores antes de finalizar el cambio.</li>
<li><strong>Tarea hotfix:</strong> Al comprobar el cambio, puede ser que este contenga errores, por lo cual debamos hacer modificaciones para arreglarlos. Para realizar estos cambios, se creará una nueva tarea (tarea hotfix) para arreglar los errores. La nueva rama para esta tarea, tendrá el nombre “usabilidad-hxxx”, donde xxx representa el id de la tarea escogida en el sprint backlog. Se seguirá el proceso de realización de una tarea (punto 8).</li>
<li><strong>Cambio listo para subir a rama develop general:</strong> Una vez hemos comprobado que el cambio se ha hecho de forma correcta y que este no contiene errores, el cambio estará listo para ser subido a la rama “develop”, es decir, a la rama de desarrollo donde se subirán todos los cambios realizados por todos los grupos. Pero para añadir estos cambios a la rama develop general se han marcado distintas fechas acordadas por todos los equipos, donde se subirán todos los cambios completos y sin errores realizados hasta el momento.</li>
</ol>

<strong>Ejemplo de cambio en nuestro proyecto</strong><br>
Queremos realizar un cambio en la vista principal para que el formulario de login salga al pinchar sobre un botón a modo de ventana emergente.

Primero comentamos el cambio a realizar a nuestro equipo para que lo validen y poder llevarlo a cabo. Una vez hablado y estudiado de que el cambio es viable, se estudiará el cómo se va a llevar a cabo dicho cambio. Una vez estudiado, si es necesario, se dividen el cambio en tareas (por ejemplo, una tarea para hacer la ventana emergente y otra para retocar el estilo de esta). Cada una de estas tareas se asigna a un miembro del equipo, que se encargará de realizar todos los cambios necesarios.

Para cada una de estas tareas se seguirá el proceso de realización de una tarea. Imaginemos que la tarea para hacer la ventana emergente tiene la id 150 y la tarea de retocar el estilo de esta, la id 151, pues creamos una rama para cada una de estas, denominadas “usabilidad-150” y “usabilidad-151”, respectivamente. Descargamos el repositorio a través de la línea de comandos, con el comando git clone “enlace del repositorio” y nos desplazamos a la rama en cuestión, con git checkout “usabilidad-150” y “usabilidad-151”. Realizamos los cambios necesarios para completar cada una de las tareas y subimos las modificaciones realizadas a la rama en concreto.

Una vez subidos estos cambios, para cada una de las tareas se realiza un merge con cada rama a nuestra rama develop (usabilidad-dev). Entonces, uno o varios miembros del equipo descargan en local la rama “usabilidad-dev” para probar que los cambios y las tareas realizadas funcionan como se esperaba, sin errores.

Imaginemos que al comprobar que todo funciona, se produce un error y se comprueba que no funciona el formulario de login. Un miembro del equipo creará una tarea nueva para arreglar el error y este crea la rama “usabilidad-h150”, ya que va a arreglar un error producido en la tarea con id 150. Una vez corregido el error se vuelve a subir al repositorio para volver a pasar los cambios a la rama “usabilidad-dev” y se vuelve a comprobar que todo funciona bien.

Comprobamos que todo funciona bien, por lo que el cambio estaría listo y ya puede subirse próximamente a la rama develop que une el trabajo de todos los grupos o subsistemas.

**Herramientas utilizadas para estos procesos:**
* **GitHub:** Esta herramienta nos proporciona la posibilidad de tener un repositorio de código en la web. De esta forma, todos los miembros del equipo pueden crear “ramas” a partir de este código para trabajar cada uno en local en una tarea diferente, aumentando así la productividad y disminuyendo el tiempo de realización del proyecto. Además a través de esta plataforma podemos crear tableros, donde se especifican cada una de las tareas realizadas para cada cambio durante el proyecto.
* **Visual Studio Code:** Es un entorno de desarrollo muy cómodo ya que tienes diversas formas de configurarlo a tu gusto y es muy versátil y útil. Lo utilizamos para realizar todas las tareas que se han identificado en el tablero de GitHub. Así que, para cada cambio se identifican una serie de tareas, para la cual se crean una serie de rama y estas se tratan con este entorno de desarrollo.

## Entorno de desarrollo

Podemos distinguir entre dos tipos de entornos de desarrollo usados por los miembros del equipo. Algunos miembros han optado por una instalación de Ubuntu directamente en el disco duro, mientras otros miembros han usado Ubuntu desde una máquina virtual. En este último caso, la mayoria de los miembros del equipo han trabajado solamente desde la máquina virtual. Sin embargo, otros miembros han conectado el Ubunto de la máquina virtual con el sistema operativo original de su ordenador (Windows) para poder editar los archivos desde Windows y desplegar también ahí la plataforma.
A continuación se detallan ambos entornos de desarrollo:

### Instalación de Ubuntu

#### Herramientas usadas para este entorno de desarrollo:
* [Iso de Ubuntu 20.04](https://ubuntu.com/download/desktop)
* [Visual Studio Code](https://code.visualstudio.com/download)
* [Sistema Decide](https://github.com/EGCETSII/decide)

#### Pasos a seguir:
1. Preparar una partición en nuestro disco duro para la instalación de un nuevo sistema operativo.
2. Descargar el ISO de Ubuntu (versión 20.04 o superior).
3. Instalar Ubuntu en la parición preparada del disco duro, a través de un CD o un USB.
4. Descargar todas las actualizaciones a través de la terminal para evitar conflictos (sudo apt get update, sudo apt get upgrade).
5. Descargar e instalar Visual Studio Code.
6. Descargar la rama en la que queramos trabajar de nuestro fork de Decide.

### Ubuntu en Máquina Virtual

#### Herramientas usadas para este entorno de desarrollo:
* [Virtual Box 6.0](https://www.virtualbox.org/wiki/Downloads)
* [Iso de Ubuntu 20.04](https://ubuntu.com/download/desktop)
* [Visual Studio Code](https://code.visualstudio.com/download)
* [Sistema Decide](https://github.com/EGCETSII/decide)

#### Pasos a seguir:
1. Descargar e instalar Virtual Box (versión 6.0 o superior).
2. Descargar el ISO de Ubuntu (versión 20.04 o superior).
3. Crear una nueva máquina virtual en Virtual Box con el ISO de Ubuntu descargado anteriormente (Máquina -> Agregar -> Seleccionar el ISO).
4. Descargar todas las actualizaciones a través de la terminal para evitar conflictos (sudo apt get update, sudo apt get upgrade).
5. Crear un entorno virtual usando en la terminal "python3 -m venv".
6. Descargar e instalar Visual Studio Code.
7. Descargar la rama en la que queramos trabajar de nuestro fork de Decide.

### Ubuntu en Máquina Virtual con Putty

#### Herramientas usadas para este entorno de desarrollo:
* [Virtual Box 6.0](https://www.virtualbox.org/wiki/Downloads)
* [Iso de Ubuntu 20.04](https://ubuntu.com/download/desktop)
* [Visual Studio Code](https://code.visualstudio.com/download)
* [Sistema Decide](https://github.com/EGCETSII/decide)
* [PuTTY](https://www.putty.org/)

#### Pasos a seguir:
1. Descargar e instalar Virtual Box (versión 6.0 o superior).
2. Descargar el ISO de Ubuntu (versión 20.04 o superior).
3. Crear una nueva máquina virtual en Virtual Box con el ISO de Ubuntu descargado anteriormente.
4. Descargar e instalar PuTTY como cliente SSH para conectar Windows con el Ubuntu de nuestra máquina virtual.
5. Abrir la configuración de puertos de la máquina virtual.
6. Para PuTTY (SSH) se escribe 22 en el puerto de la máquina virtual y 2223 en el anfitrión (Windows). Para el despliegue, se escribe 8000 en el puerto de la máquina virtual y del anfitrión.
7. Abrir la configuración de PuTTY.
8. Indicar en host: localhost Port: 2223.
9. Introducir los datos pedidos del usuario.
10. Abrir Ubuntu en la máquina virtual.
11. Descargar todas las actualizaciones a través de la terminal para evitar conflictos (sudo apt get update, sudo apt get upgrade).
12. Crear un entorno virtual usando en la terminal "python3 -m venv".
13. Descargar e instalar Visual Studio Code.
14. Descargar la rama en la que queramos trabajar de nuestro fork de Decide.

### Arrancar el proyecto
Sea cual sea la instalación realizada, para trabajar con nuestro proyecto decide hay que seguir los siguientes pasos para arrancarlo:
1. Abrir la terminal.
2. Seleccionar nuestro entorno virtual con "source/bin/activate.
3. Acceder a la carpeta en la que queremos clonar el repositorio con "cd source".
4. Clonar el repositorio con "git clone --single-branch --branch NOMBREDELBRANCH ENLACE DEL REPOSITORIO".
5. Añadir el archivo local_settings.py a la carpeta del proyecto.
6. Instalar los requisitos con "pip install -r requirements.txt".
7. Crear un usuario para la base de datos con "sudo su -postgres" + "psql -c "create user NAME with password 'PASSWORD'"".
8. Crear la base de datos con dentro del postgres con "psql -c "create database DATABASE owner NAME"".
9. Salir del postgres con "exit".
10. Migrar la base de datos con "./manage.py migrate" (si da problemas, probar antes "./manage.py makemigrations --merge" + "./manage.py makemigrations" + "./manage.py migrate".
11. Crear un superuser con "./manage.py createsuperuser", rellenando los campos que nos pide.
12. Ejecutar con "./manage.py runserver".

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
### Plantilla de incidencia

#### Título: 

Soporte a [nombre de funcionalidad] (subsistema origen -> subsistema destino)

#### Cuerpo: 

**Descripción del problema**

Ejemplo: Al implementar la funcionalidad [nombre de la funcionalidad], nos hemos dado cuenta de la necesidad de x cosas de este subsistema.
Ejemplo: Al solicitar la visualización de los resultados de una votación de orden de preferencia, los resultados obtenidos no son los esperados debido a y cosas.

**Especificación del problema (opcional, siempre que se pueda visualizar un error)**

Ejemplo: Enumeración de los pasos a seguir para comprender el problema propuesto.
1. Creas una votación de múltiple opción.
2. Realizas varios votos.
3. Ejecutas el recuento de la votación.
4. Visualizas los resultados y todos son cero.

**Necesidades del subsistema**

Ejemplo: Se espera recibir una fecha de fin de la votación, para realizar un filtrado por ese atributo y mostrar a los usuarios las votaciones dentro de un rango.

**Propuestas de mejora**

Ejemplo: Tras analizar las alternativas, creemos que es necesario añadir un atributo de fecha de fin de la votación y que sea obligatorio al crearla.

#### Asignado a:

Todas las incidencias se le asignarán al coordinador del subsistema destino.

#### Etiquetas:

Será necesario añadir una etiqueta de prioridad (alta, media o baja), otra de estado (abierta o cerrada) y por último una de tipo (documentación, incremento funcional, resolución de errores o informativa).

## Gestión del código fuente
### Usage Model: Gestión de ramas, guía para hacer commit y restricciones
El proceso que seguiremos para la gestión de las ramas será **[GitFlow](https://www.atlassian.com/es/git/tutorials/comparing-workflows/gitflow-workflow)** adaptado a las particularidades del proyecto. Contaremos con cinco tipos de ramas, la rama **master**, la rama **develop**, las ramas de funcionalidad (**feature**), las ramas de parches (**hotfix**) y las ramas de versionado (**release**). A nivel de proyecto se comparte la gestión de las ramas **master** y **develop**, mientras que la gestión del resto de ramas será específica de nuestro módulo (**usabilidad**):
* La rama **[master](https://github.com/egc-guadalentin/decide/tree/master)** contendrá las versiones estables del proyecto. Todo commit que hagamos a esta rama debe ser estable y estar listo para su despliegue y puesta en producción. Únicamente se subirán cambios a esta rama en los dos siguientes casos: En el lanzamiento de una nueva versión, en cuyo caso el commit realizado será resultado de la incorporación a **master** de la correspondiente rama **release**, o en caso de aplicar un parche que solucione una incidencia de producción, donde el commit resultará de la incorporación de una rama **hotfix**. Los commits a master solo los podrán hacer los coordinadores de los grupos, y tendrán que ser revisados por el resto de coordinadores para conseguir una aprobación unánime. De master se sacarán la rama **develop** común, y cuando se del caso, las **hotfix**.
* En cuanto a la rama **[develop](https://github.com/egc-guadalentin/decide/tree/develop)**, habrá una común a todo el proyecto, y una para cada uno de los módulos, que se nombrarán como **[nombredelmódulo-dev](https://github.com/egc-guadalentin/decide/tree/usabilidad-dev)** y se crearán a parir de la **develop** común. En esta rama estará el código en desarrollo de la siguiente versión del proyecto. En ellas se incluirán cada una de las nuevas características que se vayan desarrollando para la siguiente versión del proyecto. 
Cada grupo subirá sus funcionalidades acabadas a la rama **develop** de su grupo y posteriormente se incorporará el código a la **develop** común a todo el proyecto. **Quedará terminantemente prohibido subir a develop funcionalidades que no estén completamente terminadas, es decir, que se haya terminado todo lo especificado en la tarea, que se haya probado, que cuente con los respectivos test unitarios y que haya sido revisada por el coordinador.** A la **develop** de cada grupo se subirán cambios cuando una funcionalidad esté completamente terminada y con test unitarios que prueben su funcionamiento. Cada coordinador se encargará de gestionar la rama **develop** de su grupo, y se deberá supervisar los commits que se realicen a la misma. Preferiblemente será él mismo el que incorpore las ramas de funcionalidad de los desarrolladores de su grupo a su rama **develop** pero esta tarea podrá ser realizada por otro miembro del grupo siempre que el coordinador dé el visto bueno y se encargue posteriormente de revisar el trabajo realizado.
<br><p align="center">![Pull request a develop](https://i.imgur.com/VOjhReU.jpg)</p>
A la rama **develop** común solo harán commits los coordinadores, y será para incorporar los cambios desde la rama **develop** de su grupo, para aplicar un parche (**hotfix**) o para incorporar los cambios de una rama de lanzamiento (**release**). Los cambios subidos a esta **develop** tendrán que ser revisados por al menos otro coordinador a parte del que suba el cambio.
* Las ramas **feature** se crearán a partir de las ramas **develop** de cada grupo y se nombrarán como **[nombredelmodulo-#issueasociada](https://github.com/egc-guadalentin/decide/tree/usabilidad-88)**, cuando sea para una funcionalidad nueva cuyo desarrollo haya sido planificado por el módulo sobre el que se va a desarrollar, o como **[nombredelmodulo-moduloquesolicitaelcambio-#issueasociada](https://github.com/egc-guadalentin/decide/tree/postprocesado-visualizacion-%23146)**, cuando es para una tarea que resulta de una solicitud de cambio realizada por otro módulo. Estas ramas serán usadas por los desarrolladores para subir el código en progreso de su funcionalidad. En ellas podrán hacer commit cualquiera de los integrantes del equipo. Se debe hacer commit del progreso de la funcionalidad con la mayor frecuencia posible para evitar posibles pérdidas y asegurar que cualquier integrante del equipo tenga accesible la versión más actualizada del código de los compañeros en caso de necesitarlo. Todos los commits que se realicen a las ramas **feature** seguirán el siguiente **[formato](https://github.com/egc-guadalentin/decide/tree/postprocesado-visualizacion-%23146)**: **nombredelmodulo - #issueasociada - Descripción del commit**. <br> <p align="center">![Commit](https://i.imgur.com/QlOn5CB.jpg)</p>
* Las ramas **hotfix** se crearán a partir de **master** y se nombrarán como **nombredelmodulo-hotfix-#issueasociada-identificadordeversion**. Estas ramas se crean cuando se necesita corregir un error urgentemente en una versión de producción. Una vez arreglado el error, se incorporan los cambios en las ramas **master** y **develop** tanto común como particular. Además, habrá que aumentar el número de la versión de **master**. Los commits hechos a estas ramas seguirán el siguiente formato: **postprocesado - hotfix #issueasociada - Descripción del parche**. Se permitirá subir cambios a estas ramas a los desarrolladores que pertenezcan al módulo donde se ha producido el error a corregir. Estos parches tendrán que ser revisados por el coordinador del grupo, y posteriormente, por el resto de coordinadores, para asegurar que el error ha sido corregido y probado antes de incorporarlo a producción.
* Las ramas de **release** se crearán partir de la rama **develop** común y se nombrarán como **release-identificadordeversion**. Estas ramas llevan el código de la versión que se va a liberar próximamente, sobre ellas se preparará todo el código y se terminarán de pulir los errores y funcionalidades de cara a la puesta en producción. Cualquier desarrollador puede añadir cambios a estas ramas, pero estos cambios tendrán que ser supervisados el coordinador de su respectivo módulo el cual se responsabilizará de que el cambio esté probado y sea funcional y estable. Los commits a estas ramas seguirán el siguiente formato para el caso de nuestro grupo: **nombredelmodulo - release #issueasociada - Descripción del commit**. Una vez finalizada la rama, esta se debe incluir tanto en la rama **develop** tanto común como particular del módulo y en la rama **master**. La incorporación de esta rama sobre las anteriormente mencionadas tendrá que estar supervisada por los coordinadores de todos los grupos.

### Solicitud de merge y resolución de conflictos
El procedimiento que se seguirá para cuando se pretenda hacer una incorporación de una rama a otra de las que necesitan la confirmación de los coordinadores de los módulos (**master** o **develop**) será el siguiente:
* Para el caso en el que es un desarrollador el que quiere incorporar su rama a una rama supervisada, primero deberá hacer el commit y subir todos los cambios a su rama cumpliendo con los requisitos y formatos anteriormente definidos. Posteriormente, deberá realizar una pull request para la incorporación de estos cambios a la rama supervisada. Finalmente, el coordinador revisará los cambios, dará el visto bueno y realizará la incorporación a la rama. La resolución de los conflictos que puedan darse durante el merge la realizarán en conjunto el coordinador y el desarrollador encargado del cambio, ya que el coordinador podría no conocer a fondo la nueva funcionalidad y cometer algún error durante la incorporación por falta de información.
<br><p align="center">![Pull request](https://i.imgur.com/iqpTY9x.jpg)</p>
* Para el caso en el que un coordinador quiera subir las funcionalidades de su grupo a la rama **develop** común, deberá preparar todos los cambios en la rama **develop** de su módulo y asegurarse de que no hay errores, luego tendrá que solicitar una pull request a la rama **develop** común, y por último, otro coordinador revisará los cambios y dará el visto bueno para que, posteriormente, el que ha solicitado la incorporación o él mismo incorporen los cambios. La resolución de conflictos la realizará el coordinador que ha solicitado el cambio y tendrá que ser revisada por otro coordinador, o, en el caso de que sea el coordinador que revisó el cambio el que vaya a realizar el merge, la resolución la hará él mismo junto al que solicitó la incorporación.
<br><p align="center">![Pull request a develop](https://i.imgur.com/Swl9ueA.jpg)</p>
* Para el caso en el que se quiera realizar un lanzamiento en **master**, todos los coordinadores deben revisar los cambios que han hecho en su módulo en la rama **develop** y asegurarse de que todo está en orden. Una vez hecho esto, uno de los coordinadores realizará una pull request, y todos ellos tendrán que revisar los cambios del resto de módulos y comprobar su correcto funcionamiento. Cuando todos los coordinadores estén de acuerdo, se pasará a incorporar todos los cambios en la rama **master**. En caso de que la incorporación venga de una rama **hotfix** el encargado de hacer la pull request será el coordinador del módulo sobre el cual se aplica el parche. La resolución de los conflictos deberá realizarse en conjunto con todos los coordinadores.

### Herramientas de gestión de repositorio
#### Github
La tecnología de gestión de repositorios que se usará para el seguimiento y control del código será **[Git](https://git-scm.com/)**, y el repositorio se alojará en **[GitHub](https://github.com/)** **([Decide Guadalentin](https://github.com/egc-guadalentin/decide))**. Este repositorio contendrá el proyecto sobre el que trabajaremos todos los grupos. <br>
#### Cliente de Git
Por último, se ha establecido como recomendación, aunque no como obligación el uso de **[GitKraken](https://www.gitkraken.com/)** como cliente para Git. Aunque, como se ha comentado, no es obligatorio, se intentará que la mayor parte de los desarrolladores lo usen, ya que brinda una gran accesibilidad de cara al uso de Git, la gestión de ramas y la resolución de conflictos, lo que facilita el seguimiento de los procesos de gestión de código definidos a personas que no están familiarizadas con esta herramienta de gestión de repositorios o con el uso de procesos como GitFlow, aparte de hacer más fácil el prestar soporte entre los miembros del grupo al trabajar todos con el mismo cliente y tener, por tanto, que lidiar con los mismos posibles problemas.
<br><p align="center">![GitKraken](https://i.imgur.com/CMl7yB1.jpg)</p>

Si no se desea hacer uso de ningún cliente también puede usarse la **[consola](https://codigofacilito.com/articulos/commits-administrar-tu-repositorio)** de Git.

## Gestión de la construcción e integración contínua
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

### Indicadores de calidad:
* Los indicadores de calidad de los builds utilizados.
* **Cobertura**: Porcentaje de líneas de código cubiertas por los test realizados
* **Código no usado**: Líneas de código que se han implementado pero que no se usan ni se llaman en ningún sitio
* **Complejidad**: Porcentaje de archivos con complejidad ciclomática. Codacy calcula esta complejidad analizando los bucles y el coste computacional del código
* **Duplicación**: Porcentaje de archivos duplicados en el código: archivos que tienen la misma funcionalidad y es innecesario mantener ambos.
* **Seguridad**: Total de archivos con posible código no seguro, por ejemplo: contraseñas fáciles de adivinar, código generado pseudoaleatoriamente que puede dar problema al codificar, etc
* **Code Style**: Declaraciones de código que varían de la forma estándar
* **Issue**: Cambios como problemas, mejoras o fallos que se detectan al analizar el código y se deben solucionar. Codacy cuenta los issues añadidos a cada commit y los que ya existian y se han resuelto.


## Gestión de liberaciones, despliegue y entregas
En este apartado se explicarán los procesos, técnicas y herramientas para la gestión de las liberaciones, despliegue y entregas del proyecto decide-full-guadalentín-visualización.
Para la gestión de liberaciones, despliegue y entregas hemos decidido coordinarnos la organización Full-Guadalentín completa y realizar un único despliegue de la aplicación en producción. El despliegue del sistema se hará de forma automática cuando en la rama `Master` del repositorio se detecte algún cambio. Para ello, haremos uso de herramientas de automatización de builds como Travis.

### Proceso definido para las liberaciones 

Las liberaciones son iteraciones de software implementables que se empaquetan y distribuyen con el objetivo de que la utilicen otras personas. 
Estas liberaciones se basan en los [tags](https://docs.github.com/en/github/administering-a-repository/viewing-your-repositorys-releases-and-tags) de Git, que señalan un punto específico en el historial del repositorio. A partir de un tag, se crea una nueva liberación.

![GIT BRANCH](https://i.ibb.co/Hd6jr05/git-branch.jpg)

Una liberación siempre vendrá de la rama `master `del proyecto. El desarrollo de cada modulo se da lugar en ramas diferentes, que se integran posteriormente para unificar todos los cambios, mejoras y solución de errores. Para que un cambio importante o solución de error que se realice en una rama externa llegue a la rama `master`, se tiene que realizar un mergeo de esa rama con master.

Se puede acceder al histórico de tags y liberaciones de nuestro repositorio a través del siguiente [enlace](https://github.com/egc-guadalentin/decide/releases).

Estas liberaciones se contienen en un entorno integración continúa. Con herramientas como [Travis CI](https://travis-ci.org/) se detectarán cambios en la rama `master `y desplegará el sistema en Heroku el cual se encargará de mantener el proyecto disponible para todo el mundo.

### Licencia de software

El proyecto decide-full-guadalentín-visualización hereda su licencia del proyecto [EGCETSII/decide](https://github.com/EGCETSII/decide), ya que es un fork del mismo. Este protecto usa la licencia [AGPL-3.0 License](https://github.com/EGCETSII/decide/blob/master/LICENSE). Esto implica que cualquier proyecto que use código de este debe poner a disposición el código fuente completo bajo esta misma licencia.
De esta forma, la licencia que usa decide-full-guadalentín-visualización también es _GNU Affero General Public License v3.0_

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
Para el despliegue en la nube, hemos usado la herramienta [Heroku](https://devcenter.heroku.com/articles/heroku-cli#download-and-install), ya que es una plataforma como servicio (PaaS) que nos permite desplegar facilmente. La herramienta nos permite desplegar la aplicación desde cualquier rama de Git. En nuestro caso, se ha hecho un despliegue de la rama de visualización para probar el funcionamiento antes de hacer el despliegue de la rama `main`. Gracias a la integración con [GIT](https://devcenter.heroku.com/articles/git) es fácil desplegar los cambios realizados en decide.
Las liberaciones que se envían a Heroku deben haber pasado todos los test de [Travis](https://docs.travis-ci.com/user/for-beginners)y Codacy.
Al actualizar el `main `en nuestro repositorio, Travis empezará a analizar la liberación y si pasa todas las pruebas mandará a Heroku el despliegue de la aplicación.

![Heroku](https://i.ibb.co/v32LSrx/heroku.jpg)

Se puede acceder a la aplicación desplegada desde el siguiente enlace: [https://guadalentin-visualizacion.herokuapp.com/](https://guadalentin-visualizacion.herokuapp.com/)

El procedimiento para realizar el despliegue con Heroku puede encontrarse en la Wiki de EGC. Es necesario disponer de una cuenta gratuita de Heroku para desplegar la aplicación.

Es importante crear un fichero para guardar los valores del settings para la integración continua con travis como se indica en el apartado [Para travis](https://1984.lsi.us.es/wiki-egc/index.php/Integraci%C3%B3n_Continua_y_Despliegue_Continuo) y preparar el fichero .travis.yml 
Una vez cubiertos todos los requisitos de las guías, el despliegue se realiza desde Heroku CLI con el siguiente comando:

`git push heroku master`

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

Tanto para la entrega M3 y M4 se entrega una liberación funcional extraída del [repositorio](https://github.com/egc-guadalentin/decide) del proyecto egc-guadalentón-decide, junto con la documentación del proyecto y la aplicación decide desplegada tanto en local, en los portátiles de los integrantes, como en la nube, pudiendo acceder desde cualquier navegador.

### Política de nombrado e identificación de los entregables
La política de versionado seguirá la siguiente estructura:

> X.Y

Donde X representa el milestone en concreto e Y representa el año en el que se realiza el despliegue.

## Ejercicio de propuesta de cambio
Proponemos como posible cambio el añadir un nuevo idioma de traducción a la página (el francés), añadiendo además memoria a la selección realizada para que cuando se vuelva a visitar la aplicación el idioma se mantenga (mediante cookies). Además, añadir al menú un botón para acceder directamente a las visualizaciones de los resultados y añadir tanto a estas visualizaciones como a la cabina de votación el mismo footer que aparece en la página principal y en la del administrador, para hacer así la web más homogénea y fácil de navegar.

Para ello, lo primero será realizar una reunión entre todos los miembros del equipo en la que se comentará los cambios que se van a agregar o, en su defecto, comunicarlo por el chat de mensajería instantánea de los componentes. También habrá que contactar, mediante mensajería instantánea, con los coordinadores de los otros grupos a cuyos subsistemas afectarán las modificaciones, para obtener su visto bueno.

### Creación y asiggnación de la tarea
Una vez se haya aprobado, se deberán crear las correspondientes tareas en el [tablero de "Diseño" de Project](https://github.com/egc-guadalentin/decide/projects/5), en la columna de "To Do"; y en el proyecto de Clockify. Las tareas se asignarán a aquellos que hayan propuesto el cambio, o quien vaya a trabajar sobre esa actividad, y tendrá que llevar una etiqueta dependiendo del tipo de cambio que supone (test, diseño, incremento funcional...). En el momento en el que una tarea se comience a hacer, esta pasará a la columna de "In Progress" y se deberá de comenzar el cronómetro de dicha tarea en Clockify. Una tarea puede estar en "In Progress" pero no tener activado el cronómetro cuando dicha tarea ha sufrido una pausa, pero deberá reanudarse cuando se vuelva a trabajar sobre esa tarea.
En este caso, las tareas serían dos: **"Idiomas: añadir francés y cookie para recordar"** y **"Diseño: añadir footers y botón a visualizer"**.

Cada tarea se debe comenzar a desarrollar en una rama llamada "**usabilidad-###**" creada a partir de la rama "usabilidad-dev", donde ### es el número de la Issue creada en el Project. 

### Implementación
Una vez clonada la rama en el ordenador donde se encuentra el entorno de desarrollo (Visual Studio Code), los cambios a realizar serían los siguientes:

#### Para la tarea de añadir un nuevo idioma y una cookie de guardado:
* En el archivo **decide/base/static/js/script.js** se deberá implementar la creación/modificación de una cookie "lang" cada vez que se pulse un botón de cambio de idioma:
  ```
  let lang = $(this).attr('id');
  document.cookie = 'lang='+lang+';path=/;';
  ```
  Además, al cargar el fichero JSON con las traducciones, si se encuentra una cookie "lang" (es decir, el usuario cambió el idioma recientemente), se simulará un 'click' en el botón del cambio de idioma correspondiente. 
  ```
  var cookies = document.cookie.split("; ");
  cookies.forEach((c) => {
      var cs = c.split("=");
      if (cs[0] == 'lang' && cs[1]) {
        $('#'+cs[1]).click();
      }
  });
  ```
![](https://i.postimg.cc/HL4S3wWf/FOTO1.jpg)
* En el archivo **decide/base/static/js/lang.json** se deberá añadir las traducciones correspondientes al nuevo idioma a agregar (francés):
  ```
  "fr":{
    "prueba1":"C'est un test",
    "prueba2":"C'est un texte en français",
    "welcome":"Bienvenue sur Decide, une plateforme de vote en ligne. Ceci est la page principale. Ici, vous pouvez vous connecter à votre compte et appuyer sur le stand pour voter ou sur le visualiseur pour voir les résultats.",
    "questionHelp":"Vous avez besoin d'aide sur l'accessibilité?",
    "loginbuttom":"Login",
    "user":"Nom d'utilisateur",
    "pass": "Mot de passe",
    "pendingId":"Mes votes en attente",
    "resultsId":"Résultats des votes passés",
    "welcomeID":"Bienvenue"
  }
  ``` 
  ![](https://i.postimg.cc/hj22RKds/FOTO2.jpg)
* En el archivo **decide/decide/templates/decide/base.html** se añadirá el botón que realiza el cambio de idioma con id "fr":
  ```
  <button class="translate" id="fr">Français</button>
  ```
  ![](https://i.postimg.cc/tTqBcsY7/FOTO3.jpg)

#### Para la tarea de diseño (footers y botón):
* En el archivo **decide/decide/templates/decide/base.html** se debe añadir el código de un botón nuevo con texto "Visualizer" y el enlace hacia la vista de visualizer, dentro del menú de navegación
  ```
  <b-nav-item href=¨/visualizer¨ v-if=¨user != null¨>Visualizer</b-nav-item>
  ```
![](https://i.postimg.cc/tJ2dVk5z/Mio1.png)
* En el archivo **decide/visualizer/templates/visualizer/listVisualizer.html** se añade el footer en la parte de abajo de la página, usando la misma imágen que en el resto de footers
  ```
  <center>
  <footer>
    <img center src=¨{% static 'img/footer.png' %}¨><img>
  </footer>
  </center>
  ```
![](https://i.postimg.cc/RFvnQfqp/Mio2.png)
* En el archivo **decide/booth/templates/booth/base.html** repetimos el paso anterior
  ```
  <center>
  <footer>
    <img center src=¨{% static 'img/footer.png' %}¨><img>
  </footer>
  </center>
  ```
![](https://i.postimg.cc/MKnfDzKw/Mio3.png)

Una vez realizados todos los cambios, se deberá de desplegar la aplicación localmente y comprobar que todo funciona como se esperaba. Luego, se realiza un commit. Es recomendable hacerlo desde la línea de comandos con ```git commit```. La descripción serán las siguientes (donde *usabilidad-###* sería el nombre de la rama):
```
usabilidad-###

Se ha implementado un nuevo idioma (francés) y se ha agregado una cookie para recordar el idioma seleccionado.
```
```
usabilidad-###

Se ha añadido al menú un botón a visualizer y se han añadido footers a la vista de cabina y a la de visualización.
```

Y se sube a la rama correspondiente del repositorio (```git push```). 

### Revisión
Se deberá de comprobar que los tests pasan satisfactoriamente las pruebas automatizadas de Travis, aunque en el caso de nuestro proyecto el tiempo de ejecución es muy elevado y a veces fallan por exceder el tiempo límite. Por último, se realiza merge a la rama "usabilidad-dev", donde se deberá de volver a esperar a ver el resultado de Travis. En el caso de que hayan conflictos cuya resolución sea manual, también se deberá de descargar dicha rama para ver que se han resuelto de manera satisfactoria.

Hay veces que puede requerirse la revisión de la tarea por parte de otro componente del equipo. En dicho caso, la tarea será movida a la columna de "Review", y se notificará mediante mensajería instantánea a la persona que se necesita su revisión. Si la tarea ya se ha realizado, será movida a la columna "Done".

Una vez se acaban las tareas y Travis no falla, se realiza merge de la rama "usabilidad-dev" a la rama "usabilidad", donde se encontrará la última versión estable del proyecto. Dicha rama será mergeada a la rama "develop" del proyecto, la cual es la rama de unión de los cambios de todos los subsistemas (si Travis corre las pruebas correctamente). Si queremos hacer una release con estos cambios añadidos, creamos una rama release a partir de develop y la mergeamos a master, para luego crear a partir de master la nueva release, añadiendo un tag con la versión.

### Despliegue
Para el despliegue, se hará merge de la rama master a la rama "usabilidad-heroku", la cual se autodespliega cada vez que sufre modificaciones una vez que pasa las comprobaciones de Travis.

## Conclusiones y trabajo futuro

En cuanto a las conclusiones de nuestro proyecto cabe destacar que hemos aprendido a trabajar con el framework de desarrollo web Django, con el que hemos adquirido un mayor conocimiento del lenguaje de programación Python aunque también hemos trabajado con otros lenguajes como JSON y JavaScript. 

Hemos aprendido a realizar mejoras sobre un proyecto ya creado, del que a priori no teníamos conocimientos del mismo y hemos tenido la ayuda de la documentación de Django para avanzar.

También hemos aprendido a integrarnos con un gran número de personas estableciendo políticas comunes para conseguir un mismo objetivo. Además hemos aprendido a gestionar el código y todas las aportaciones de cada miembro con el uso de la herramienta GitHub donde hemos seguido la estrategia GitFlow donde cada subsistema establecía su propia política de ramas.

Además nos hemos familiarizado con herramientas como virtualBox, WSL, incluso algunos hemos aprendido a realizar particiones del sistema operativo de nuestros propios ordenadores. 

Así mismo, hemos trabajado en el despliegue de la aplicación decide con heroku cuya empresa ofrece plataformas como servicios permitiéndonos despreocuparnos del mantenimiento de la infraestructura.

Por otro lado, herramientas como Travis y Codacy nos han ayudado a comprobar el estado de nuestro proyecto y nos han ayudado a controlar la gestión del código.


Por último queremos proponer una serie de mejoras para el sistema de Decide y la docencia del curso. Las mejoras propuestas son las siguientes:

* Abordar al principio del curso con mayor detalle algunos conceptos sobre el código desarrollado en Decide. Con esto no nos referimos a comprender cómo se maneja el proyecto y las diferentes funcionalidades que tiene implementado (objetivo que se busca con el proyecto, saber evolucionar un código ya realizado), sino a conocer más a fondo algunas de las instrucciones más utilizadas y características dentro de Python y Django que se usen en el proyecto. Para este caso, sería recomendable hacer una pequeña guía para orientar a los alumnos, ya que algunos de los compañeros del equipo no habían visto a fondo el lenguaje de programación Python ni Django anteriormente en la carrera, lo cual nos ha dificultado empezar a trabajar al principio.

*Configurar el proyecto desde el sistema operativo Windows. Tener que utilizar para el proyecto el sistema operativo Linux, hace que se vuelva más tedioso, ya que la mayoría de los compañeros del equipo tenemos Windows en nuestro ordenador. Por ello debemos hacer una partición del disco para instalar Linux o utilizar una máquina virtual para ello, lo cual ha provocado muchos errores posteriormente.

*En cuanto al proyecto, el trabajar con varios equipos a la vez hace que se forme un equipo enorme. Lo cual produce que la comunicación sea muy difícil entre los miembros del equipo. Por ello, se deberían tratar más directrices de cómo llevar esto mejor para conseguir una mejor fluidez e integración entre los equipos.