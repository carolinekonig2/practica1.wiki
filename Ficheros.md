## Resultado de la búsqueda de tweets

La búsqueda de tweets ha reuperado un conjunto de 3106 tweets en idioma ingles. El análisis se centra principalmente en el campo 'text' de los tweets. 
El conjunto de tweets esta disponible en formato csv en el fichero   
[tweets.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/tweets.csv).
El fichero contiene 3106 tweets, cada uno descrito mediante 16 campos, que son los habituales obtenidos mediante búsqueda con la librería twitterR ( "ID","text","favorited","favoriteCount","replyToSN","created","truncated","replyToSID","id","replyToUID","statusSource","screenName","retweetCount","isRetweet","retweeted","longitude","latitude")

## Resultados del parsing del texto
Véase los resultados reportados sobre la extracción de los términos según la frecuencia de aparición en los tweets:  
[Terminos Frecuentes](https://github.com/carolinekonig2/practica1/wiki/Resultado--Terminos-frecuentes)
Un análisis de los términos mas frecuentemente utilizados en los tweets esta disponible en el fichero [frequTerm.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/frequTerm.csv).
El fichero contiene 175 entradas indicando según un ranking en frecuencia de aparición los términos: cada entrada esta descrito mediante un identificador numérico que indica el puesto en el ranking de frecuencia y la palabra correspondiente.  

La siguiente imagen muestra mediante una nube de palabras de forma grafica los términos mas frecuentes y mas descriptivos del conjunto de tweets analizados: 
[[https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/wordCloud.png|alt=wC]]


## Resultados de análisis de términos con temas

Véase los resultados reportados sobre la descripción de temas sobre el texto de los tweets: 
[Descripción de temas](https://github.com/carolinekonig2/practica1/wiki/Resultado--Descripci%C3%B3n-de-temas)
Proporcionamos el conjunto de mensajes segmentados según una agrupación mediante clustering sobre los términos empleados en el mensaje. En primer lugar el fichero [cluster_terms.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/cluster_terms.csv) contiene una descripción de los 15 agrupaciones hallados. Cada agrupación (cluster) esta identificado mediante un identificador numérico (cluster) y 5 palabras (campos t1 -t5) que son características de la agrupación.   En segundo lugar se proporcionan los mensajes correspondientes a cada una de los 15 agrupaciones obtenidos a partir del algoritmo de clustering K-means:
*  [tweets_c1.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/tweets_c1.csv).
*  [tweets_c2.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/tweets_c2.csv).
*  [tweets_c3.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/tweets_c3.csv).
*  [tweets_c4.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/tweets_c4.csv).
*  [tweets_c5.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/tweets_c5.csv).
*  [tweets_c6.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/tweets_c6.csv).
*  [tweets_c7.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/tweets_c7.csv).
*  [tweets_c8.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/tweets_c8.csv).
*  [tweets_c9.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/tweets_c9.csv).
*  [tweets_c10.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/tweets_c10.csv).
*  [tweets_c11.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/tweets_c11.csv).
*  [tweets_c12.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/tweets_c12.csv).
*  [tweets_c13.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/tweets_c13.csv).
*  [tweets_c14.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/tweets_c14.csv).
*  [tweets_c15.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/tweets_c15.csv).


El fichero [topicModeling.csv](https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/topicModeling.csv) contiene la descripción de cada tema (topic) con 10 términos según el método de topic modeling. El fichero contiene 15 temas identificados por un identificador numérico (id) y 10 palabras características (t1-t10). 


El siguiente gráfico muestra la relación entre mensajes y tema (topic): 

[[https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/topicModeling1.png|alt=tm1]]

