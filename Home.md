# Biodiversidad en twitter

Actualmente la conservación de la biodiversidad es un tema de mayor relevancia a consecuencia de la perdida de la cantidad de  especies. del cual el declive de los polinizadores (abejas o insectos en general) es un problema en concreto.   


## Recolección de datos

En este estudio se pretende analizar los mensajes enviados sobre el termino biodiversidad en la red twitter. La búsqueda se realiza con términos en ingles, i.e. sobre 'biodiversity' y enfocados hacia las iniciativas para proteger o conservar la biodiversidad, por tanto la búsqueda de tweets es sobre los términos 'biodiversity+protect', 'biodiversity+conservation', 'bee+protect', 'species+protect' y 'species+conservation'. 

tweets<-searchTwitter('biodiversity+conservation OR biodiversity+protect OR bee+protect OR species+protect OR species+conservation -filter:retweets',n=5000, lang="en")

La búsqueda ha proporcionado 3106 tweets (excluyendo retweets) en ingles sobre los términos buscados.

La página [Ficheros](https://github.com/carolinekonig2/practica1/wiki/Ficheros)  describe los diferentes ficheros resultado de la extracción de información sobre los tweets relacionados con biodiversidad. 

La página [R Code](https://github.com/carolinekonig2/practica1/wiki/R-Code) resume el código de programación en R utilizado para la recolección de los tweets y el posterior análisis. 
