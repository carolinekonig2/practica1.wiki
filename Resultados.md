# Resultados

## Resultado de la búsqueda de tweets

La búsqueda de tweets ha reuperado un conjunto de 3106 tweets en idioma ingles. El análisis se centra principalmente en el campo 'text' de los tweets. 
El conjunto de tweets esta disponible en formato csv en el fichero 'tweets.csv'.  [tweets_3106]([[https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/tweets.csv]])

## Resultados del parsing del texto
Tras aplicar el parsing del texto a palabras obtenemos una matriz que relaciona palabras y documentos (termDocumentMatix o tdm): 
### Terminos frecuentes
A continuación se listan los términos con frecuencias superior a 40 sobre el tdm generado ((freq.terms <- findFreqTerms(tdm, lowfreq = 40))): 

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
[[https://github.com/carolinekonig2/practica1/blob/master/tweets_3106/termFrequence.png|alt=tf]]


![](/tweets_3106/termFrequence.png)

(freq.terms <- findFreqTerms(tdm, lowfreq = 170))
*  [1] "act"          "endangered"   "help"         "plz"          "protect"     
*  [6] "sign"         "species"      "australia"    "biodiversity" "conservation"
* [11] "worlds"       "loss"         "new"         

## Topic modelling
### Descripción de temas mediante términos

  1.   "endangered, protect, species, help, act, sign, plz, congress, tell, petition" 
1. "biodiversity, conservation, working, views, photo, now, environmental, sustainability, pacific, photos" 
1. "biodiversity, conservation, species, protect, blog, funds, photo, wild, need, lost"                                                                                                                   
1. "protect, species, endangered, must, people, native, wood, detectives, german, planet" 
1. "conservation, species, research, funding, new, s, hunting, saves, proves, invasive"                                                                                                            
1. "conservation, biodiversity, global, spending, loss, new, species, change, study, predicted" 
1. "species, protect, biodiversity, conservation, extinction, chimpanzees, leopards, giraffes, protection, threatened" 
1. "species, protect, need, just, action, habitats, many, read, first, protectwldlife" 
1. "biodiversity, responsible, nations, global, countries, conservation, seven, per, cent, australia" 
1. "species, protect, one, conservation, work, today, bee, bad, ecology, join"                                                                                                         
1. "biodiversity, australia, worlds, loss, offender, secondworst, worst, conservation, conversationedu, auspol"                                                                                                           
1. "conservation, nature, biodiversity, species, views, habitat, sustainable, buy, science, image"                                                                                                              
1. "wildlife, species, protect, new, orangutan, news, environment, great, endangered, forests"                                                                                                             
1. "conservation, species, saving, endangered, dead, spooky, bodies, world, billion, spent"                                                                                                         
1. "conservation, species, migratory, animal, efforts, cmscop, protected, hope, convention, love"  

## Agrupamientos de mensajes (Clustering)

A continuación se muestra una agrupación de los 3106 mensajes mediante clustering con K-means:

* cluster 1: conservation new help protect sign 
*  cluster 2: species endangered new act help
*  cluster 3: biodiversity loss australia worlds new 
*  cluster 4: endangered act protect species sign 
*  cluster 5: protect biodiversity conservation species worlds 
*  cluster 6: australia worlds biodiversity act endangered 
*  cluster 7: biodiversity conservation worlds australia loss 
*  cluster 8: biodiversity conservation loss new help
*  cluster 9: protect species help new act 
*  cluster 10: endangered conservation species act help 
*  cluster 11: species loss australia conservation act
*  cluster 12: species biodiversity conservation new endangered 
*  cluster 13: protect species endangered act help
*  cluster 14: australia biodiversity loss new act 
*  cluster 15: conservation species new help protect 



La carpeta 
c1=172
c2=245
c3=218
c4=212
c5=89
c6=8
c7=55
c8=620
c9=649
c10=154
c11=9 
c12=42
c13=173
c14=33
c15=427