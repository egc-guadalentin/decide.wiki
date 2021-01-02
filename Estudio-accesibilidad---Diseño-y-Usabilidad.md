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

### Accesibilidad general para daltónicos
Ya que el problema al que se enfrenta este grupo es el color, hemos encontrado pautas a seguir para hacer las webs más accesibles para ellos:
* **Usar nombres para referirse a los colores:** En el caso que sea importante distinguir un color en concreto (no solo distinguirlo de los demás colores), conviene incluir el nombre del color al lado del elemento con dicho color. Se deben utilizar los nombres reales de cada color acompañado de adjetivos si fuese necesario. 
* **Evitar incluir colores en las instrucciones de la página:** A veces, destacamos el texto en algún color para decir que es un campo requerido, para distinguir entre tipos de datos, o para destacar alguna palabra por encima de otras. Debemos evitar crear formularios con estas características ya que puede llevar a la confusión. En su lugar, se pueden mostrar referencias positivas o negativas (checks o cruces, por ejemplo).
* **Evitar diseños con bajo contraste:** La elección de un diseño de bajo contraste puede significar que los clientes daltónicos no sean capaces de leer la información de la página, apreciar los detalles de las votaciones, o incluso dónde encontrar el enlace para enviar un formulario. Para lograr un contraste efectivo se puede seguir la guía Web Content Accessibility Guidelines (WCAG): [acceso a la guía](https://www.w3.org/WAI/GL/WCAG20/)

### Accesibilidad para daltónicos en nuestra web
En nuestro caso, seguiremos la pauta de **evitar diseños con bajo contraste**. 
En cuanto a usar nombres para referirse a los colores, el subsistema de diseño y usabilidad ha decidido no tenerlo en cuenta: pues, en la web Decide, los colores sólo son importantes en la visualización de las gráficas (y de esta parte se encarga el subsistema de visualización, no quieren que nuestro subsistema cambie su diseño).
Y sobre evitar incluir colores en las instrucciones de la página, Decide por defecto no los usa (por tanto, no tenemos nada que cambiar ahí).
* Para **evitar diseños de bajo contraste**, hemos investigado sobre los colores que mejor se adaptan a la visión de los daltónicos en las webs: verdes y rosas llamativos. Como son colores que no nos parecen cómodos para la vista de una persona sin daltonismo, hemos decidido solucionar esto creando dos estilos. Para implementar esto, hemos decidido hacerlo de la siguiente forma:
- Añadir un atributo al usuario en el que se guarde si es daltónico o no.
- Crear una hoja de estilo C.css adaptado para las personas daltónicas.
- Crear una hoja de estilo N.css pensada para resultar más atractiva para personas sin daltonismo.
- Depende del usuario que se registre, llamar a una hoja de estilo u otra, en función del atributo de daltonismo.

### Herramientas de ayuda
Finalmente, podemos comprobar que nuestra página es accesible para daltónico usando alguna de las siguientes herramientas
* **Color Oracle** una aplicación que simula las formas más graves del daltonismo. Se trata de un simulador de daltonismo gratuito para Windows, Mac y Linux. A través de un filtro de color, independientemente del software utilizado, elimina las conjeturas al diseñar para personas con daltonismo al mostrar en tiempo real lo que verán las personas con estos problemas de visión. 
* **Photoshop o Illustrator** para probar un diseño web. Podemos encontrar filtros que simulan Protanopía y Deuteranopia en menú Ver> Ajuste de prueba> Ceguera de los colores. Estas alternativas pueden ser de mucha utilidad, pero a diferencia de Color Oracle, son de pago. 
* **WhoCanUse** es una herramienta web gratuita que ayuda a comprender cómo el contraste de color puede afectar a personas con diferentes condiciones visuales. Una vez indicas en la plataforma los colores que quieres probar, automáticamente señala si es una combinación óptima para ser percibida por aquellas personas con daltonismo, teniendo en cuenta el ratio de contraste y los grados de WCAG. 


## Estudio sobre los problemas de visión y personas con dificultad para leer
Aunque estos problemas, en general, no tienen nada que ver uno con otro (los problemas de visión pueden venir de nacimiento o por algun accidente, por ejemplo, mientras la dificultad para leer puede darse por analfabetismo), a veces pueden venir de la mano (teniendo dificultad para leer por tener mala visión). Y, aunque no sea así, al final hemos visto cómo la solución es la misma para ambos casos.

### Accesibilidad general para personas con problemas de visión y/o dificultad para leer
Existen páginas webs especializadas en las pautas de accesibilidad en este tipo de casos, por ejemplo [World Wide Web Consortium (W3C)](https://www.w3.org/TR/WCAG20/) que proporciona una guía sobre la accesibilidad de los sitios de la web para las personas con discapacidad visual. Las técnicas que proporcionan podemos encontrarlas en la [web](https://www.w3.org/WAI/WCAG21/Techniques/). En concreto, nos centraremos en ARIA (Accesible Rich Internet Aplications) que son un conjunto de abributos que definen las formas de hacer que el contenido web sea más accesible para las personas con discapacidades. Muchos de estos widges, se encuentran ya integrados en HTML5 que facilitan su uso.

En resumen, W3C nos dice que nuestra página debe ser:

**Perceptible**
* Debemos proveer texto alternativo a contenido no textual. Por ejemplo en las imágenes el atributo alt. Esto permite que las personas con discapacidad visual puedan entender el contenido de la web si utilizan un TTS.
* Proporcionar subtítulos u otras alternativas para multimedia.
* Crear contenido que pueda ser presentado de diferentes formas (por ejemplo una disposición más simple) sin pérdida de información o estructura.
* Facilitar a los usuarios el ver y escuchar el contenido.

**Operable**
* Proveer a los usuarios suficiente tiempo para leer el contenido.

**Entendible**
* Contenido textual legible y entendible.

**Robusto**
* Maximizar la compatibilidad con los Text to Speech.


### Accesibilidad en nuestra web para personas con problemas de visión y/o dificultad para leer:

Tras estudiar las posibilidades de la web Decide y sus puntos flojos, nuestros objetivos son los siguientes
* Que el tamaño de la letra no sea un problema para estas personas.
* Permitir que los lectores de pantalla comprendan la aplicación web.


