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