# <a name="UML">UML Diagrams</a>
## <a name="Player">[Player.java](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/player/Player.java) UML Diagram</a>
![Player UML Diagram](images/UML/Diagrams/player.jpg)

As seen by this UML diagram, the Player class is one of the primary entry points to the Model from the Controller and for presentation 
for the View. This is one of the key points of the design decisions made for this project. With only these 2 classes requiring
the implementation of this it helps to ensure that the amount fo coupling is kept to a minimum in regards to the more indepth functionality.
The AI player child class inherits a large amount of code and provides the logic as well for the execution of it's turn


## <a name="Card">[Card.java](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/card/Card.java) UML Diagram</a>
![Card UML Diagram](images/UML/Diagrams/card.jpg)

The card class provides a similar functionality to the Player class though to a much larger extent. The card class provides one of the main entry points
to the rest of the user fronting functionality to the rest of the application. This does mean that while the Card class is able to benefit from a high degree of
cohesion, it also means that it also suffers from a significant amount of coupling. It should also be noted though that most of the cohesion provided by this class
is via the various children classes that inherit from Card and provide the more specific functionality.

## <a name="Pokemon">[Pokemon.java](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/card/Pokemon.java)</a>
![Pokemon UML Diagram](images/UML/Diagrams/pokemon.jpg)

As another core piece of the functionality, the Pokemon class is well balanced with it depending, and depended upon a roughly even amount of classes. While this does mean that
it is rather highly coupled, it does allow to function as a cutout between the both sides of its dependency chain.

## <a name="Ability">[Ability.java](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/ability/Ability.java)</a>
![Ability UML Diagram](images/UML/Diagrams/Ability.jpg)
The primary way for cards to interact with each other (apart from attaching energy or evolution) is through the usage of abilities found
on pokemon or trainer cards. This is evident with the structuring of the class, with the only objects that it references being the various classes that implement the
effect interface to provide the hooks for the actual application of the effects that are described by the ability

## <a name="Deck">[Deck.java](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/deck/Deck.java)</a>
![Deck UML Diagram](images/UML/Diagrams/Deck.jpg)

This class as seen is rather barebones, with it's primary functionality to simply extend the the card container class which itself is merely a wrapper for cleanlyness
of the code and avoiding storing cards in simple ArrayLists or similar structures. The functionality provided by the deck class is simply to check for the validity of the deck
in a more cohesive manner.

## <a name="cardParser">[CardParser.java](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/utils/CardParser.java)</a>
![CardParser UML Diagram](images/UML/Diagrams/cardParser.jpg)

Provided as an example of the parser classes, one of the aforementioned utility classes that is only called at the beginning of the game to parse the provided input
files that provide the details of the cards contained in the library.

## <a name="Databases">[Databases.java](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/database/Database.java)</a>
![Databases UML Diagram](images/UML/Diagrams/databases.jpg)
