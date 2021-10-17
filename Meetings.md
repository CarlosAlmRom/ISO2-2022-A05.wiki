# 15th October 2021 - 1st Meeting

In this meeting the team has set up the environment to work with, including:

    - Configuration of Git and how to use it with GitHub
    - Selection of a concrete IDE for developing the software; it this case, we have chosen VS Code
    - Installation and setup of Visual Paradigm 16.2, as the version the whole team will use
    - For the programming language, the team decided to use Java, concretely the 8th version, as the one we will be using
    - In order to develop possible databases, we agreed to use MySQL.

We also have read the problem several times in order to understand the problem better. Then we obtained the possible 
functional requirements and actors of our system, as shown below:

### Requirements extracted

    (Note: DB stands for Database)        

    - Restricted access for the actors (login required)
    - Store in a DB campaigns carried out
    - Store and update a DB of infectious diseases
    - Record person's info if: he/she is healthy but confined, and also if he/she is sick but not confined
    - The doses of a vaccine a person has to take will follow WHO's indications
    - If there is a pandemic warning, a vaccination campaign will be launched
    - Vaccination's schedules need access to the citizen's personal information

### Possible actors

    - Patients, because they could be in the need of giving their information in a certain moment
    - SESCAM employee, concretely, a part of the management team
    
    As secondary actors, we have the SESCAM's user DB, that gives info about people registered on SS

# 19th October - 2nd Meeting

In this meeting we have detected possible use cases to implement. In fact, we currently have these:

    - Manage_info_campaigns
    - Maintain_diseases
    - Manage_vaccine_campaigns
    - Inform_person_state
    - Generate_statistics
