# Requirements

## REQ01 - As a player, I would like to load a deck, so that I can start a game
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

## REQ01.1 - Parsing the cards
[Github issue link](https://github.com/DrunkDutch/comp-354/issues/3)

Acceptance Criteria:
* Unsupported cards become colourless energy

Test Cases:

Test Name | Input | Output | Passing | Source |
-----|------------|---------|-------|---------|
Test Card Passing | Card File | Card | Yes |[CardParserTest.java](https://github.com/DrunkDutch/comp-354/blob/master/src/test/java/com/dmens/pokeno/UtilsTest/CardParserTest.java)

## REQ01.2 - Parsing Abilities


Acceptance Criteria:
* The abilities of the support pokemon should always be parsable

Test Cases:

Test Name | Input | Output | Passing | Source |
-----|------------|---------|-------|---------|
Test Ability Parsing | Abilities File | Ability | Yes | [AbilityParserTest.java](https://github.com/DrunkDutch/comp-354/blob/master/src/test/java/com/dmens/pokeno/UtilsTest/AbilityParserTest.java)