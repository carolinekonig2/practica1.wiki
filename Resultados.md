# Resultados

## Resultado de la búsqueda de tweets

La búsqueda de tweets ha reuperado un conjunto de 3106 tweets en idioma ingles. Nuestro análisis se centra en el campo 'text' de los tweets. 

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

![](/tweets_3106/termFrequence.png)

(freq.terms <- findFreqTerms(tdm, lowfreq = 170))
 [1] "act"          "endangered"   "help"         "plz"          "protect"     
 [6] "sign"         "species"      "australia"    "biodiversity" "conservation"
[11] "worlds"       "loss"         "new"         

## Topic modelling
### Descripción de temas mediante términos

  Topic 1 
                                      "endangered, protect, species, help, act, sign, plz, congress, tell, petition" 
                                                                                                            * Topic 2 
            "biodiversity, conservation, working, views, photo, now, environmental, sustainability, pacific, photos" 
                                                                                                           *  Topic 3 
                                "biodiversity, conservation, species, protect, blog, funds, photo, wild, need, lost" 
                                                                                                            * Topic 4 
                              "protect, species, endangered, must, people, native, wood, detectives, german, planet" 
                                                                                                             * Topic 5 
                                "conservation, species, research, funding, new, s, hunting, saves, proves, invasive" 
                                                                                                             * Topic 6 
                        "conservation, biodiversity, global, spending, loss, new, species, change, study, predicted" 
                                                                                                             * Topic 7 
 "species, protect, biodiversity, conservation, extinction, chimpanzees, leopards, giraffes, protection, threatened" 
                                                                                                             * Topic 8 
                                 "species, protect, need, just, action, habitats, many, read, first, protectwldlife" 
                                                                                                             * Topic 9 
                 "biodiversity, responsible, nations, global, countries, conservation, seven, per, cent, australia" 
                                                                                                           * Topic 10 
                                        "species, protect, one, conservation, work, today, bee, bad, ecology, join" 
                                                                                                          * Topic 11 
        "biodiversity, australia, worlds, loss, offender, secondworst, worst, conservation, conversationedu, auspol" 
                                                                                                           * Topic 12 
                     "conservation, nature, biodiversity, species, views, habitat, sustainable, buy, science, image" 
                                                                                                            * Topic 13 
                         "wildlife, species, protect, new, orangutan, news, environment, great, endangered, forests" 
                                                                                                           * Topic 14 
                           "conservation, species, saving, endangered, dead, spooky, bodies, world, billion, spent" 
                                                                                                           * Topic 15 
                      "conservation, species, migratory, animal, efforts, cmscop, protected, hope, convention, love"  