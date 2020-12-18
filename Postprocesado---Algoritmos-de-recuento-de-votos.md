## Recuento de votos

El módulo de postprocesado se encarga fundamentalmente del recuento de votos y de la publicación de los resultados electorales. Actualmente, el sistema solo cuenta con un recuento de votos estándar, en el que la opción que tenga más votos es la ganadora. Por ello, se propone la implementación de los siguientes algoritmos de recuento de votos, que serán complementarios al actual; es decir, será el creador de la votación el que elija el tipo de recuento.

## Recuento según el sistema d'Hondt

El sistema d'Hondt es el sistema de recuento de voto que se usa en España en las elecciones generales, autonómicas y municipales. En este sistema se reparten un número de escaños (o puntos) entre las diferentes opciones. Se realizan tantas iteraciones como escaños se repartan. En cada iteración se obtiene el total de votos obtenido por cada opción y se aplica la siguiente fórmula:

<img src='https://render.githubusercontent.com/render/math?math=\LARGE%20c%20=%20\frac{V}{s%2B1}'></img>

Donde `V` es el total de votos obtenido por la opción, y `s` es el número de puntos asignados hasta esa iteración. El punto de cada iteración es asignado a la opción con `c` más grande.

El siguiente ejemplo de Wikipedia es muy descriptivo: https://es.wikipedia.org/wiki/Sistema_D%27Hondt#Ejemplo_1

## Recuento Borda

De este sistema deriva el sistema de votaciones de Eurovisión. Es un algoritmo muy sencillo: en una votación, se tienen un número n de opciones. La opción que el elector escoja como la de mayor preferencia tendrá una asignación de n puntos, la segunda con mayor preferencia tendrá una asignación de n-1 puntos, y así sucesivamente:

| Preferencia  | Opción    | Fórmula | Puntos |
| :----------: | :-------: | :-----: | :----: |
| 1º           | Pizza     | n       | 5      |
| 2º           | Croquetas | n-1     | 4      |
| 3º           | Puchero   | n-2     | 3      |
| 4º           | Lentejas  | n-3     | 2      |
| 5º           | Bocadillo | n-4     | 1      |

El resultado de cada opción es la suma de los puntos obtenidos. La opción ganadora será la que más puntos haya conseguido.