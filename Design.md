## Architecture
This program is designed around a Model-View-Controller (MVC) paradigm, with the Driver class
found in  the [GameController](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/controller/GameController.java) acting as the Controller that takes in all information
from the [View](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/view/GameBoard.java) which provides the GUI functionality and passes
the data and commands to the various Models before accepting the returned information and
passing it to the View to be presented to the user. As shown in the UML diagram below this is
done using a high-level of abstraction that allows for flexibility in implementation and extensibility,
this is done without worry about performance issues since all calls are made locally and all arrays
used are less than 100 indices in size.


![Package-Diagm](images/UML/Diagrams/package.png)

## GUI Decisions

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

The two active Pokémon are shown in full because they are important to almost all of the
decisions being made by the player. When the player is deciding what card to play, and which
attack to use their decision will usually be based on the state of the two active Pokémon. If they
had to click on or hover over the active Pokémon separately it would take extra time and could
enable the player to make mistakes if they misremember a value or ability. This way the player
can take in the entire board without impediment.