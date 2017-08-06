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
 class. 
![Package-Diagram](images/logical.jpg)
The above logical view diagram is best used to visually described the implementation of a standard Model-View-Controller(MVC)
architecture. With all interaction between the Models and the Views passing through the single Controller class. From this diagram we can
also see that there exists a rather sizable Utility collection that contains a variety of packages and classes that provide
functionality. The primary view class is the GameBoard class, which represents the table-top that holds the decks, play areas and
other locations associated with playing the Pokemon Trading Card game. The other classes shown as part of the View package deal with the 
various selection scenarios related to the execution of different effects associated with cards in a manner  that allows for the user
to be selected with their options as well as pass on their selections to the GameController. 

Some of the key functionality described above is the plethora of [effects](https://github.com/DrunkDutch/comp-354/tree/master/src/main/java/com/dmens/pokeno/effect) and [abilities](https://github.com/DrunkDutch/comp-354/tree/master/src/main/java/com/dmens/pokeno/ability) that are at hand for the user via the various Pokemon and Trainer cards.
These are further abstracted as various abilities are merely carrier devices for the various effects that are implemented in the game. They are implemented in a manner that allows for the
cards with said abilities and effects to be able to do so with a low degree of coupling. This ensures that the implementations of the various
aspects can be done in a manner that is at the very least somewhat independent of each other. This high level of abstraction also helps with the functionality provided by the utility classes described
below. This is done using the flexibility provided by polymorphism and inheritance which are provided by the Java language.

Surrounding these primary modules are the various classes found in the [Utils](https://github.com/DrunkDutch/comp-354/tree/master/src/main/java/com/dmens/pokeno/utils) and [Database](https://github.com/DrunkDutch/comp-354/tree/master/src/main/java/com/dmens/pokeno/database) packages.
These packages deal almost entirely with aiding in the initial setup of the game and most importantly with the creation and population
of the decks used by the players in the game.


In regards to the various design patterns used through out the application, 5 key patterns are immediately obvious from looking at the source code and the various UML diagrams 
shown on this and other pages. These patterns are as follows with a brief listing of the usages of them to be expanded upon later.
* Singleton
    * Primarily used with the various Services, ServiceHandlers, Databases and the DeckCreator class
* Factory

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