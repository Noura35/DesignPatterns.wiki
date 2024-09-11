1. un **modele de conception** qui consiste à résourdre un probleme qui se produit frequement.

1. offre :

    * une **doc d'une experience éprouvé** de conception.
    * une **identification** + **spécification d'abstractions** qui sont au dessus du niveau des simples _classes_ et _instances_ 
    * une **moyen** de **doc de logiciels**
    * aide à la construction des **logiciels** **complexes** + **hétérogenes** répondant à des propriétés précise. 

 


1. classification:
   1. Creation
-> la maniere dont un objet ou un ensemble d'objet peuvent : **crées , initialisé , configurations**

   1. Structure
-> la maniere dont doit etre **connectés** des objects d'app afin de rendre ces cnx indépendantes** des evolutions future** de l'app 
=>** facile à maintenir**

   1. Comportement
-> comportement d'**interaction** entre objets => gestion des **interactions dynamique** entre des classes et des objets.



1. portée des design pattern 

   1. class :  => relation entre les classes + leurs sous classes   => réutilisation:  **héritage**

   1. object : => relation entre les objets  => réutilisation:  **composition**


1. classificaton **GOF** des design pattern:

    ### 1. Comportement
    #### class
    ###### _interpreter_
    ###### _template method_  

    #### object
    ###### _strategy_
      -> definir une famille de l'algo + encapsuler chaque methode dans un classe + les rendre interchangeable tout en assure que chaque algo   puisse évoluer indépendament de clients qui l'utilise. 

    <img src="https://upload.wikimedia.org/wikipedia/commons/3/39/Strategy_Pattern_in_UML.png" height="300" >

   => l'interface **strategy**  doit avoir **une seule méthode** à implémenter : _interface fonctionnel_

   => **1 seul méthode **dans l'interface + **cardinalité =1**


    ###### _observer_
    ###### _chain of responsability_
    ###### _command_    
    ###### _iterator_
    ###### _mediator_
    ###### _memento_    
    ###### _state_
    ###### _visitor_





    ### 2. Creation
    ####  class
    ###### _factory method_

    ####  object

    ###### _abstract factory_
    ###### _builder_
    ###### _prototype_    
    ###### _singleton_



### 3. Structure
#### class
###### adapter

#### object
###### adapter
###### bridge    
###### composite
###### decorator
###### facade    
###### proxy
###### flyweight



