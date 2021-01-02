# ¿Qué es la usabilidad?
La **usabilidad web** tiene como objetivo lograr que las páginas web sean utilizables por el máximo número de personas, independientemente de sus conocimientos o capacidades personales e independientemente de las características técnicas del equipo utilizado para acceder a la Web.

# Usabilidad web general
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

# Usabilidad en nuestra web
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