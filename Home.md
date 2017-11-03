# Biodiversidad en twitter

La conservación de la biodiversidad es en la actualidad un tema de mayor relevancia a consecuencia de la rápida y a veces inexplicable perdida de especies.  Por ejemplo el declive de los polinizadores (abejas o insectos en general) es un problema en concreto, que se considera importante a nivel mundial. En este estudio se pretende analizar los mensajes enviados sobre el termino biodiversidad en la red twitter para extraer información sobre los temas relacionados con la conservación de la biodiversidad. 


## Objetivo

En este estudio se pretende analizar los mensajes enviados sobre el termino biodiversidad en la red twitter. La búsqueda se realiza con términos en ingles, i.e. sobre 'biodiversity' y enfocados hacia las iniciativas para proteger o conservar la biodiversidad, por tanto la búsqueda de tweets es sobre los términos 'biodiversity+protect', 'biodiversity+conservation', 'bee+protect', 'species+protect' y 'species+conservation'. 
El objetivo es recuperar un conjunto de tweets y realizar, en primer lugar, un análisis de los términos mas frecuentemente empleados y mas descriptivos de los mensajes. Para ello se lleva a cabo un análisis de la frecuencia de términos mediante la construcción de un corpus de texto y una matriz de términos y documento (tdm). Sobre este matriz se extrae el conjunto de términos mas frecuentes que se proporciona como información descriptiva sobre los tweets relacionados con la conservación de la biodiversidad. En segundo lugar se analiza el conjunto de tweets en búsqueda de agrupaciones según los términos utilizados mas frecuentemente. Se proporciona un fichero que contiene los términos mas descriptivos para cada agrupación (cluster) y la lista de tweets que pertenecen a cada agrupación. 
Esta información tanto sobre los términos mas frecuentes como también la aportada sobre las agrupaciones esta pensado para aportar conocimiento sobre los términos relacionados con la conservación de la biodiversidad. Esta información por supuesto es puntual, dado que el conjunto de tweets es recién y no abarca un periodo de tiempo demasiado largo.  


### Recolección de tweets
Los tweets se recoleccionan utilizando la librería twitterR de RStudio mediante búsqueda por los siguientes términos:

tweets<-searchTwitter('biodiversity+conservation OR biodiversity+protect OR bee+protect OR species+protect OR species+conservation -filter:retweets',n=5000, lang="en")

La búsqueda ha proporcionado 3106 tweets (excluyendo retweets) en ingles sobre los términos buscados.


###  Análisis de los tweets

* La página [Terminos Frecuentes](https://github.com/carolinekonig2/practica1/wiki/Resultado--Terminos-frecuentes) explica el método utilizado y los resultados de la búsqueda de los términos mas frecuentes. 

* La página [Descripción de temas](https://github.com/carolinekonig2/practica1/wiki/Resultado--Descripci%C3%B3n-de-temas) explica el método de modelado de temas (topic modeling) y agrupamiento (clustering) para obtener descripciones sobre los agrupamientos de los mensajes. 

* La página [Ficheros](https://github.com/carolinekonig2/practica1/wiki/Ficheros)  describe los diferentes ficheros resultado de la extracción de información sobre los tweets relacionados con biodiversidad. 

* La página [R Code](https://github.com/carolinekonig2/practica1/wiki/R-Code) resume el código de programación en R utilizado para la recolección de los tweets y el posterior análisis. 
