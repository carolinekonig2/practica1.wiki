## Resultados del parsing del texto

Tras aplicar el parsing del texto a palabras obtenemos una matriz que relaciona palabras y documentos (termDocumentMatix o tdm):
 
### Terminos frecuentes

El siguiente gráfico muestra la relación entre la frecuencia de aparición de un termino en un documento (tweet): 

[[https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/termFrequence1.png|alt=tf1]]


A continuación se listan los términos mas frecuentemente utilizados en el conjunto de mensajes. Se muestran los terminos con frecuencia de aparición superior a 40  según los datos del tdm ((freq.terms <- findFreqTerms(tdm, lowfreq = 40))): 

 [1] "act"          "endangered"   "help"         "plz"          "protect"     
 [6] "sign"         "species"      "australia"    "biodiversity" "conservation"

[11] "worlds"       "worst"        "habitat"      "saving"       "loss"        
[16] "offender"     "secondworst"  "great"        "new"          "working"     
[21] "environment"  "orangutan"    "bee"          "one"          "now"         
[26] "funds"        "views"        "news"         "research"     "marine"      
[31] "need"         "nature"       "world"        "funding"      "just"        
[36] "billion"      "people"       "save"         "photo"        "congress"    
[41] "countries"    "wildlife"     "migratory"    "responsible"  "nations"     
[46] "global"       "seven"        "extinction"   "animals"      "work"        
[51] "protection"   "study"        "animal"       "threatened"   "bodies"      
[56] "dead"         "spooky"       "support"      "good"         "spending"    
[61] "wild"         "spent"        "cmscop"       "actually"     "worked"      
[66] "per"          "cent"    

Un análisis de las interrelaciones entre los términos mas frecuentes da origen a los dos siguientes gráficos de nodos: 

[[https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/termGraph1.png|alt=tg]]
[[https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/termGraph2.png|alt=tg]]

Los gráficos de nodos se han generado para los 12 términos mas frecuentes: 

(freq.terms <- findFreqTerms(tdm, lowfreq = 170))
*  [1] "act"          "endangered"   "help"         "plz"          "protect"     
*  [6] "sign"         "species"      "australia"    "biodiversity" "conservation"
* [11] "worlds"       "loss"                
