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

Comenzamos mostrando los histogramas de los atributos numericos de nuestro dataset de ejemplo.
![Numericos](https://user-images.githubusercontent.com/52342518/97019959-43440e80-1551-11eb-8cd4-56b18e77def1.png)

Categoricos
![categoricos](https://user-images.githubusercontent.com/52342518/97020036-5b1b9280-1551-11eb-8ee8-8eb134488a8c.png)

Diff time
![DiffTime](https://user-images.githubusercontent.com/52342518/97020101-6ff82600-1551-11eb-9f9e-76deed507b92.png)

## 8. Licencia

La licencia que hemos escogido es la [Creative Commons BY-NC-SA 4](https://creativecommons.org/licenses/by-nc-sa/4.0/deed.es_ES). Entre otras, por que:

1. Queremos que el dataset se pueda compartir, copiar y distribuir en cualquier medio o formato
2. Permitimos que se adapte y transforme el dataset para cualquier propósito, incluso comercial
3. Queremos que se nos atribuya la autoría y que se nos de crédito de manera adecuada, obligando a que las nuevas distribuciones de este dataset contengan un enlace a la licencia e indiquen los cambios que se hayan realizado
4. Queremos que cualquier transformación o modificación del dataset se distribuya bajo la misma licencia

## 9. Autores

* César Aguilera Padilla
* Daniel Velasco Torre
