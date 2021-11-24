## Requirements (3rd November) ##
Realized by Carlos Almodóvar Román and Antonio Fernando Mateo Francés.

The requirements are the following: 
| Number  | Requirements |
| ------------- | ------------- |
| 1 | Log In  |
| 2 | Detect infected person  |
| 3 | Confine person  |
| 4 | Hospitalize Person  |
| 5 | Alert Contacst Network  |

Required time: 1 hour.

## Analysis (4th November) ##
Realized by Daniel Max Samson Samson and Gonzalo Torres Aparicio.

In the analysis phase we have analized the requirements to get the use case diagram and then we have analyze the possible flow of events for the Alert Contacts Network and for the Detect Infected Person.

The use case diagram and the flow events are the following: 
![Use Case Diagram](https://i.ibb.co/dtS7SBy/Use-Case-Diagram-Lab-I1.png)
![Detect Infected Person Flow Event](https://i.ibb.co/P4S6pjV/Detect-Infected-Person-Flow-Event-Lab-I1.png)
![Alert Contacts Network Flow Event](https://i.ibb.co/h7LSFQv/Alert-Contacts-Network-Flow-Event-Lab-I1.png)

Required time: 1 hour and a half.

## Design (5th November - 11th November) ##
Realized by Alex Gaynetdinov and Álvaro Ruiz Roldán.

In the design part we started thinking about how to model the use case diagram to get a class diagram and then we did some sequence diagrams.

First, we divided the class in the layers, the first layer done was the persistance layer as we had very clear that we were going to implement a Broker class, then we designed the domain layer doing three classes that are the User, the Tracker (that heritages from User class) and the Person, we have also implemented a State enumaration class for the differents states of a Person and finally, the presentation layer, done with two interfaces, one for the User class and the other for the Tracker class.

For the sequence diagrams, we designed five of them, the first is the Login and it will be useful for the rest of the project, the second is the Detect Infected Person, the third is the Alert Contacst Network, the forth is the Confine Person and the last is the Hospitalize Person.

The class diagram and the sequence diagrams are the following:
![Class Diagram](https://i.ibb.co/fp6vJrm/Class-Diagram-Lab-I1.png)
![Login Sequence Diagram](https://i.ibb.co/GJn4v2y/Login-Sequence-Diagram-Lab-I1.png)
![Detect Infected Person Sequence Diagram](https://i.ibb.co/j6P3xx2/Detect-Infected-Person-Sequence-Diagram-Lab-I1.png)
![Alert Contacst Network Sequence Diagram](https://i.ibb.co/CtPXYpX/Alert-Contacts-Network-Sequence-Diagram-Lab-I1.png)
![Confine Person Sequence Diagram](https://i.ibb.co/KrPb1dY/Confine-Person-Sequence-Diagram-Lab-I1.png)
![Hospitalize Person Sequence Diagram](https://i.ibb.co/dpCQDv4/Hospitalize-Person-Sequence-Diagram-Lab-I1.png)

Required time: 2 hours and a half.

## Implementation (12th November - 22th November) ##
Realized by Carlos Almodóvar Román and Gonzalo Torres Aparicio.

In the implementation part the majority of the code is generate thanks to the diagram class but part of the code was implemented thinking about the testing, so the Tracker class has methods that return data like int or compare some variables and classes like Person or User predifine variables. Also we have implemented code for the Broker class taking examples from internet and we have added some code to the interfaces classes UI_User and UI_Tracker. Finally the State class is an enumeration class type of Java.

Required time: 4 hours.

## Testing (23th November - 24th November) ##
Realized by Antonio Fernando Mateo Francés and Daniel Max Samson Samson.

In the testing phase we have been working with JUnit. We have created three test clases generating some part of the code and after that rewriting that code to implement correct test suites for our classes, the first is the UserTest which test the variables of the class User comparing it to variables that are defined in the class, then is the TrackerTest which test the methods from the class Tracker checking if the return of the method are correct and finally, the PersonTest which test the variables of the class Person in a similar way that UserTest do.

Required time: 3 hours and a half.