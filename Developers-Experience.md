> COMET is the new name for what was previously called the CDP4. We are transitioning the applications and software libraries. The code and documentation will still refer to CDP4 in a number of places while we are updating.

We welcome contributions to the COMET-SDK Codebase, Please read the [Contribution Guidelines](https://github.com/RHEAGROUP/COMET-SDKJ-Community-Edition/blob/master/.github/CONTRIBUTING.md). These explain how to make a Pull Request and the style Guidelines.

## Tickets, Documentation and Code Review

GitHub is used for the following
  - source repository
  - ticketing
  - Pull Requests and Code Review
  - Documentation

## IDE

There is no limitation on a type of IDE to use and you can use whatever you are the most comfortable with. We would like to provide links to three main IDEs that are heavily used in Java world:
  - [Eclipse IDE for Java Developers](https://www.eclipse.org/downloads/packages/)
  - [Apache NetBeans](https://netbeans.apache.org/download/index.html)
  - [IntelliJ IDEA](https://www.jetbrains.com/idea/download)

Our team has great experience in using IntelliJ IDEA, but as mentioned before you are free in your choice.
This project is Maven based and it is required to have Maven installed on your computer and it is beneficial to have it  integrated into your favourite IDE (the above mentioned IDEs have it), but not required, because you can use it through a cli. To install Maven please follow the official [documentation](https://maven.apache.org/install.html).

## CONTINOUS INTEGRATION

[Travis](https://travis-ci.org/) is used to build and test the solution. [CodeCov](https://codecov.io/gh/RHEAGROUP/COMET-SDKJ-Community-Edition) is used to compute and report on code coverage. A build and coverage analysis is started for every commit to the Development and Master branch, but also for every new branch that is pushed to origin.