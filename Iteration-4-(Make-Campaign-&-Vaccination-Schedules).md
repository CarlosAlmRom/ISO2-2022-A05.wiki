## Requirements (4th December) ##

Made by Alex Gaynetdinov and Álvaro Ruiz Roldán.

The requirements are the following: 
| Number  | Requirements |
| ------------- | ------------- |
| 1 | Generate Campaigns |
| 2 | There must be an epidemic/pandemic event  |
| 3 | Generate Schedule |
| 4 | WHO Recommendations |
| 5 | The user must be logged in like SESCAM employee |

Required time: 1 hour and a half

## Analysis (4th December) ##
Performed by Antonio Fernando Mateo Francés and Daniel Max Samson Samson.

In the analysis phase we have analysed the requirements to get the use case diagram and then
we have analysed the possible flow of events for both possible use cases. 
The use case diagram and the flow events are the following:
  
![Class Diagram](https://i.ibb.co/wcp12nv/Imagen1.png)

![Generate Campaigns](https://i.ibb.co/JcLMYvN/Imagen2.png)

![Generate Schedule](https://i.ibb.co/7GVW04p/Imagen3.png)

Required time: 1 hour.


## Design (6th December) ##
Made by Alex Gaynetdinov and Álvaro Ruiz Roldán.

Note: the design was uploaded a day prior to the issue deadline, the reason being that it is already
finished and it will allow more time to develop the implementation.

In the design part we started thinking about how to model the use case diagram to get a class 
diagram and then we did the sequence diagram.
The class diagram has been designed following the multi-layer architecture, so we have
presentation layer, a domain layer and a persistence layer.

Class Diagram:

![Class Diagram](https://i.ibb.co/Czn6G0P/Imagen5.png)

Link for detailed view [here](https://i.ibb.co/LtMbYMT/Imagen1.png)

In the sequence diagram both use cases are included but they are clearly divided.

Sequence Diagram:

![Sequence Diagram](https://i.ibb.co/r7gsG8X/Imagen6.png)

Link for detailed view [here](https://i.ibb.co/zmt0G4K/Imagen2.png)

Required time: 3 hours.


## Implementation (7th December - 9th December) ##
Realized by Carlos Almodóvar Román and Antonio Fernando Mateo Francés.


In the implementation phase most of the code is auto generated thanks to the class diagram, but part of the code was implemented thinking about the testing. Also, we have implemented code for the Broker class taking examples from the internet and we have added some code to the interface class UI_SESCAM_Employee. Finally the State class is an enumeration class type of Java.


Required time: 3 hours.

## Testing (10th December) ##
Realized by Daniel Max Samson Samson and Gonzalo Torres Aparicio.

Into this phase we have been developing tests cases. We have tested the Campaign class and
the Schedule class as long as the other classes used for this use case were tested on previous
iterations. We have tested regarding the most important scenarios, such as introducing
boundary values, rise of exceptions (inserting an integer when a string was required) and
a normal value to check that the program works as expected. After some calculations, we have
got the boundaries for the tests. This are the test description for each class:
* First test: using an empty string into the methods of the classes
* Second test: using more than 255 characters into the methods of the classes
* Third test: using a default value.

Required time: 2 hours and a half.
