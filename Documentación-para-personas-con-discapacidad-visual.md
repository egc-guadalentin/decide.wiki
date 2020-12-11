En este espacio se recoge la documentación del trabajo realizado sobre la investigación de personas con discapacidad visual.

## Pautas de Accesibilidad:
Estas pautas son una especificación del [World Wide Web Consortium (W3C)](https://www.w3.org/TR/WCAG20/) que proporciona una guía sobre la accesibilidad de los sitios de la web para las personas con discapacidad. Las técnicas que proporcionan podemos encontrarlas en la [web](https://www.w3.org/WAI/WCAG21/Techniques/). En concreto, nos centraremos en ARIA (Accesible Rich Internet Aplications) que son un conjunto de abributos que definen las formas de hacer que el contenido web sea más accesible para las personas con discapacidades. Muchos de estos widges, se encuentran ya integrados en HTML5 que facilitan su uso.

### Resumen de W3C:
**Perceptible**
* Debemos proveer texto alternativo a contenido no textual. Por ejemplo en las imágenes el atributo alt. Esto permite que las personas con discapacidad visual puedan entender el contenido de la web si utilizan un TTS.
* Proporcionar subtítulos u otras alternativas para multimedia.
* Crear contenido que pueda ser presentado de diferentes formas (por ejemplo una disposición más simple) sin pérdida de información o estructura.
* Facilitar a los usuarios el ver y escuchar el contenido.

**Operable**
* Proporcionar acceso desde el teclado y otros dispositivos.
* Proveer a los usuarios suficiente tiempo para leer el contenido.

**Entendible**
* Contenido textual legible y entendible.

**Robusto**
* Maximizar la compatibilidad con los Text to Speech.

### Herramientas a utilizar:
Vamos a utilizar el framework bootstrap junto a la libreria vue.js ([BootstrapVue](https://bootstrap-vue.org/)), que fomenta la accesibilidad y para ello seguiremos las directrices del estándar WCAG 2.0 desarrollado por W3C ([BootstrapVue Accessibility](https://bootstrap-vue.org/docs/reference/accessibility)).

### Los objetivos son:

1. Proporcionar acceso a toda la web desde el teclado.
2. Permitir que los lectores de pantalla comprendan la aplicación web.

Algunas referencias a páginas webs que son accesibles y presentan su política son [ONCE](https://www.once.es/) y [Universidad de Granada](https://www.ugr.es/).

Algunas herramientas que permiten la validación del código HTML y CSS según las directrices aportadas por W3C son [Markup Validation Service](https://validator.w3.org/) y [CodeSniffer](http://squizlabs.github.io/HTML_CodeSniffer/).