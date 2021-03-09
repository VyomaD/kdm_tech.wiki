# Lab_7 A Protege Example - Pizza Ontology
## Question: What you learned in this ICP?
Description:
I have learnt about using Semantic Web OWL ontologies. Installed Protege on Desktop and created OWL based on Pizza Graph.

## Question: Screenshot of the GitHub repository for ICP_lab 7
![ICP_7Github](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/21.%20ICP_7.png)

## Question: ICP description what was the task you were performing.
1. Downloaded the Protege tool from the following link: http://protege.stanford.edu/.
2. Based on the given tutorial provided in the presentation. I created Pizza Ontology using Protege tool and added all the relations provided in the lab lecture.
#### Create new protege OWL and define following classes 
#### 1. Pizza
#### 2. PizzaBase
#### 3. PizzaTopping
![PizzaOntology](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/1.%20ProtegePizzaOntology.png)

#### Creating subclass of Pizza
![subclassProperty](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/2.%20creatingSubclassofPizza.png)

#### Defining Properties 
(hasIngedientOf and isIngredientOf)
![defineProperty](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/3.definingProperties.png)

#### Creating Disjoint classes
An individual cannot belong to Pizza and PizzaBase or PizzaTopping at the same time. So these sibliings of Pizza will now be mutally disjoint with each other.
hasIngredient: has inverse of "isIngredientOf" and are both transitive.
hasBase : is functional, is Pizza has only one base.
hasTopping: has inverse of "isToppingOf".

![defineInverseProperty](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/4.%20definingInverseProperty.png)
![hasbaseInverseProperty](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/5.%20hasBaseInversePRoperty.png)
![DomainAndRangesHasTopping](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/11.%20DomainsAndRanges(hasTopping).png)
![hasIngredientOf](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/12.%20hasIngredientInverseOf.png)

#### Creating Domains and Ranges

Creating property domain and ranges of hasTopping 

Pizza(domain) --> hasTopping(property) --> pizzaTopping(Range)

Pizza(domain) --> hasBase(property) --> PizzaBase(Range)

![DomainandRange](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/6.%20PropertyDomainandRange.png)

#### Creating Disjoint class of cheese topping --> Disjoint With VeggieTopping
![DisjointclaassofChesseTopping](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/8.%20DisjointClassofCheeseToppping.png)

#### Creating Object property Disjoint class --> Disjoint With isBaseOf,isToppingOf
![ObjectPropertyDisjointclass](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/9.%20ObjectPropertiesDisjointClass.png)

#### Creating functional Property (hasBase : is functional, is Pizza has only one base.)

![functionalPorpertyHasBase](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/10.%20FunctionalPropertyHasbase.png)

#### Specifying Extential Quantifiers for properties

A pizza must have a Base:

(Quantifier), hasBase(property),PizzaBase.

Create subclass of Pizza --> NamedPizza --> MargheritaPizza (subclass of NamedPizza)

(Quantifier), hasTopping(property),MozzarellaTopping

(Quantifier), hasTopping(property),TomatoTopping

![PizzaPropertiesAndSubclasses](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/7.%20PizzaPropertiesandSubclasses.png)
![ExtentialQuantifiers](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/13.%20ExtentialQuantifiersNamedPizza.png)

#### Specifying Universial Quantifiers for closure axioms.
Created VegeterianPizza class as a subclass of Pizza where any Pizza is vegeterianif it has CheeseTopping or a VeggieTopping.

(Quantifier) hasTopping, CheeseTopping

(Quantifier) hasTopping, VeggieTopping

(Universial) hasTopping(ChesseTopping or VeggieTopping)[unionOperator].

![UniversialQuantifiers](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/15.%20UniversalQuantifiersVegetarianPizza.png)

## Based on the above created ontologies , here is the output of WebOWL Pizza Ontology
## PizzaEntity
#### Pizza hasBase PizzaBase and PizzaBase is a base of Pizza

![PizzaEntity](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/17.%20PizzaEntity.png)

Task 1:

Report the entities : Pizza,PizzaBase

Task 2:

Report the predicates : hasBase, isBaseOf

Task 3:

Report the triplets

Pizza --> hasBase --> PizzaBase 

PizzaBase --> isBaseOf --> Pizza (Inverse Property) 


![PizzaBaseEntity](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/16.PizzaBaseEntity.png)

Task 1:

Report the entities : PizzaBase, PizzaSauce

Task 2:

Report the predicates : hasSauce, isSauceOf

Task 3:

Report the triplets

PizzaBase --> hasSauce --> PizzaSauce 

PizzaSauce --> isSauceOf --> PizzaBase (Inverse Property) 


Task 1:

Report the entities : PizzaSauce, BBQSauce, MarinaraSauce, NoSauce

Task 2:

Report the predicates : hasA

Task 3:

Report the triplets

PizzaSauce --> hasA --> NoSauce 

PizzaSauce --> hasA --> MarinaraSauce 

PizzaSauce --> hasA --> BBQSauce 


![CheeseToppingEntity](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/18.%20CheeseToppingEntity.png)

Task 1:

Report the entities : MargheritaPizza, TomatoTopping

Task 2:

Report the predicates : hasTopping, isToppingOf

Task 3:

Report the triplets

MargheritaPizza --> hasTopping --> TomatoTopping 

TomatoTopping --> isToppingOf --> MargheritaPizza 


![VeggieToppingEntity](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/19.%20VeggieToppingEntity.png)

Task 1:

Report the entities : VegetarianPizza, VeggieTopping, OliveTopping, PepperTopping

Task 2:

Report the predicates : hasTopping, isToppingOf, isTypeOf

Task 3:

Report the triplets

VegetarianPizza --> hasTopping --> VeggieTopping 

VeggieTopping --> isToppingOf --> VegetarianPizza 

OliveTopping --> isTypeOf --> VeggieTopping

PepperTopping --> isTypeOf --> VeggieTopping


![PizzaOntologyProperty](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/20.%20PizzaOntologyProperties.png)

Displayed Pizza Ontology using VOWL (http://www.visualdataweb.de/webvowl/)

http://www.visualdataweb.de/webvowl/#file=pizzaOntology.owl

![PizzaOntology](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/14.%20PizzaOntology.png)


## Question: Challenges that you faced.
No challenges Faced

## Question: Screen shots that show the successful execution of each required step of your code.
![PizzaBaseEntity](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/16.PizzaBaseEntity.png)
![CheeseToppingEntity](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/18.%20CheeseToppingEntity.png)
![VeggieToppingEntity](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/19.%20VeggieToppingEntity.png)
![PizzaOntologyProperty](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/20.%20PizzaOntologyProperties.png)
![PizzaOntology](https://github.com/VyomaD/kdm_tech/blob/main/ICP_lab7/documentation/screenshots/14.%20PizzaOntology.png)

## Question: Video link YouTube. Include the video (url of your YouTube video) of all the tasks that you have performed in the wiki page.
https://www.youtube.com/watch?v=mLgUQrHK_yc