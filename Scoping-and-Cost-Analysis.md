### Feedback Following First Deliverable

At the start of this second iteration, we were initially keen on trying to implement all the Pokemon cards into our second deliverable. However, two weeks into development, we realized that certain sections of our code needed major refactoring. Specifically, Caio Paiva took it upon himself to revisit the Utilities section of our code and focused on dividing the main Parser class we had in the first iteration into two separate classes: [AbilityParser.java](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/utils/AbilityParser.java) and [CardParser.java](https://github.com/DrunkDutch/comp-354/blob/master/src/main/java/com/dmens/pokeno/utils/CardParser.java).
This proved useful as it made our parser code more modular and less of a hassle for future refactoring. 

Following this, Caio also focused rehabilitating the main Driver.java class that we had previously and refactored it into the GameController.java class that we have now. This was necessary as it more clearly defined the MVC inspired architecture that we professed in our previous build, but made it more apparent. 

Overall, we spent a majority of the weeks we had up until the second deliverable refactoring a great majority of our codebase, as it would only help us further on down the road into development of the third iteration. That being said, focuses shifted and and sacrifices in terms of functionality had to be made. The following sections describes the concessions we had to make in greater detail. 

### Implementing Pokemon Cards 

One of our original goals for the second iteration was to try and implement the majority of the Pokemon cards we had left out from the first iteration. 

### Implementing All Abilities