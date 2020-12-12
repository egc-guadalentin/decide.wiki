# DOCUMENTACIÓN EGC – CABINA VOTACIÓN DALTONISMO 

## Tareas a realizar  

1) Estudiar alternativas existentes en el mercado sobre cómo se construyen páginas web para personas daltónicas y documentarlo 

2) Estudiar como generar vistas front-end para daltónicos y documentarlo 

3) Implementar los aspectos estudiados para cabina de votación 

## Aspectos a tener en cuenta
Según lo investigado, hay una serie de aspectos a tener en cuenta a la hora de crear una página para daltónicos: 

### 1) Tipos de daltonismo:

El daltonismo engloba 3 tipos distintos entre los que están: 

Protanopía 

Deuteranopía 

Tritanopía 

![Daltonismo](https://www.lancetalent.com/blog/wp-content/uploads/Captura-de-pantalla-2016-04-05-a-las-10.40.10.png) 

Cabe destacar que los más comunes son deuteranopía y protanopía ya que son rasgos ligados al sexo y son mucho más comunes en los hombres que en las mujeres. Deuteranopía, el más común, se produce en un 7% de los hombres, pero sólo en un 0,5% de las mujeres. Es casi el 8% de la población total, por lo que no podemos ignorar este grupo demográfico. 

### 2) Usar nombres para referirse a los colores 

Para facilitar el que una persona daltónica pueda identificar colores, se suele incluir el nombre del color al lado del elemento con dicho color. Se deben utilizar los nombres reales de cada color acompañado de adjetivos si fuese necesario. 

### 3) Se debe evitar incluir colores en las instrucciones de la página  

A veces, destacamos el texto en algún color para decir que es un campo requerido, para distinguir entre tipos de datos, o para destacar alguna palabra por encima de otras. Debemos evitar crear formularios con estas características ya que puede llevar a la confusión. 

Es más sencillo mostrar referencias positivas o negativas que ayuden a identificar lo mencionado con anterioridad  

### 4) Evitar diseños con bajo contraste  

La elección de un diseño de bajo contraste puede significar que los clientes daltónicos no sean capaces de leer la información de la página, apreciar los detalles de las votaciones, o incluso dónde encontrar el enlace para enviar un formulario.  

Lograr un contraste efectivo es fácil si se sigue la guía Web Content Accessibility Guidelines (WCAG). Hay tres niveles según la WCAG 2.0:  

1.Bajo 

2.Doble-A (AA): requiere un ratio de contraste del 4.5 o superior 

3.Triple A (AAA): requiere un ratio de contraste del 7 o superior 

### 5) Rojos y verdes son indistinguibles a menudo 

Excepto en el caso de que sea indispensable para trasmitir la información, esto no es un problema. Bajo estas circunstancias se tendrá que cambiar la imagen o se tendrá que incorporar de forma adicional otra manera de obtener la misma información. A menudo la forma más adecuada de hacer esto es dar una explicación en el texto mismo.  

Si el problema viene de otros colores, se tendrá en cuenta lo mismo mencionado anteriormente. 

## Implementación

A la hora de diseñar una página web para daltónicos, se puede recurrir al uso de iconos que, al ser incluidos en el diseño de la web, ayuden al usuario a distinguir qué color es el que se está utilizando y de esta manera pueda ver las diferencias en las diferentes secciones de la página Web. Para esto se pueden utilizar los iconos de Color ADD*, sistema gráfico creado por la organización CUDO (Color Universal Design Organization) que propone colores que pueden ser utilizados para construir figuras y presentaciones que son amigables con la gente daltónica. 

*Tiene el inconveniente de que la persona daltónica tiene que aprenderse previamente a qué color pertenece cada icono para poder identificarlo. Está bien la idea pero quizás no sea factible utilizarlo. 

Para el diseño de nuestra interfaz, se deberá tener en cuenta la usabilidad para el usuario por encima de todo. Actualmente se propone que el usuario, al ingresar en la página, pueda cambiar el diseño de la misma para que se ajuste a sus necesidades y sin que este cambio afecte al contenido de la página ni a la información que se está mostrando. 

La recuperación y mostrado de información relevante, es vital para el usuario ya que puede marcar la diferencia entre entender el contenido mostrado o no. Es muy importante no depender de ningún color para informar o mostrar algún botón de acción. Asimismo, se debe tener especial cuidado con el uso de botones con fondos con bajo contraste, como se comentó con anterioridad en la documentación. 

## Herramientas de prueba 

Hay muchas herramientas para simular diferentes tipos de ceguera al color con las que puedes comprobar si la página es accesible para todos los usuarios antes de publicarla. 

Una de esas herramientas es Color Oracle, una aplicación que simula las formas más graves del daltonismo. Se trata de un simulador de daltonismo gratuito para Windows, Mac y Linux. A través de un filtro de color, independientemente del software utilizado, elimina las conjeturas al diseñar para personas con daltonismo al mostrar en tiempo real lo que verán las personas con estos problemas de visión. 

También se puede utilizar Photoshop o Illustrator para probar un diseño web. Podemos encontrar filtros que simulan Protanopía y Deuteranopia en menú Ver> Ajuste de prueba> Ceguera de los colores. Estas alternativas pueden ser de mucha utilidad, pero a diferencia de Color Oracle, son de pago. 

Por otro lado, WhoCanUse es una herramienta web gratuita que ayuda a comprender cómo el contraste de color puede afectar a personas con diferentes condiciones visuales. Una vez indicas en la plataforma los colores que quieres probar, automáticamente señala si es una combinación óptima para ser percibida por aquellas personas con daltonismo, teniendo en cuenta el ratio de contraste y los grados de WCAG. 

### Enlaces a las herramientas: 

1. Color Oracle: https://colororacle.org/ 

2. Adobe Photoshop: https://www.adobe.com/es/products/photoshop.html 

3. Adobe Illustrator: https://www.adobe.com/es/products/illustrator.html 

4. WhoCanUse: https://whocanuse.com/ 

 

