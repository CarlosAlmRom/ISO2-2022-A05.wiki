## Requirements (29th November) ##
Made by Carlos Almodóvar Román and Gonzalo Torres Aparicio.

The requirements are the following: 
| Number  | Requirements |
| ------------- | ------------- |
| 1 | Register Health Awareness Campaign  |
| 2 | Modify Health Awareness Campaign  |
| 3 | Remove Health Awareness Campaign  |

Required time: 1 hour.

## Analysis (30th November) ##
Made by Antonio Fernando Mateo Francés and Daniel Max Samson Samson. 

In the analysis phase we have analyzed the requirements to get the use case diagram for the management of campaigns and then we have analyzed the possible flow of events for Register Health Awareness Campaign.
We generated a use case diagram and a flow of events, which are the following:

![Use Case Diagram](https://i.ibb.co/C24yvTN/usecasediagram.png)

And the generated flow of events is below:

![Flow of events](https://i.ibb.co/7Y1fCtF/flow-of-events.png)

## Design (1st December - 2nd December) ##
Made by Carlos Almodóvar Román and Antonio Fernando Mateo Francés.

In the design part we started thinking about how to model the use case diagram to get a class diagram and then we did some sequence diagrams. 
In the class diagram, we created 3 layers: The Persistence layer with the Class Broker, to manage the database, The domain layer with 2 classes and the presentation layer with an interface class called UI_CampaignMenu, the user will use this class to interact with the software.

Regarding the sequence diagram, we designed 3 of them, one for each use case. In these diagrams we can see how the events develop in time.

The class diagram:

![class diagram](https://i.ibb.co/CJ24pSZ/Imagen1.png)

The sequence diagrams:

1.Register Health Awareness Campaign:

![sequence diagram 1](https://i.ibb.co/TPtYCK5/Imagen2.png)

2.Modify Health Awareness Campaign:

![sequence diagram 2](https://i.ibb.co/3ThmyM0/Imagen3.png)

3.Remove Health Awareness Campaign:

![sequence diagram 3](https://i.ibb.co/LRhfJ0f/Imagen4.png)

Required time: 6 hours.

## Implementation (3rd December - 7th December) ##

## Testing (8th December) ##