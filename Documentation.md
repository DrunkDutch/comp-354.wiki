![My Unicorn](images/logo.png)
# Pokemon Trading Card Game
Project Members:
- Caio Paiva
- Devin Mens
- Tarik Abou-Saddik
- Jarrett Werner
- James Friess
- Jing Jun
- Connor Gibson
- Anthony Dubois

# <a name="TOC">Table of Contents</a>
-[Roles](#Roles)
-[Compiling and Running](#Compiling)
-[Contributing to the Project](#Contributing)
-[Introduction](#Introduction)
-[Requirements](#Requirements)
-[Use Cases](#UseCases)
-[Architecture](#Architecture)
-[GUI Decisions](#GUI)
-[UML Diagrams](#UML)
-[Sequence Diagrams](#SequenceDiagrams)
-[Scoping and Cost Analysis](#Scoping)
-[Deployment](#Deployment)
-[Development Environment](#Development)
-[Domain Model](#Domain)
-[Implemented Cards](#ImplementedCards)
-[Implemented Abilities](#ImplementedAbilities)
-[Appendix](#Appendix)


# <a name="Roles">Roles</a>
Person | Roles
-------|-------
Devin Mens | Architect, Documentation, Coding, Testing, CI
Jarrett Werner | Coding, GUI Design, User Stories, Testing
James Fries | Coding, User Stories, Testing
Jing Jun | Coding, User Stories, Testing
Connor Gibson | Coding, Requirements, User Stories, Testing
Tarik Abou-Saddik | Coding, Requirements, User Stories, Testing
Caio Paiva | Requirements, Scoping, User Stories, Coding, Documentation, Testing
Anthony Dubois | Coding

[To Table of Contents](#TOC)


# <a name="Compiling">Compiling and running</a>
### To compile the program you will need:
- Java 8 or later.
- Maven installed
### Command to compile:
`mvn package`
### Running
Open the generated jar inside the `./target` folder.

# <a name="Contributing"> Contributing to the project</a>
### Importing to Eclipse
- On Eclipse, select **File > Import Project > Existing Maven Project** and select the folder where the Repo is located.
- If necessary, configure the build path so that the source location is pointed to `src/main/java`

[To Table of Contents](#TOC)

# <a name="Introduction">Introduction</a>

## Purpose
The purpose of this document is to provide an architectural overview of the various aspects of
the Pokeno applications via different perspectives and the usage of UML and sequential diagrams.
This document will detail the various elements of the development of this program using the
Rational Unified Process over the course of the Inception and first half of the Elaboration stages.

[To Table of Contents](#TOC)

## Constraints and Goals
* Must be provided as implemented entirely in the Java programming language
* Provide the capability to play against a simple AI opponent
* Must provide a GUI for interaction supporting mouse based input
* Must be able to parse provided data files in a dynamic matter to handle changes to data

[To Table of Contents](#TOC)



# <a name="Requirements">Requirements</a>

## <a name="REQ01">REQ01</a> - As a player, I would like to load a deck, so that I can start a game
[Github Issue Link](https://github.com/DrunkDutch/comp-354/issues/2
)

Acceptance Criteria:
* Each deck must have exactly 60 cards
* You may have at most 4 of any card that is not of type:energy
* Each deck must have at least one type:pokemon card

Test Cases:

Test Name | Input | Output | Passing | Source |
-----|------------|---------|-------|---------|
Test Deck Creation | Card File, Abilities File | Deck | Yes | [DeckCreatorTest.java](https://github.com/DrunkDutch/comp-354/blob/master/src/test/java/com/dmens/pokeno/UtilsTest/DeckCreatorTest.java)

## <a name="REQ01.1">REQ01.1</a> - Parsing the cards
[Github issue link](https://github.com/DrunkDutch/comp-354/issues/3)

Acceptance Criteria:
* Unsupported cards become colourless energy

Test Cases:

Test Name | Input | Output | Passing | Source |
-----|------------|---------|-------|---------|
Test Card Passing | Card File | Card | Yes |[CardParserTest.java](https://github.com/DrunkDutch/comp-354/blob/master/src/test/java/com/dmens/pokeno/UtilsTest/CardParserTest.java)

## <a name="REQ01.2">REQ01.2</a> - Parsing Abilities
[Github issue link](https://github.com/DrunkDutch/comp-354/issues/4)

Acceptance Criteria:
* The abilities of the support pokemon should always be parsable

Test Cases:

Test Name | Input | Output | Passing | Source |
-----|------------|---------|-------|---------|
Test Ability Parsing | Abilities File | Ability | Yes | [AbilityParserTest.java](https://github.com/DrunkDutch/comp-354/blob/master/src/test/java/com/dmens/pokeno/UtilsTest/AbilityParserTest.java)

## <a name="REQ02">REQ02</a> - As a player, I would like to see a board, so that I can play the game
[Github issue link](https://github.com/DrunkDutch/comp-354/issues/5)

Acceptance Criteria:
* The user is able to see active pokemon

## <a name="REQ03">REQ03</a> - As a player, I would like to start a game with a hand of cards, so that I can start a match
[Github issue link](https://github.com/DrunkDutch/comp-354/issues/11)

Acceptance Criteria:
* See [REQ01- As a player, I would like to load a deck, so that I can start a game](#REQ01)
* Hand must have at least 1 playable pokemon
* If hand does not have a valid pokemon, apply mulligans until hand is valid(See [UC04](#UC04))

Test Cases:
Test Name | Input | Output | Passing | Source |
-----|------------|---------|-------|---------|
Test Board Visible |  | Viewable Board | Yes | 
[CreateGameTest.java](https://github.com/DrunkDutch/comp-354/blob/master/src/test/java/com/dmens/pokeno/system/CreateGameTest.java)
## <a name="REQ03.1">REQ03.1</a> - As a player, I would like to draw cards from the deck, so that I can place them in my hand or on the board


Acceptance Criteria:
* A player automatically draws a card from their deck at the beginning of each turn
* Effects and cards that which are supposed to draw cards draw cards from the deck properly

Test Cases:

Test Name | Input | Output | Passing | Source |
-----|------------|---------|-------|---------|
testMuliggans | Deck | Valid Hand | Yes | [PlayerTest.java](https://github.com/DrunkDutch/comp-354/blob/master/src/test/java/com/dmens/pokeno/PlayerTest/PlayerTest.java)

## <a name="REQ03.2">REQ03.2</a> - As a player, I want to be able to place cards as rewards, so that I can receive them when I win a battle

Acceptance Criteria:
* There are 6 reward cards available for each player at game start
* When a Pokemon is defeated the player that defeated them draws a reward card

Test Cases:

Test Name | Input | Output | Passing | Source |
-----|------------|---------|-------|---------|
testSetupRewards | Player | Rewards Populated | Yes | [PlayerTest.java](https://github.com/DrunkDutch/comp-354/blob/master/src/test/java/com/dmens/pokeno/PlayerTest/PlayerTest.java)


## <a name="REQ04">REQ04</a> - The program will run on any computer with the most recent version of Java installed

Acceptance Criteria:
* [REQ02](#REQ02)
* If the program is launched on a computer with an up to date version of Java a board must appear and a game must start ([See UC02](#UC02))

[To Table of Contents](#TOC)

# <a name="UseCases">Use Cases</a>

## <a name="UC01">UC01</a> - Choosing a deck of cards to start the game

This Use Case describes the process by which players choose a deck from a list provided by the UI to battle.

__Actors__ 

Any player

__Priority__

High

__Status__

[Completed](https://github.com/DrunkDutch/comp-354/issues/55)

__Pre-Conditions__
* [REQ01](#REQ01)
* [REQ02](#REQ02)

__Flow of Events__

1. Use case starts when player opens the application
1. The program will read the deck files and generate playable decks accordingly
1. The player will see the decks on the screen and will be prompted to choose one
1. After they have chosen the opposing player (AI) will choose its deck
1. The Graphical User Interface (GUI) will then change the show to the game's board
1. End of Use case

__Alternative Flow of Events__

None

__Scenarios__
* Corrupted deck files

__Subsequent Use Cases__
* [UC02 - Start Game](#UC02)

## <a name="UC02">UC02</a> - Start Game

This use case describes the process the game will follow in order to start a new game, up until the players can perform their first turn

__Actors__

All players

__Priority__

High

__Status__

[Completed](https://github.com/DrunkDutch/comp-354/issues/11)

__Pre-Conditions__
* [UC01](#UC01)

__Flow of Events__
1. The use case begins right after the player chooses their deck
1. The decks are shuffled
1. Each player draws 7 cards from the deck
    1. See [UC04](#UC04)
1. If the hand given to the player has one or more playable Pokemon
    1. Prompt the player to select an active Pokemon [UC03](#UC03)
1. Else, if the hand given does not contain a playable Pokemon
    1. Start mulligans until the player has at least one playable Pokemon [UC04](#UC04)
1. 6 cards are selects as rewards [Github issue](https://github.com/DrunkDutch/comp-354/issues/13)
1. The order in which the players will play will be decided by a coin flip, where the winning player will start the game
1. End of Use case

__Alternative Flow of Events__

None

__Scenarios__
* [UC04 - Mulligans](#UC04)

__Subsequent Use Cases__
* [UC05 - Normal Turn](#UC05)

## <a name="UC03">UC03</a> - Selecting a Pokemon from the hand

This Use case defines the process of selecting a pokemon in the player’s hand and putting that
pokemon on the game board. Either as an active pokemon or a benched one.

__Actors__

All Players

__Priority__

High

__Status__

Completed

__Pre-Conditions__
* [UC02](#UC02)
* [UC05](#UC05)

__Flow of Events__
1. Use case starts when a player starts their turn
1. The player selects the pokemon they would like to play
1. If there is a space on the bench then place pokemon on the bench
1. Use case ends when the pokemon is on the bench

__Alternative Flow of Events__
1. Alternative flow starts at the beginning of the game
1. Player must have at least one playable pokemon in hand ([See REQ03](#REQ03))
1. Player selects pokemon from hand and puts pokemon in active spot
1. Use case ends when player has an active pokemon

__Scenarios__
* User tries to place pokemon in a full bench

__Subsequent Use Cases__
*[UC05 - Normal Turn](#UC05)

## <a name="UC04">UC04</a> - Mulligans

This Use case defines the scenario where a player gets a initial hand that has no playable
pokemon.

__Actors__

All players

__Priority__

Medium

__Status__

Completed

__Pre-Conditions__
* [UC02 - Start Game](#UC02)

__Flow of Events__
1. Use case starts when a player starts the game with a hand that has no playable pokemon
1. The Player puts their cards back on their deck, reshuffles and draws a new hand
1. If both players have invalid hands, both perform step 2 and restart the starting phase. Otherwise, the player who did not redraw may draw 1 additional card
1. If the hand drawn still does not have a playable Pokemon, go back to step 2
1. Use case ends when both players have a valid hand

__Alternative Flow of Events__

None

__Scenarios__
* Mulligans happen multiple times

__Subsequent Use Cases__
* [UC05 - Normal Turn](#UC05)

## <a name="UC05">UC05</a> - Normal Turn

This Use case defines the process of playing a turn during a pokemon match

__Actors__

All players

__Priority__

High

__Status__

In Progress

__Pre-Conditions__
* [UC03 - Selecting a Pokemon from the hand](#UC03)

__Flow of Events__
1. Use case begins when it is the player's turn
1. User draws a card from the deck
1. If player wants to play a pokemon
    1. See [UC03 - Selecting a Pokemon from the hand](#UC03)
1. If player wants to place an energy card
    1. See [UC06 - Playing an energy card](#UC06)
1. If user wants to retreat pokemon
    1. See [UC07 - Retreating an active pokemon](#UC07)
1. If player wants to attack
    1. See [UC08 - Attacking the enemy](#UC08)
1. Use case ends when player attacks or presses the end turn button

__Alternative Flow of Events__

None

__Scenarios__

None

__Subsequent Use Cases__


## <a name="UC06">UC06</a> - Playing an energy card

This Use case defines the process of placing an energy card on an active or benched pokemon

__Actors__

All players

__Priority__

High

__Status__

Completed

__Pre-Conditions__
* [UC05 - Normal Turn](#UC05)
* No other instances of this use case this turn

__Flow of Events__
1. Use case begins when the player decides to play an energy card
1. Player selects energy to place
1. Player selects a Pokemon from those available in the prompt to attach the energy to
1. Use case ends when the energy is attached to the player's target

__Alternative Flow of Events__

None

__Subsequent Use Cases__

None

## <a name="UC07">UC07</a> - Retreating an active pokemon

This Use case defines the process of swapping an active pokemon with a benched pokemon using the Retreat ability

__Actors__

All players

__Priority__

High

__Status__

In-Progress

__Pre-Conditions__
* [UC05 - Normal Turn](#UC05)

__Flow of Events__
1. Use case starts when the player decides to retreat an active pokemon
1. Player selects active pokemon and chooses the retreat option
1. Player pays cost to retreat in energy as defined by the active pokemon
1. Pokemon loses the "payed" energy and is replaced by another pokemon on the bench
1. Use case ends once the former active pokemon is on the bench and the new active pokemon is in play

__Alternative Flow of Events__

None

__Scenarios__
* Bench is empty
* Not enough energy to pay retreat cost

__Subsequent Use Cases__

None

## <a name="UC08">UC08</a> - Attacking the enemy

This Use case defines the process of attacking the opposing active Pokemon

__Actors__

All Players

__Priority__

High

__Status__

In-Progress

__Pre-Conditions__
* [UC05 - Normal Turn](#UC05)
* [UC06 - Playing an energy card](#UC06)

__Flow of Events__
1. Use case begins when a player decides to attack and the associated cost to attack is met
1. Player chooses which attack to use from the Pokemon's ability set
1. Pokemon attacks the other player's active Pokemon, applying the effects of the ability appropriately
1. If damage is applied to other Pokemon, their damage counters are incremented
1. If the amount of damage on the target Pokemon is larger than its hitpoints it faints
    1. See [UC09 - Winning a battle](#UC09)
1. Any non-damage effects and statuses are applied to the targets
1. Player's turn ends
1. End of Use case

__Alternative Flow of Events__

None

__Scenarios__
* Pokemon is under some sort of effect(Sleep, Paralyzed, etc...)
* Not enough energy to use desired attack

__Subsequent Use Cases__
* [UC05 - Normal Turn](#UC05)


## <a name="UC09">UC09</a> - Winning a battle

This Use case defines the process of defeating your opponent, seeing them driven before you and hearing the 
lamentations of their women

__Actors__

All players

__Priority__

Medium

__Status__

Completed

__Pre-Conditions__
* [UC08 - Attacking the enemy](#UC08)

__Flow of Events__
1. Use case starts when the player attacks an enemy pokemon and the total damage taken surpasses their
hit points
1. The target pokemon faints and is removed from the game
    1. If opponent has no benched pokemon , end use case with current player winning
1. Winning player gets a reward
    1. If this is last reward card, end use case with current player winning
    
__Alternative Flow of Events__

None

__Scenarios__

None

__Subsequent Use Cases__

None
    
[To Table of Contents](#TOC)

# <a name="Architecture">Architecture</a>
The architecture of this application is based around a standard MVC design with a high level of abstraction surrounding 
the Model aspect with unitary [View](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/view/GameBoard.java) and 
[GameController](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/controller/GameController.java)
implementation. Surrounding these core modules is a halo of supporting and utility classes associated primarily with the 
various Models and not directly associated with the primary architecture decisions.

As will be shown in the UML diagrams shown on this page and elsewhere in this document, the primary components of the Model
section are the [Player class](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/player/Player.java)
 and the [Card class](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/card/Card.java) via the 
 inheriting [Pokemon class](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/card/Pokemon.java)
 
 From these modules it can be seen that all functionality flows through these classes to be accessed by the user via the 
 [Gameboard.java](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/view/GameBoard.java)
 class. This is best shown via the package diagram included directly below, with the vast majority of inter-package dependencies within 
 the project having the [Card package](https://github.com/DrunkDutch/comp-354/tree/master/src/main/java/com/dmens/pokeno/card) as one of the participants
![Package-Diagram](images/UML/Diagrams/package.png)

Some of the key functionality described above is the plethora of [effects](https://github.com/DrunkDutch/comp-354/tree/master/src/main/java/com/dmens/pokeno/effect) and [abilities](https://github.com/DrunkDutch/comp-354/tree/master/src/main/java/com/dmens/pokeno/ability) that are at hand for the user via the various Pokemon and Trainer cards.
These are further abstracted as various abilities are merely carrier devices for the various effects that are implemented in the game. They are implemented in a manner that allows for the
cards with said abilities and effects to be able to do so with a low degree of coupling. This ensures that the implementations of the various
aspects can be done in a manner that is at the very least somewhat independent of each other. This high level of abstraction also helps with the functionality provided by the utility classes described
below. This is done using the flexibility provided by polymorphism and inheritance which are provided by the Java language.

Surrounding these primary modules are the various classes found in the [Utils](https://github.com/DrunkDutch/comp-354/tree/master/src/main/java/com/dmens/pokeno/utils) and [Database](https://github.com/DrunkDutch/comp-354/tree/master/src/main/java/com/dmens/pokeno/database) packages.
These packages deal almost entirely with aiding in the initial setup of the game and most importantly with the creation and population
of the decks used by the players in the game.

The usage of this level of abstraction in regards to the initial setup and deck creation is important since it deals with the parsing
of user provided input. For security reasons it is always best to sanitize and filter user input to ensure that no 
un-towards data is provided either knowingly or otherwise (See the common threat of SQL injections and other forms of hostile user input).
This level of abstraction also allows for a level of transparency between the implementation of the cards and the formatting that their descriptions are provided with.

This high level of abstraction does present some risk factors though in regards to dealing with cascading errors that propagate
when updated methods and attributes are not properly referenced in the depending classes. This can potentially cause either compile time or run-time errors. These range from non-compilation to 
errors similar to forgetting to "carry a 1" so to speak which are similar to the basic arithmetic error that can lead to being off by
orders of magnitudes.

This separation of functionality means that apart from the [Randomizer class](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/utils/Randomizer.java), these functionalities contained in the above
mentioned classes can be seen as existing as "fire & forget" code, which are used uniquely at start-up and then never referenced again.

In regards to the actual structure of the parsing and creation of the cards and decks it is split into 2 subgroupings of code.
The first grouping which deals with the actual parsing of the line entries in the 2 source files provides the descriptors for the various
cards and abilities. The second part of the utility functionality deals with the actual creation of the instances of the cards and abilities
as parsed by the first part of the parser functionality. They are also stored within the various database classes before being handed off to the deck instances assigned to the players.

[To Table of Contents](#TOC)

# <a name="GUI">GUI Decisions</a>

The majority of the decisions made for the GUI are made to save screen real-estate. It is easy for
the screen to get cluttered if there is too much information available at the same time, so the GUI
was designed as to only show the information needed by the player at any given point.
Any information that does not need to be shown graphically is shown as a counter. This makes it
easy to use as well as takes up a small amount of space. It’s easier for a player to look at a
number as opposed to counting a number of facedown cards.
This is why the reward cards stacks, decks and discard piles are shown as values.

The player’s hand and the benches are also shown in a reduced format. This is to save space and
avoid clutter. If every card was shown in full at the same time it would not only use up a large
amount of space on the screen but it would be very cluttered and easy to lose track of. The cards
being shown as names allow the player to easily look through the cards in their hand and on the
benches without getting lost. Hovering over the names shows the full information of that card so
no information is lost to this method.

Functions that require the player to pick a target use a pop-up notification. When the user selects the card they want to play or the ability that they want to use, if it requires target selection a separate window appears over the standard GUI. This window contains buttons denoting the different possible targets. This pop-up window is used for clarity. By creating a separate window it notifies the user that they must select a target. This helps avoid accidental target selections. If a user didn't realize that they had to select a target they might attack or attach energy to the wrong Pokemon. The pop-up has extra text which confirms what the user wants to do and gives them a clear way to select a target.

There are also simpler pop-up notifications which are used when it is important for the user to know something specific. For example when a Pokemon becomes effected by a status effect a pop-up appears. This is to make sure that the user understands what has happened. The game board has labels which remind the player if Pokemon are currently affected by a status effect but when they are affected for the first time or when the effect wears off a pop-up is used to notify them. This helps avoid mistakes such as a Player attempting to attack with a sleeping Pokemon because they didn't notice it fell asleep. Pop-ups aren't used for very common effects like damage. This would result in unnecessary clutter on the screen. Damage happens almost every turn so the player will be used to checking for it in it's area on the screen.

The two active Pokémon are shown in full because they are important to almost all of the
decisions being made by the player. When the player is deciding what card to play, and which
attack to use their decision will usually be based on the state of the two active Pokémon. If they
had to click on or hover over the active Pokémon separately it would take extra time and could
enable the player to make mistakes if they misremember a value or ability. This way the player
can take in the entire board without impediment.

[To Table of Contents](#TOC)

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


[To Table of Contents](#TOC)

# <a name="SequenceDiagrams">Sequence Diagrams</a>
## Attacking a Pokemon
![Use Ability Sequence Diagram](images/SequenceDiagrams/Use%20Pokemon%20Ability.png)

## Retreating a Pokemon
![Use Retreat Sequence Diagram](images/SequenceDiagrams/RetreatPokemon.png)

## Evolving a Pokemon
![Use Evolve Sequence Diagram](images/SequenceDiagrams/Evolve%20Pokemon.png)


[To Table of Contents](#TOC)

# <a name="Scoping">Scoping and Cost Analysis</a>
### Feedback Following First Deliverable

At the start of this second iteration, we were initially keen on trying to implement all the Pokemon cards into our second deliverable. However, two weeks into development, we realized that certain sections of our code needed major refactoring. Specifically, Caio Paiva took it upon himself to revisit the Utilities section of our code and focused on dividing the main Parser class we had in the first iteration into two separate classes: AbilityParser.java and CardParser.java.
This proved useful as it made our parser code more modular and less of a hassle for future refactoring. 

Following this, Caio also focused rehabilitating the main Driver.java class that we had previously and refactored it into the GameController.java class that we have now. This was necessary as it more clearly defined the MVC inspired architecture that we professed in our previous build, but made it more apparent. 

Overall, we spent a majority of the weeks we had up until the second deliverable refactoring a great majority of our codebase, as it would only help us further on down the road into development of the third iteration. That being said, focuses shifted and and sacrifices in terms of functionality had to be made. The following sections describes the concessions we had to make in greater detail. 


[To Table of Contents](#TOC)

### Implementing Pokemon Cards 

One of our original goals for the second iteration was to try and implement the majority of the Pokemon cards we had left out from the first iteration. Although we were able to add 10 more Pokemon to the list, bringing up our total to 22 implemented Pokemon, we are still missing quite a few. Considering that we spent a great deal of effort refactoring our code, effectively re-doing a great deal of our codebase, we kept getting closer and closer to the realization that implementing all Pokemon cards would not be an option and that we had to instead focus on just making sure that we had already implemented more or less worked. 

### Implementing All Abilities

Going hand in hand with implementing Pokemon cards, we were unable to implement some complex abilities due to time constraints. In essence, a great many of the complex abilities that would have taken a week to implement properly were left aside (which in turn halted the implementation of some of the Pokemon cards). Although we were able to implement some abilities and conditions on certain Pokemon (e.g. Espurr and the asleep condition), these implementations are also not completely operational, as they are affected some slight bugs that fail to meet some acceptance criteria for the Pokemon TCG game. 


[To Table of Contents](#TOC)


# <a name="Deployment">Deployment</a>

The application is deployed as a single all-containing executable JAR file for usage with the latest
version of the Java 8 JRE. Source code is provided as a Maven project within a git repository
requiring at least Maven 3 or later and the Java 8 JDK. Compiling from source code is done by
using any Maven lifecycle command that include the Package stage and can be executed from
the command line from the root folder of the repository using “mvn package” or via built in support for Maven in your IDE of choice. If testing of source code is desired it can be run via the
root folder using “mvn test” or later lifecycle stages. If IDE support is also required, the tests are
written using the JUnit test framework and should be runnable using most mainstream IDE’s
built-in JUnit runner functionality

*NOTICE* PLEASE NOTE THAT THE PATH TO THE REPOSITORY AND/OR JAR FILE MUST
NOT CONTAIN SPACES, THIS CAUSES ISSUES WITH FILE LOCATION AND MIGHT CAUSE
ERRORS!*

## Folder Hierarchy

### Source Code

![Folder-Hierarchy](images/folder-src.png)


### Test Code
![Test-Hierarchy](images/folder-test.png)

It should be noted though that all regression tests are contained in a regression package under com.dmens.pokeno
All other tests are currently located in a package with the src equivalent package name appended with "Test"


### Input File Format

Any deck that the user wishes to add to the game must be placed in the resources/data/decks/ folder as shown in the above picture with the following format

* Filename: $DECKNAME.txt
* Each card in the deck represented with it's line number from the cards.txt file found in resources/data/
    * Each instance of a card must have it's own entry in the deck list
    
Once the new deck is added to the folder location the game must be repackaged using the 

`mvn clean package`
 
from the root folder of the game distribution


[To Table of Contents](#TOC)

# <a name="Development">Development</a>
## Continuous Integration Environment

With the usage of a public Github repository, we were able to take advantage of the various public options in regards to various tools to aid in the development of the application

The decision was made to use the Continuous Integration suite provided by [CircleCi](https://circleci.com/).
This suite allows for seamless integration with the repository, with builds triggered for each commit to any branch.
This is done with little to no configuration. The only configuration required in this case being some minor information regarding test artifacts for some brief overview information.

Execution of the automated tests is done automatically and in a very solid and isolated environment to ensure repeatability and prevent cross build environment contamination.

Each build is executed in an Linux Container using the 14.04 release of the Ubuntu distribution running on the CircleCI cluster. From this point the repository is pulled and the maven dependencies downloaded before taking the container offline in regards to maven to ensure no possible outside interaction.
After this is completed with success the `mvn integration-tests` command is executed to compile the project and execute all the tests that are located within the target folder configured for maven test executions.

After the tests are completed the container copies over all test artifacts as specified in the circle.yml configuration file that is placed at the root of the repository and contains any configuration referenced above. These artifacts are then parsed to provide some brief overview information to be presented at the top of the build execution page.

In the case of failed builds or fixed builds, CircleCI sends a notification to the team's Slack channel to provide rapid feedback to the team and ensure that broken builds are fixed as soon as possible

[To Table of Contents](#TOC)

# <a name="Domain">Domain Model</a>
- Card
- Board
- Player
- Pokemon
- Energy
- Trainer Card
- Battle
- Deck
- Hand
- Rewards
- Graveyard
- Bench
- Ability
- Effect
- Cost

[To Table of Contents](#TOC)

# <a name="ImplementedCards">Implemented Cards</a>
| ID | Name  | Type  | Category  | [[Abilities|Implemented-Abilities-Table]]   | Implemented?  |
|---|---|---|---|---|---|
| 1  | Glameow  | Pokemon  | Basic  | 1, 2  | ❌   |
| 2  | Pikachu Libre  | Pokemon  | Basic    | 3, 4  | ✅  |
| 3  | Pikachu  | Pokemon  | Basic    | 5, 6  | ✅  |
| 4  | Raichu  |Pokemon   | Stage 1 (Pikachu)  | 7, 8  | ❌  |
| 5  | Shellder  | Pokemon  | Basic    | 9  | ✅  |
| 6  | Seaking  | Pokemon  | Stage 1 (Goldeen)  | 10, 11  | ❌  |
| 7  | Goldeen  | Pokemon  | Basic    | 12  | ✅  |
|8   | Frogadier  | Pokemon  | Stage 1 (Froakie) |  13 | ❌  |
| 9  | Froakie  | Pokemon  | Basic    | 14  | ✅ |
| 10  | Cloyster  | Pokemon  | Stage 1 (Shellder)  | 15, 16  | ❌  |
| 11  | Suicune  | Pokemon  | Basic    | 17, 18  | ✅  |
| 12  | Swanna  | Pokemon  | Stage 1 (Ducklett)  | 19, 20  | ✅  |
| 13  | Ducklett  | Pokemon  | Basic    | 21  | ✅  |
| 14  | Purugly  | Pokemon  | Stage 1  |22, 23   | ❌  |
| 15  | Manectric  | Pokemon  | Stage 1  | 24, 25  | ❌  |
| 16  | Electrike  | Pokemon  | Basic    | 26  | ✅  |
| 17  | Electivire  | Pokemon  | Stage 1 (Electrike)  | 27, 28  |✅   |
| 18  | Electabuzz  | Pokemon  | Basic    | 29  | ✅  |
| 19  | Helioptile  | Pokemon  | Basic    | 14, 30  | ❌  |
| 20  | Tierno  | trainer    | supporter  |  31 | ✅  |
| 21  | Potion | trainer    | item  |  32 | ✅  |
| 22  | Misty's Determination  | trainer    | supporter    | 33  | ❌  |
| 23  | Pokémon Center Lady  | trainer  | supporter  | 34  |  ❌ |
| 24  |  Clemont | trainer  |  supporter |  35 | ❌  |
| 25  | Lightning  | energy  | Lightning  |   | ✅  |
| 26  | Water  | energy  | Water  |   | ✅  |
| 27  | #  |  # |  # | #  | #  |
| 28  | Meowstic  | pokemon  | stage-one(Espurr)  |  36,37 | ❌  |
| 29  | Jynx  | pokemon  | basic  | 38  | ❌  |
| 30  | Jirachi | pokemon  | basic  | 39,40  |  ❌ |
| 31  | Meowth  | pokemon  | basic  | 41  | ❌  |
| 32  | Meowth  | pokemon  | basic  | 42  | ❌  |
| 33  | Machop  | pokemon  |  basic | 43  | ✅  |
| 34  | Doduo  | pokemon  |  basic | 44,45  | ❌  |
| 35  | Dodrio  | pokemon  | stage-one(Doduo)  |  46 | ❌  |
| 36  |  Geodude | pokemon  |  basic | 47,48  | ❌  |
| 37  |  Zubat | pokemon  | basic  | 49  |  ✅ |
| 38  |  Haunter | pokemon  | stage-one(Gastly)  | 50  | ❌  |
| 39  |  Gastly | pokemon  | basic  | 51  | ❌  |
| 40  |  Diglett | pokemon  | basic  | 52,53 | ❌  |
| 41  |  Dugtrio | pokemon  | stage-one(Diglett)  | 54,55  | ❌  |
| 42  |  # | #  |  # | #  | #  |
| 43  |  Slowpoke | pokemon  | basic  | 57,58  | ❌  |
| 44  | Hitmonlee  | pokemon  | basic  | 59,60  |  ❌ |
| 45  | Hitmonchan  | pokemon  | basic  | 61,62  |✅ |
| 46  | Machoke  |  pokemon | stage-one(Machop)  | 63  | ✅  |
| 47  |  Espurr | pokemon  |  basic | 64  | ✅  |
| 48  |  Persian |  pokemon | stage-one(Meowth)  | 65,66  | ❌  |
| 49  | Floral Crown  | trainer  |  item | 67  | ❌  |
| 50  |  Poké Ball | trainer  | item  |  68 |  ❌ |
| 51  | Shauna  | trainer  |  supporter | 69  | ❌  |
| 52  |  Pokémon Fan Club | trainer  |  supporter   | 70 | ❌   |
| 53  | Switch  |  trainer | item  | 71  |  ❌ |
| 54  |  Energy Switch | trainer  | item  | 72  | ❌  |
| 55  | Red Card  | trainer  | item  |  73 | ❌   |
| 56  | Wally  | trainer  | supporter  | 74  |  ❌ |
| 57  | Fight  | energy  |  fight |   | ✅  |
| 58  | Psychic | energy | psychic  |   | ✅  |

### Total Number of Cards Implemented: 22 


[To Table of Contents](#TOC)

# <a name="ImplementedAbilities">Implemented Abilities</a>
| ID  | Name  | Effect  | Target  | Value  |  Implemented |
|---|---|---|---|---|---|
| 1  | Act Cute  | Deck  | them  | 1  | ❌  |
| 2  | Scratch  | Damage  | opponent-active  |  20 |  ✅ |
| 3  | Quick Attack  | Damage/Condition  |  opponent-active | 10/30  | ❌ |
| 4  | Flying Elekick| Damage  | opponent-active  |  20 |  ✅ |
| 5  | Nuzzle  | Condition Flip status  |  opponent-active |     | ❌ |
| 6  | Quick Attack  | Flip-status  |  opponent-active |     | ❌ |
| 7  | Circle Circuit  | Damage*  | opponent-active  | 20+  |  ❌ |
| 8  | Thunderbolt  | Damage + Deenergyse  | opponent-active  |  100 | ❌  |
| 9  | Rain Splash | Damage  | opponent-active  |  20 |  ✅ |
| 10  | Soaking Horn  | Damage + consdition   | opponent-active*  | 10/80  | ❌  |
| 11  | Reckless Charge  | Damage+  | opponent-active+your-active  | 40/10  | ❌  |
| 12  | Reckless Charge 2 | Damage+  | opponent-active+your-active  | 20/10  | ❌  |
| 13  | Cut  | Damage  | opponent-active  |  30 | ✅  |
| 14  | Pound | Damage  | opponent-active  |  30 | ✅  |
| 15  | Clamp Crush  | Damage + condition    | opponent-active+  | 30  | ❌  |
| 16  | Spike Cannon  | Damage + condition  | opponent-active  | 30  | ❌  |
| 17  | Spiral Drain  | Damage + Heal  | opponent-active + your-active  | 20/20  | ❌  |
| 18  | Aurora Beam  | Damage  | opponent-active  | 80  | ✅  |
| 19  | Wing Attack  | Damage  | opponent-active  | 20  | ✅  |
| 20  | Brave Bird  | Damage  | opponent-active + your-active  | 80/20  | ❌  |
| 21  | Lunge  | Damage + Condition  | opponent-active  | 20  | ❌  |
|  22 | Slash  | Damage  | opponent-active  |   | ✅  |
| 23  | Nyan Press  | Damage + Condition + Status  | opponent-active  | 40/40  | ❌  |
| 24  | Random Spark  | Damage  | Choice  | 30  | ❌  |
| 25  | Bite  | Damage  | opponent-active  | 40  | ✅  |
| 26  | Bite 2  | Damage  | opponent-active  | 10  | ✅  |
| 27  | Knuckle Punch  | Damage  | opponent-active  | 30  | ✅  |
| 28  | Electroslug  | Damage  | opponent-active  | 90  | ✅  |
| 29  | Knuckle Punch 2  | Damage  | opponent-active  | 20  | ✅  |
| 30  | Destructive Beam  | Condition (Flip) + deenergize  | opponent-active  | 1  | ❌  |
| 31  | Tierno  | Draw  | your  | 3  | ✅ |
| 32  | Potion  | Heal  |  your | 30  |  ❌ |
| 33  | [Misty's Determination](http://shop.tcgplayer.com/pokemon/xy-evolutions/mistys-determination-full-art)  |  Condition (Discard 1 card) + Search + Shuffle | your  | 1  |  ❌ |
| 34  | Pokémon Center Lady  | Heal + Destat  | your  | 60  | ❌ |
| 35  | Clemont  | Search  | your  | 4  | ❌  |
| 36  | [Ear Influence](http://www.pojo.com/COTD/2014/Jul/14.shtml)  |  redamage |  opponent | damage of target  | ❌  |
| 37  | Psychic | damage  | opponent-active  | 60/(60 + energy cards * 10)  | ❌  |
| 38  | Hug  | damage + applystat |  opponent-active | 30 + status:stuck   | ❌  |
| 39  | Wish  | search  | your | 1  |  ❌ |
| 40  | Heart Sign | damage | opponent-active  | 50  |❌ |
| 41  | Act Tough  | damage  | opponent-active + Condition  | 10/30  | ❌  |
| 42  | Exhausted Tackle  | damage  | Condition(Flip) ? opponent-active : your-active | 30  |  ❌  |
| 43  | Knuckle Punch  | damage  | opponent-active  | 10 | ❌ |
| 44  | Double Stab  | damage  | Condition(Flip) opponent-active  | 10/20 | ❌   |
| 45  | Doduo Delivery  | draw | Delivery  |  2 | ❌  |
| 46  |Fury Attack   |  damage |  opponent-active + 3 * Condition(flip) | 40/160  | ❌ |
| 47  |Rollout | damage  | opponent-active  |  10 | ❌  |
| 48  | Flail  |  damage | opponent-active  | your-active damage * 10  | ❌ |
| 49  | Skill Dive  | damage  | opponent-active  | 10  | ❌ |
| 50  | Posion Ring  | applystat  | opponent-active  | status:stuck + status:poisoned  | ❌ |
| 51  | Sleep Poison  | applystat  | Condition(Flip)opponent-active | status:asleep or poisoned  | ❌  |
| 52  | Mine | search  |   |   |   |
| 53  | Mud Slap  | damage | opponent-active  | 20  |  ❌ |
| 54  | Earthquake  | damage  | opponent-active + your-bench  | 60 + 10  | ❌  |
| 55  | Rock Tumble  | damage  | opponent-active  | 60  |  ❌ |
| 56  | Scratch  | damage  |  opponent-active | 10  | ❌ |
| 57  | Spacing Out | heal  | Condition(flip)your-active | 10 | ❌ |
| 58  | Scavenge  | deenergize  |   |   |   |
| 59  | Stretch Kick  | damage  | opponent-bench  | 30  | ❌  |
| 60  | Spiral Kick  | damage | opponent-active  | 30  | ❌ |
| 61  | Bullet Punch  | damage  | opponent-active + Condition(flip) * 2  | 20/60  | ❌  |
| 62  | Mach Cross | damage  | opponent-active  | 60  |  ❌ |
| 63  | Beatdown  | damage  | opponent-active  | 40  |  ❌ |
| 64  | Twinkle  | applystat  | opponent-active  |  asleep | ❌  |
| 65  | Fake Out |  damage + condition | opponent-active + Condition(flip)  | 30 + paralyzed  | ❌ |
| 66  | Ambush | damage  |  opponent-active + Condition(flip) |  40/70 | ❌  |
| 67  | Floral Crown  | heal | self  | 20  | ❌  |
| 68  | Poké Ball  | search  | your  |  1 |  ❌ |
| 69  | Shauna  |  shuffle + draw |  your | shuffle hand + draw 5 cards  | ❌  |
| 70  | Pokémon Fan Club  |  search + shuffle  |  your | add Base Pokemon (2) to hand + shuffle  | ❌  |
| 71  | Switch  |  swap | your-active + your-bench  | N/A  | ❌  |
| 72  | Energy Switch  | reenergize  | your  |  N/A | ❌  |
| 73  | [Red Card](https://bulbapedia.bulbagarden.net/wiki/File:RedCardXY124.jpg)  |  shuffle + draw | opponent:deck  | draw 4 cards  |  ❌ |
| 74  | [Wally](http://www.pokemon.com/us/pokemon-tcg/pokemon-cards/xy-series/xy6/94/)  | search + shuffle  | your  |  1 |   |❌|

[To Table of Contents](#TOC)

# <a name="Appendix">Appendix</a>
## <a name="Testing">Testing</a>
We are using JUnit 4.4 for testing and PowerMock + Mockito for stubs and mocks.

### Best Practices for Unit tests
- Do NOT write all the tests in a single function. create a test function per test (test small pieces of functionality)
- Test significant functionality (not creating an object and checking if the name is correct)
- Write asserts with meaningful messages in case of failures

`assertEquals("Active Pokemon should be evolved type", "stage-one", pokemon.getType());`

### Using JUnit Annotations
- Use `@BeforeClass` for things that only need to be setup once before all the tests (Cards and Abilities Database for example)
- Use `@Before` for things that need to be setup before EACH test (Getting a new hand of cards for example)
- Use `@After` and `@AfterClass` for any tear down

### Mocking and Stubbing 
#### Mocking normal class instances
Use mockito to mock the class

`Player mockPlayer = Mockito.mock(Player.class);`

From there you can mock and stub your method with Mockito

`Mockito.when(mockPlayer.setEnergyInPokemon()).thenReturn(0);`

_The use of mocks and stubs is very useful for tricking a function that requires some UI input from the player_

### Mocking static methods
We use PowerMock to mock and stub Static methods in classes (Like functions in the controller that call the UI)

1 Annotate the Test class with : 

```
@RunWith(PowerMockRunner.class)
@PrepareForTest(ClassWithStatic.class)
```
2 Mock the static class with PowerMock

`PowerMockito.mockStatic(ClassWithStatic.class);`

3 mock or stub the static methods

**CAUTION: methods mocked with Mockito.when(...).thenReturn(...),  still execute the method but return the "thenReturn" result. To completely cut the execution of a method and return the desired result use the stub and method API from PowerMock**

[@see PlayerTest.java](https://github.com/DrunkDutch/comp-354/blob/master/src/test/java/com/dmens/pokeno/PlayerTest/PlayerTest.java) 


## <a name="ReadFromFile">Reading from Files</a>
### Reading from files
We have an utility to read files defined as [FileUtils](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/utils/FileUtils.java)
#### Steps to include and read a new file in the project
##### 1. Add the file to [/src/main/resources/data](https://github.com/DrunkDutch/comp-354/tree/master/src/main/resources/data)
1. If it is an image, place it inside the ./images/ folder
2. If it is a deck file place it inside the ./decks/ folder
#### 2. Use the FileUtils to read file and get what you need
**FileUtils abstracts the resources location for you so instead of passing `data/decks/deck1.txt` use only `decks/deck1.txt`**
1. For text files where each line is an entry, use `FileUtils.getFileContentsAsList(path)` which returns a List
2. For images use `FileUtils.getFileAsImageIcon(path, width, height)` which returns an ImageIcon resized to the specified dimensions 

