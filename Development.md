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
