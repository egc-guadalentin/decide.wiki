# ¿Qué es la accesibilidad?
La **accesibilidad web** tiene como objetivo lograr que las páginas web sean utilizables por el máximo número de personas, independientemente de sus conocimientos o capacidades personales e independientemente de las características técnicas del equipo utilizado para acceder a la Web.

# Accesibilidad web genérica
Aunque es importante pensar en qué grupos de personas pueden tener problemas para navegar por nuestra web para adaptarla correctamente, hay algunas pautas que se suelen seguir de forma general para incrementar la accesibilidad en las webs:

* Asegurarse de que se pueda navegar con el teclado en la página
* Proporciona métodos alternativos para el contenido no textual, incluyendo imágenes, scripts, multimedia, tablas, formularios y marcos, para los agentes de usuario que no los puedan mostrar.
* Imágenes y animaciones: Use el atributo alt para describir la función de cada elemento visual.
* Mapas de imagen: Use el elemento map y texto para las zonas activas.
* Multimedia: Proporcione subtítulos y transcripción del sonido, y descripción del vídeo.
* Enlaces de hipertexto: Use texto que tenga sentido leído fuera de contexto. Por ejemplo, evite "pincha aquí".
* Organización de las páginas: Use encabezados, listas y estructura consistente. Use CSS para la maquetación donde sea posible.
* Figuras y diagramas: Descríbalos brevemente en la pagina o use el atributo longdesc.
* Scripts, applets y plug-ins: Ofrezca contenido alternativo si las funciones nuevas no son accesibles.
* Marcos: Use el elemento noframes y títulos con sentido.
* Tablas: Facilite la lectura línea a línea. Resuma.

# Accesibilidad en nuestra web
Lo primero que debemos hacer para que nuestra página web sea accesible, es pensar en qué grupo de personas pueden tener problemas al intentar acceder y navegar por esta.
En nuestro caso, hemos identificado los siguientes grupos:
* **Daltónicos**
* **Personas con dificultad de visión**
* **Personas a las que les cuesta leer**

Hemos estudiado estos grupos por separado para entender cómo hacer la web accesible para ellos. Tras esto, hemos decidido qué incrementos se pueden implementar para ayudarlos y se ha realizado un estudio sobre cómo implementar estos incrementos en Django.

## Estudio sobre el daltonismo
El daltonismo es una alteración de origen genético que afecta a la capacidad de distinguir los colores. Esta alteración engloba 3 tipos distintos entre los que están: 
* Protanopía 
* Deuteranopía 
* Tritanopía 

![Daltonismo](https://www.lancetalent.com/blog/wp-content/uploads/Captura-de-pantalla-2016-04-05-a-las-10.40.10.png) 

De estos 3 tipos, el más común es la Deuteranopía, afectando a casi un 8% de la población. 
Cabe destacar que en la mayoría de caso de daltonismo, el mayor problema es distinguir los colores **verdes y rojos**.

### Accesibilidad para daltónicos
Ya que el problema al que se enfrenta este grupo es el color, hemos encontrado pautas a seguir para hacer las webs más accesibles para ellos:
* **Usar nombres para referirse a los colores:** En el caso que sea importante distinguir un color en concreto (no solo distinguirlo de los demás colores), conviene incluir el nombre del color al lado del elemento con dicho color. Se deben utilizar los nombres reales de cada color acompañado de adjetivos si fuese necesario. 
* **Evitar incluir colores en las instrucciones de la página:** A veces, destacamos el texto en algún color para decir que es un campo requerido, para distinguir entre tipos de datos, o para destacar alguna palabra por encima de otras. Debemos evitar crear formularios con estas características ya que puede llevar a la confusión. En su lugar, se pueden mostrar referencias positivas o negativas (checks o cruces, por ejemplo).
* **Evitar diseños con bajo contraste:** La elección de un diseño de bajo contraste puede significar que los clientes daltónicos no sean capaces de leer la información de la página, apreciar los detalles de las votaciones, o incluso dónde encontrar el enlace para enviar un formulario.  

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

