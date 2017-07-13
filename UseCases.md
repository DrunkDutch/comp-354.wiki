# Use Cases

## <a name="UC01">UC01</a> - Choosing a deck of cards to start the game

This Use Case describes the process by which players choose a deck from a list provided by the UI to battle.

__Actors__ 

Any player

__Priority__

High

__Status__

[Completed](https://github.com/DrunkDutch/comp-354/issues/55)

__Pre-Conditions__
* [REQ01](https://github.com/DrunkDutch/comp-354/wiki/Requirements#REQ01)
* [REQ02](https://github.com/DrunkDutch/comp-354/wiki/Requirements#REQ02)

__Flow of Events__

1. Use case starts when player opens the application
1. The program will read the deck files and generate playable decks accordingly
1. The player will see the decks in the screen and will be prompted to choose one
1. After the choosing, the opposing player (AI) will choose its deck
1. The Graphical User Interface (GUI) will then change the view to the game's board
1. End of Use case

__Alternative Flow of Events__

When a game finishes and the player chooses to play again, the game will prompt the user to choose a deck again.(In-progress)

__Scenarios__
* Corrupted deck files

__Subsequent Use Cases__
* [UC02 - Start Game](#UC02)

## <a name="UC02">UC02</a> - Start Game

This use case describes the process in which the game will follow in order to start a game up until the players can perform their first turn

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
1. If the hand given to the player has one or more playable pokemon
    1. Prompt the player to select an active pokemon [UC03](#UC03)
1. Else, if the hand given does not contain a playable pokemon
    1. Start mulligans until player has atleast one playable pokemon [UC04](#UC04)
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
1. Player must have at least one playable pokemon in hand ([See REQ03](https://github.com/DrunkDutch/comp-354/wiki/Requirements#REQ03))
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
