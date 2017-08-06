# <a name="Deployment">Deployment</a>


## <a name="Deployment-View">Deployment View</a>
![Deployment Diagram](images/Deployment-Diagram.jpg)


The application is deployed as a single all-containing executable JAR file for usage with the latest
version of the Java 8 JRE. All required source and configuration files are contained within the executable JAR file. This
is done so that the program can be deployed and and delivered with the smallest amount of complexity required for the end user.
This was done partly due to requirements imposed by the client as well as the fact that there was no need to deploy the application
to a more complex environment such as an Apache Tomcat instance or similar app server as would typically be required for more complex
applications or those that are designed as web applications.

This ensured that the deployment pyramid is as small as possible, allowing for the user to quickly deploy and use the application
with little to no additional steps required beyond those needed to install a basic Java Runtime Environment.

Source code is provided as a Maven project within a git repository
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