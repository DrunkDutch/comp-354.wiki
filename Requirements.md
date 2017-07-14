# Requirements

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
* If hand does not have a valid pokemon, apply mulligans until hand is valid(See [UC04](https://github.com/DrunkDutch/comp-354/wiki/UseCases#UC04))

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
* If the program is launched on a computer with an up to date version of Java a board must appear and a game must start ([See UC02](https://github.com/DrunkDutch/comp-354/wiki/UseCases#UC02))