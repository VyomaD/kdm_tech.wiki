# Lab_7 A Protege Example - Triplets Ontology
## Question: What you learned in this ICP?
Description:
I have learnt about extracting triplets from three Abstract articles, created readable file and extracted triplets using OPENIE. Based on the triples I created Ontologies of all the three abstract text files. 

## Task 1: Take Three Text Abstract online (news articles, blogs, etc) 
## I worked on three Abstract named as Diversity, Exercises and SeaBacteria taken from articles.
## Links as Follows :
[https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/NewsArticle1](NewsArticle1)
[https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/NewsArticle2](NewsArticle2)
[https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/NewsArticle3](NewsArticle3)


## Question: Screenshot of the GitHub repository for ICP_lab 8
[https://github.com/VyomaD/kdm_tech/tree/main/ICP_lab8](RepoLink)
![RepoScreenshot](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/41.ScreenshotofRepo.png)

## Question: ICP description what was the task you were performing.

## Task 2: Importing Stanza and working on OPENIE library to Extract Triplets based on these dataset
![ImportingStanza](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/1.%20ImportStanza.png)
![InstallingOPENIE](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/2.OpenIE.png)

## Task 3: Extracting Triplets based on these dataset
![ExtractingTripletsFromNewsArticle1](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/3NewsArticle1.png)
![ExtractingTripletsFromNewsArticle2](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/4.NewsArticle2.png)
![ExtractingTripletsFromNewsArticle3](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/5.%20NewsArticle3.png)

## Task 4: Creating ontologies based on three different text triples
## FOR NEWS ARTICLE 1
creating objects and subjects inside entities class 
![creatingObjectAndSubjects](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/9.%20CreatingObjectsAndSubjectsofTriplets.png)
creating object properties based on these subjects and objects
![creatingObjectProperties](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/10.%20CreatingObjectProperties.png)
Creating subclass of association using some keyword
![CreatingSubclassOfAssociation](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/11.%20CreatingSubClassOfAssiociation.png)
creating disjoint for objects
![CreatingDisjointForObject](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/12.%20CreatingDisjointforObject.png)
Creating subclass of term diversity
![creatingTermDiversitySubClass](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/13.%20creatingTermDiversitySubClassOf.png)
Creating domain and ranges for their won group subclass

their_won_group(domain) --> is_largest_as(property) --> diverse(Range)

![TwomaingroupSubclass](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/14.%20TheirOwnGroupSubclassOf.png)
creating domain and ranges of can_mean

term_diversity(domain) --> can_mean(property) --> differentthings(Range)

![domainAndRangesCanMean](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/15.%20CreatingDomainandRangesofCan_mean.png)
creating domain and ranges of is

association(domain) --> is(property) --> stronger for whites than for blacks(Range)

![DomainRangeForIS](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/16.%20domainandRangesforIS.png)
creating domain and ranges of largestof
![domainRangeOflargestOf](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/17.%20DomainandRangesofLArgestAs.png)
creating ontology of diversity
![OntologyofDiversity](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/18.%20CreatingOntologyOfDiversity.png)
creating domain and ranges for term diversity

term_diversity(domain) --> can_refer(property) --> heterogeneity(Range)

![DomainRangeforTermDiversity](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/19.%20DomainRangeforTermDiversity.png)

## List unique Subject, predicates and Objects

Report the Subjects : Asians,Blacks,Whites,Latinos,Their_own_group,we, association

Report the predicates : can mean, can refer, is, is largest of, is stronger for, is stronger than, is strongly associated with, use, view neighbourhoods aas, view neighbourhoods in

Report the Object : addition, conjoint_experiments, desirable, different_things, disagreeing,heterogeneity,neighborhoods,where_largest,whites, more diverse than predominately black neighbourhoods


## FOR NEWS ARTICLE 2
creating objects and subjects inside entities class 
![ObjectEntities](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/20.%20ObjectEntities.png)
creating objects and subjects inside entities class 
![SubjectEntities](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/21.%20SubjectEntities.png)
creating object properties based on these subjects and objects
![creatingObjofSeaBacteria](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/22.%20CreatingObjectsofseaBacteria.png)
creating sublclass of Genus Moritella
![subclassofGenus](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/25.%20CreatingSubclassofGenusMoritella.png)
creating sublclass of MammalianCells
![mamallianSubclass](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/26.%20MammalianCellsSublcass.png)
creating sublclass of Pattern Strategies
![patternStrategies](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/27.%20PatternStrategiesSubclass.png)
creating sublclass of Sea Bacteria
![seaBacteriaSublclass](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/28.%20SeaBacteriaSubclass.png)
creating domain and ranges of assumption

universal bacterial detection(domain) --> is assumption of(property) --> foundation(Range)

![DomainRangeAssumption](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/29.DomainrangesASssumption.png)
creating domain and ranges of contained

sea bacteria(domain) --> contained(property) --> cell wall lipoplogy saccharide structures(Range)

![DomainRangesContained](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/29.domainRangesContained.png)
creating domain and ranges of inflamatory response from

sea bacteria(domain) --> inflamate response from(property) --> mammalian_LPS_receptors(Range)

![domainRangeInflamatoryResponseFrom](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/30.domainRangesInflamatoryResponseFrom.png)
Creating ontology of SeaBacteria
![OntologyofSeaBacteria](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/31.%20OntologySeaBacteria.png)
![ontology for sea bacterial](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/32.%20OntologyForSeabacteria.png)
Creating Mammain Ontology
![mammainOntology](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/33.MammainsOntology.png)

## List unique Subject, predicates and Objects

Report Subjects:  assumption, bacterial detection, genus moritella, lps receptors, patter recognition strategies, sea bacteria, we

Report Objects: bacteria, cell wall lipoply sachharide structures, common constituents of cultuarable microbiodata, deep pacific ocean, foundation, defined locally, defined globally, test of hypothesis

Report Predicates : activated, assumption, be , being identified as, contained, had , determined aas, inflamatory response from, is foundation, recognize, response from, was identified, were cultivated

## FOR NEWS ARTICLE 3
creating objects and subjects inside entities class 
![objectExercises](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/34.%20ObjectofExercise.png)
creating object properties based on these subjects and objects
![PredicatesofExercise](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/35.PredicatesofExercise.png)
Creating subclass of Heath care sensors
![SubclassHealthSensor](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/35.SubclassheathCareSensors.png)
Creating sublclass of aquire
![subclassAcquire](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/36.%20subclassofAquire.png)
creating subclass of we
![sublclassWe](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/37.%20sublcassofWe.png)
creating domain and ranges of propose


we(domain) -->   propose(property) --> network_sensors(Range)

we(domain) -->   propose(property) --> highly_anisotropic_network_composite_sensor(Range)

we(domain) -->   propose(property) --> piezoelectric_network_sensor(Range)

we(domain) -->   propose(property) --> structured_piezoelectric_network_sensor(Range)

we(domain) -->   propose(property) --> kirigami_structured_highly_anisotropic_network_composite_sensor(Range)


![domainRangeofPropose](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/38.DomainandrangesofPropose.png)
creating ontology for exercise
![ontologyforExercise](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/39.OntologyforExercise.png)
creating ontology for subjects
![ontologyforSubject](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/40.OntologyforSubject.png)
creating ontolgy for required class
![ontologyforRequiredClass](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/41.OntologyforRequriedClass.png)

## List unique Subject, predicates and Objects
Report the subjects: avaible wearable heathcare sensors, prevention , we

Report the Objects: exercises, netwrk sensor, piezoelectric network sensor

Report the Predicates: are, propse, requires

## Question: Challenges that you faced.
Faced the challenges defining multiple triplets based on abstract

## Question: Screen shots that show the successful execution of each required step of your code.
![OntologyofDiversity](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/18.%20CreatingOntologyOfDiversity.png)
![DomainRangeforTermDiversity](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/19.%20DomainRangeforTermDiversity.png)
![OntologyofSeaBacteria](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/31.%20OntologySeaBacteria.png)
![ontology for sea bacterial](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/32.%20OntologyForSeabacteria.png)
![mammainOntology](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/33.MammainsOntology.png)
![ontologyforExercise](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/39.OntologyforExercise.png)
![ontologyforSubject](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/40.OntologyforSubject.png)
![ontologyforRequiredClass](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab8/documentation/screenshots/41.OntologyforRequriedClass.png)

Web links:
ontology 1:
http://www.visualdataweb.de/webvowl/#file=ICP8_ontology_diversity.owl
ontology 2:
http://www.visualdataweb.de/webvowl/#file=ICP8_ontology_SeaBacteria.owl
ontology 3:
http://www.visualdataweb.de/webvowl/#file=ICP8_ontology_Exercises.owl


## Question: Video link YouTube. Include the video (url of your YouTube video) of all the tasks that you have performed in the wiki page.
https://www.youtube.com/watch?v=EUZKT_cZK_k