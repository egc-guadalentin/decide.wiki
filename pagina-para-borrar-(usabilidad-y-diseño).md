## Ejercicio de propuesta de cambio
Proponemos como posible cambio el añadir un nuevo idioma de traducción a la página (el francés), añadiendo además memoria a la selección realizada para que cuando se vuelva a visitar la aplicación el idioma se mantenga (mediante cookies). AQUI EL OTRO CAMBIO

Para ello, lo primero será realizar una reunión entre todos los miembros del equipo en la que se comentará los cambios que se van a agregar o, en su defecto, comunicarlo por el chat de mensajería instantánea de los componentes. También habrá que contactar, mediante mensajería instantánea, con los coordinadores de los otros grupos a cuyos subsistemas afectarán las modificaciones, para obtener su visto bueno.

Una vez se haya aprobado, se deberán crear las correspondientes tareas en el [tablero de "Diseño" de Project](https://github.com/egc-guadalentin/decide/projects/5), en la columna de "To Do"; y en el proyecto de Clockify. Las tareas se asignarán a aquellos que hayan propuesto el cambio, o quien vaya a trabajar sobre esa actividad, y tendrá que llevar una etiqueta dependiendo del tipo de cambio que supone (test, diseño, incremento funcional...). En el momento en el que una tarea se comience a hacer, esta pasará a la columna de "In Progress" y se deberá de comenzar el cronómetro de dicha tarea en Clockify. Una tarea puede estar en "In Progress" pero no tener activado el cronómetro cuando dicha tarea ha sufrido una pausa, pero deberá reanudarse cuando se vuelva a trabajar sobre esa tarea.
En este caso, las tareas serían dos: **"Idiomas: añadir francés y cookie para recordar"** y **"OTRA TAREAAAAAAAAAAAAA"**.

Cada tarea se debe comenzar a desarrollar en una rama llamada "**usabilidad-###**" creada a partir de la rama "usabilidad-dev", donde ### es el número de la Issue creada en el Project. Una vez clonada la rama en el ordenador donde se encuentra el entorno de desarrollo (Visual Studio Code), los cambios a realizar serían los siguientes para la tarea de añadir un nuevo idioma y una cookie de guardado:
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
  # FOTO1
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
  # FOTO2
* En el archivo **decide/decide/templates/decide/base.html** se añadirá el botón que realiza el cambio de idioma con id "fr":
  ```
  <button class="translate" id="fr">Français</button>
  ```
  # FOTO3

Y los siguientes para la tarea ###############:
* giergeoirgjeorg

Una vez realizados todos los cambios, se deberá realizar un commit. Es recomendable hacerlo desde la línea de comandos con ```git commit```. La descripción serán las siguientes (donde *usabilidad-###* sería el nombre de la rama):
```
usabilidad-###

Se ha implementado un nuevo idioma (francés) y se ha agregado una cookie para recordar el idioma seleccionado.
```
```
usabilidad-###

PONER AKI EL OTRO CAMBIO
```

falta hablar sobre la revision, el release y el despliegue