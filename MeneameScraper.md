## 1. Contexto

Se ha elegido hacer web scraping al sitio web http://meneame.net, que resulta ser el mayor agregador de noticias en español.

Según [Wikipedia](https://es.wikipedia.org/wiki/Men%C3%A9ame): 

_"Menéame es un sitio web y red social basado en la participación comunitaria en el que los usuarios registrados envían noticias que los demás usuarios del sitio (registrados o no) pueden votar, promoviendo las más votadas a la página principal (portada) mediante la aplicación de un algoritmo que unifica varios parámetros en un único valor numérico que denomina internamente «karma».​ Al igual que [Digg](https://digg.com/), del cual es una traducción modificada, Menéame combina marcadores sociales, el blogging y la sindicación con un sistema de publicación sin editores."_

En su portada, Menéame proporciona una lista de noticias de actualidad que han sido votadas por sus usuarios. Cada noticia dispone de información interesante como puede ser el título, sus etiquetas, su categoría o su fuente.

## 2. Título para el dataset

Noticias de la portada de Menéame.net

## 3. Descripción del dataset

De la portada de Menéame se han extraído una serie de noticias, en las que cada noticia posee:

* Un título
* Una entradilla
* Etiquetas
* Votos
* Votos negativos
* Número de clicks
* Número de comentarios
* Fecha de envío
* Fecha de publicación
* Categoría
* Karma
* Fuente

Cada uno de los ítems anteriores se corresponde con una columna para cada noticia presente en el dataset.

## 4. Representacion Gráfica

La siguientes imagenes muestran los valores mas caracteristicos de un dataset generado con MeneameScraper conteniendo 150 noticias extraidas entre las fechas 2020-10-17 y 2020-10-20. Se recuerda al lector que los graficos pueden ser obtenidos directamente con el programa usando la opcion "-g".

Comenzamos mostrando los histogramas de los atributos numericos de nuestro dataset de ejemplo.En ellos vemos como para un número no muy grande de noticias (150) los histogramas muestran distribuciones tendiendo a normales, lo cual indica que valores como votos negativos, postivos, número de comentarios etc suelen tener valores similares en torno a una media para todas las noticias.
![Numericos](https://user-images.githubusercontent.com/52342518/97019959-43440e80-1551-11eb-8cd4-56b18e77def1.png)

Para los valores categóricos tambien mostramos la frecuencia de cada uno de ellos ( o los mas frecuentes). En este caso también se puede destacar como la categoría actualidad es claramente la mas usada, seguida de cultura y política. En cuanto a las fuentes, vemos como hay infinidad y las noticias se distribuyen bastante entre ellas.
![categoricos](https://user-images.githubusercontent.com/52342518/97020036-5b1b9280-1551-11eb-8ee8-8eb134488a8c.png)

Finalmente, podemos hacer un análisis de la diferencia en tiempo entre cuando la noticia ha sido enviada por el colaborador y cuando se ha publicado. Donde se puede ver que la mayoría de noticias de publican entre 0 y 5 horas desde que se reciben.
![DiffTime](https://user-images.githubusercontent.com/52342518/97020101-6ff82600-1551-11eb-9f9e-76deed507b92.png)

## 5. Contenido

El dataset que se da como ejemplo contiene 150 instancias de noticias de las cuales se han extraido los siguientes campos (tal y como se explica en el punto 3):

* title: Titulo de la noticia (String)
* paragraph: Parrafo donde se resume la noticia (String)	
* tags: tags separados por comas (,) relacionados con la noticia (String)	
* votes: Número absoluto de votos positivos de la noticia (Integer)
* down-votes: Número absoluto de votos negativos de la noticia (Integer)
* clicks: Número absoluto de clicks hacia la noticia (Integer)
* comments: Número absoluto de comentarios en la noticia (Integer)	
* sent-date: Fecha de envío de la noticia por el colaborador (String)
* pub-date: Fecha de publicación de la noticia (String)	
* category: etiqueta única indicando la categoría de la noticia (String)
* karma: numero de karma acumulado por la noticia en relación a las personas que han votado (Integer)
* source: Fuente de la noticia (String)

Para ello se han listado todas las URLs de las noticias comprendidas en las fechas dadas como atributo (17-10-2020 y 20-10-2020) y de cada una de ella se ha obtenido su contenido mediante web scraping.

## 6. Agradecimientos

## 7. Inspiración
El análisis de los datos de una página tan conocida como Meneame.net puede proveer de un flujo constante de información y conocimiento sobre como la sociedad acepta o rechaza ciertas noticias, Meneame.net además de contener todo tipo de noticias y actual como un concentrador de todo tipo de fuentes de información, permite una interacción con el usuario final (lector) que puede interactuar con la noticia y con el resto de lectores. Esto permitiría por ejemplo extraer datos muy concretos de noticias con determinadas etiquetas como por ejemplo política y realizar perfiles de tipo de lectores o predecir que clases de noticias se valoran más de un medio con respecto a otro.

Como ejemplo, de los datos obtenidos mediante nuestra aplicación de web scrapping se podría extraer la siguiente información:
* ¿Cuál es la temática más/menos valorada de noticias?
* ¿Cuál es la temática que más hace interactuar al usuario? 
* ¿Cual atrae más al usuario? ¿Cual tiene más clicks?
* ¿Alguna de las fuentes esta mejor valorada que otra simplemente por el hecho de ser quién es? ¿Alguna menos?
* ¿Hay alguna correlación entre cierto contenido y el número de votos/clicks (análisis del lenguaje natural)?

## 8. Licencia

La licencia que hemos escogido es la [Creative Commons BY-NC-SA 4](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es_ES). Entre otras, por que:

1. Queremos que el dataset se pueda compartir, copiar y distribuir en cualquier medio o formato
2. Permitimos que se adapte y transforme el dataset para cualquier propósito, incluso comercial
3. Queremos que se nos atribuya la autoría y que se nos de crédito de manera adecuada, obligando a que las nuevas distribuciones de este dataset contengan un enlace a la licencia e indiquen los cambios que se hayan realizado
4. Queremos que cualquier transformación o modificación del dataset se distribuya bajo la misma licencia

## 9. Autores

* César Aguilera Padilla
* Daniel Velasco Torre

## 10. Dataset en formato CSV en Zenodo

* https://zenodo.org/record/4122041

## 11. Contribuciones

| Contribuciones| Firma |
| ------------- | ------------- |
| Investigación previa  | C.A.P y D.V.T  |
| Desarrollo de código  | C.A.P y D.V.T  |
| Redacción de las respuestas  | C.A.P y D.V.T  |