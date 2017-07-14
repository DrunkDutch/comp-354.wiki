### Feedback Following First Deliverable

At the start of this second iteration, we were initially keen on trying to implement all the Pokemon cards into our second deliverable. However, two weeks into development, we realized that certain sections of our code needed major refactoring. Specifically, Caio Paiva took it upon himself to revisit the Utilities section of our code and focused on dividing the main Parser class we had in the first iteration into two separate classes: AbilityParser.java and CardParser.java.
This proved useful as it made our parser code more modular and less of a hassle for future refactoring. 

Following this, Caio also focused rehabilitating the main Driver.java class that we had previously and refactored it into the GameController.java class that we have now. This was necessary as it more clearly defined the MVC inspired architecture that we professed in our previous build, but made it more apparent. 

Overall, we spent a majority of the weeks we had up until the second deliverable refactoring a great majority of our codebase, as it would only help us further on down the road into development of the third iteration. That being said, focuses shifted and and sacrifices in terms of functionality had to be made. The following sections describes the concessions we had to make in greater detail. 

### Implementing Pokemon Cards 

One of our original goals for the second iteration was to try and implement the majority of the Pokemon cards we had left out from the first iteration. Although we were able to add 10 more Pokemon to the list, bringing up our total to 22 implemented Pokemon, we are still missing quite a few. Considering that we spent a great deal of effort refactoring our code, effectively re-doing a great deal of our codebase, we kept getting closer and closer to the realization that implementing all Pokemon cards would not be an option and that we had to instead focus on just making sure that we had already implemented more or less worked. 

### Implementing All Abilities

Going hand in hand with implementing Pokemon cards, we were unable to implement some complex abilities due to time constraints. In essence, a great many of the complex abilities that would have taken a week to implement properly were left aside (which in turn halted the implementation of some of the Pokemon cards). Although we were able to implement some abilities and conditions on certain Pokemon (e.g. Espurr and the asleep condition), these implementations are also not completely operational, as they are affected some slight bugs that fail to meet some acceptance criteria for the Pokemon TCG game. 

### Implementing Proper Pokemon Retreating (i.e. Ironing out all the kinks)

Although Pokemon retreating, as a functionality, is part of the second deliverable, there still are a few kinks to iron out. 
