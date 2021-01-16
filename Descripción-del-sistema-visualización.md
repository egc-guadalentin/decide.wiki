En este apartado se explica el sistema desarrollado desde un punto de vista funcional y arquitectónico. En concreto, nuestro módulo visualización, es el encargado de coger los datos obtenidos tras el post procesado y poder mostrarlos de distintas maneras, como gráficas o tablas, de manera limpia y clara. Estas visualizaciones van cambiando para ajustarse al tipo de votación que se está mostrando, pudiendo acceder además a distintos datos y estadísticas interesantes sobre las votaciones. 

A continuación se detallan las mejoras funcionales que se han añadido al proyecto:
* Se ha añadido la visualización de una lista en la que se muestren todas las votaciones en las cuales estás censado, pudiendo mostrarlas todas si eres el administrador del sistema. Estas se pueden filtrar por empezadas, sin empezar, finalizadas sin conteo y finalizadas con conteo.
* Se ha añadido la visualización de estadísticas, el cual muestra con tablas unos datos u otros dependiendo del tipo de conteo del que se trate. Además, se muestran estadísticas como el censo o las fechas de la votación en el transcurso de esta, sin que haya finalizado aún. Estos tipos son PATATA
* Se ha añadido una visualización de estadísticas globales del sistema en forma de tabla, las cuales incluyen pero no se limita a: número total de votaciones, número total de votos, número total de personas censadas, el porcentaje de voto y de abstención, la media de votos y de censo, etc.
* Se ha añadido una visualización en forma de gráficas para PATATA
* Se ha añadido una visualización en forma de gráficas para PATATA
* Se ha añadido una visualización en forma de gráficas para PATATA

Desde el punto de vista arquitectónico, el módulo de visualización recibe los datos de postprocesado en forma de un JSON junto con el campo de postproc, en el cual se indica el número de votos o escaños correspondientes a cada opción tras el postprocesado. En visualización cogemos todos estos datos y les damos forma, mostrándolos mediante gráficas o tablas, para que puedan verse los resultados de una forma clara y limpia. Estos datos finalmente se muestran al usuario. 

Para la visualización de gráficas, se ha usado Chart.js y ApexCharts.js, las cuales son unas bibliotecas JavaScript gratuitas de código abierto para la visualización de datos. Estas nos permiten generar gráficas de forma fácil y mostrar los datos de una forma mucho más clara y visual que solo con tablas.
Hemos hecho uso de un populate para poder tener datos mientras el resto de módulos realizaban sus modificaciones y algunas funciones básicas de decide aún no estaban disponibles. Este populate se encuentra en `/visualizer/migrations/populate.json`

La estructura del mismo es muy simple, en primer lugar, todas las vistas están situadas en `/visualizer/templates/visualizer/`. Ahora se pasara a detallar el contenido de cada una de las vistas que están dentro y su funcionalidad.

* `/visualizer/templates/visualizer/visualizerBase.html`: Esta plantilla es la que hace de "plantilla base" desde la que extienden las demás. Sirve para aplicar el mismo estilo a todas las vistas.

* `/visualizer/templates/visualizer/listVisualizer.html`: Esta vista seria la principal, puesto que su url es `/visualizer/`. En ella se muestra el listado de las votaciones en la cual estas censado, pudiendo filtrar entre las distintas opciones antes comentadas. Además, cada votación, dependiendo de si esta finalizada o no, muestra hasta 2 enlaces. 
    1. Si la votación no ha finalizado: Se muestra un enlace que lleva a las estadísticas actuales de la votación, que los datos a mostrar dependerán del 
    progreso de la misma.

    2. Si la votación ha finalizado: Se muestran dos enlaces, uno para mostrar los resultados con graficas, y otro para mostrar las estadísticas finales.

    Además, desde esta vista se puede acceder a las estadísticas globales de la aplicación.

* `/visualizer/templates/visualizer/statistics.html`: En esta vista la cual se sitúa en la url `/visualizer/<int:voting_id>/statistics` y muestra varias estadísticas sobre la votación, como el censo, el numero total de votos, el porcentaje, la abstención, el porcentaje de hombres y mujeres, el tipo de recuento, fechas importantes, etc.

* `/visualizer/templates/visualizer/globalVisualizer.html`: Esta vista se sitúa en la url `/visualizer/global` y muestra las estadísticas globales del sistema, como se comentó anteriormente, dando una visión global de todas las votaciones que se han ido realizando mediante decide. En esta vista solo se tienen en cuenta las votaciones finalizadas.

* `/visualizer/templates/visualizer/visualizer.html`: Esta vista se sitúa en la url `/visualizer/<int:voting_id>/` y muestra mediante graficas los datos de la votación. Esta grafica cambia dependiendo del tipo de votación, siendo equality, identity o borda.