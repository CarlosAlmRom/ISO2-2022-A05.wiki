## Requirements (9th December) ##
Performed by Daniel Max Samson Samson and Gonzalo Torres Aparicio
 
The requirements for this iteration are the following:
| Number  | Requirements |
| ------------- | ------------- |
| 1 | Generate Number of diseases |
| 2 | Generate Number of people in each of the states  |
| 3 | Generate Number of information campaigns |
| 4 | Generate Evolution of diseases |
| 5 | Generate Vaccination Statistics |
| 6 | Generate Vaccinated/infected Ratio |
| 7 | Generate Prediction of Infection Waves |

Required time: 1 hour.

## Analysis (9th December) ##
Performed by Alvaro Ruiz Roldán and Alex Gaynetdinov

In the analysis phase we have analyzed the requirements to reach to a use case diagram for all the production of statistics.

The use case diagram would be as follows:

![Use Case Diagram](https://i.ibb.co/hsRKryx/I5.png)

Required time: 1 hour

## Design (10th December) ##

Performed by Antonio Fernando Mateo Francés and Daniel Max Samson Samson 

In the design part, after getting the use Case diagram, we started naming concrete methods we would be using in the implementation, on two new types of diagrams: the Class Diagram and a sequence diagram. The main idea of these diagrams is to help us implementing the software, in the next implementation stage

The sequence diagram would be as follows: 

![Sequence Diagram](https://i.ibb.co/0Y1s24m/secuencia.png)

Regarding the class diagram, we created 3 layers: Persistence layer (with the Broker class), Domaign layer (with all the domaign classes from the previous iterations) and the Presentation layer with an interface class called UI_ShowStatistics. 

Here it is:

![Class Diagram](https://i.ibb.co/NszMdWF/clases.png)

If you cannot see the image click [here](https://ibb.co/bPnkMN6)

## Implementation (11th December) ##

## Testing (13th December) ##