# 15th October 2021 - 1st Meeting

In this meeting the team has set up the environment to work with, including:

    - Configuration of Git and how to use it with GitHub
    - Selection of a concrete IDE for developing the software; it this case, we have chosen Eclipse since it works with Maven really well
    - Installation and setup of Visual Paradigm 16.2, as the version the whole team will use
    - For the programming language, the team decided to use Java, concretely the 8th version, as the one we will be using
    - In order to develop possible databases, we agreed to use MySQL.
    - As the project/modules construction, we have chosen Maven, since it is the tool we have learn to use in Lab classes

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
    -

### Possible actors

    - Patients, because they could be in the need of giving their information in a certain moment
    - SESCAM employee, concretely, a part of the management team
    
    As secondary actors, we have the SESCAM's user DB, that gives info about people registered on SS

# 19th October - 2nd Meeting

In this meeting we decided to split into pairs. The reason is to extract in a separate way the possible requirements, and
in next meeting, put in common all of them, to get a **higher amount** of them rather than extracting it with all the group.
This is because the requirements extracted until now may not be enough for the client. With this way, **we think we could
get more.**

Also, we had a talk about the **RADIT model, as a possible way of managing our project**. We decided we would follow it since it 
allows to each pair to work in whatever stage we have to: for example one pair could have already done the Requirements, so
they could work on Analysis of those requirements defined, when for example, another pair has some requirements left, 
so they are in Requirements stage. With this, **we can work on several stages efficiently.**

# 25th October - 3rd meeting

Today we have fully analized the requirements and we have extracted the Use Cases we are going to develop:

    - Detect Sympthoms
    - Inform health state
    - Inform about recent contacts
    - Register a health awareness campaign
    - Manage vaccination schedules & campaigns
    - Generate a set of concrete stats

We also have done the planification of the project, which can be seen [here](PONER ENLACE)

# 2nd November - 4th meeting

In this meeting we have started to work in the planification of the project, we have calculated the ideal hours of works, the ideal date to finish the work and the ideal cost of the project, also we have started a planification of each use case by their own priority, taking into account and UDP model, so we have started to think about the inception, elaboration, construction and transition, and the possibles iterations for each states. 

Finally, we have shared our knowledge about Git, Eclipse and Maven to see how much we have learned and solve doubts about these.

# 9th November - 5th meeting

Today we have shared the knowledge about the iteration 1, which is being done at the moment. Carlos was encharged of this. He has been doing the first steps to do the diagrams, which would be uploaded soon. Code is expected to be a bit later but as we have the diagrams it would be an easy task.

Also, we have done an schedule of the meetings to be held, as the team sometimes had some problems to get all together, so we had to change dates and so.

As of today, the planification of the whole project remains the same as we did on November 2nd, and all the team keep on learning the needed tools (Maven, Git). Some members still had problems with Eclipse and Git, but now they seem to be solved. 

# 16th November - 6th meeting

The meeting has been sort, we have talked about how is the project going, we have talked about some clarificatins about the iterations and we have resolved some doubts. The rest of the time we have been working on the theoretical work, which is helping us to better understand this project.


# 23th November - 7th meeting

In this meeting the team have been working with JUnit for the Testing part of the Iteration 1, we have installed the program in all our computers with the same configuration to avoid future errors and we have been working with the test classes to learn how JUnit works, so we have finished the testing of the iteration 1 in the meeting.

# 5th December - 8th meeting

This meeting has been after the meeting of 06/12/2021 with Professor Ismael. After analyzing with him everything we had done and analyzing the failures that we had and what we needed to implement, we have written down everything we need:

1. Fix the iteration 1 wiki and iteration 2 wiki with some misspellings
2. Add missing information to iteration 0
3. Do the pull request for the iterations 1 and 2 
4. From iteration 3 to the end of the project add all the necessary issues
5. Give versions and information to all files uploaded or modified later

# 7th December - 9th meeting

In today's meeting all the problems proposed in the previous meeting have been solved:

1. The wiki has been completed with a new version of the [planification](https://github.com/CarlosAlmRom/ISO2-2022-A05/wiki/Planification-2.0.0)
2. The [iteration 1](https://github.com/CarlosAlmRom/ISO2-2022-A05/pull/2) and [iteration 2](https://github.com/CarlosAlmRom/ISO2-2022-A05/pull/3) pull request have been done.
3. In the [issue section](https://github.com/CarlosAlmRom/ISO2-2022-A05/issues) now all issues from iterations 3, 4 and 5 appear
4. We have fixed the misspellings of the wiki.
5. We have proposed a versioning for the files.

# 13th December - 10th meeting

First, we have checked that all the issues prepared during the last meeting are close, the merge of the iterations are done and the wiki work is done, you can check in the [closed issues link](https://github.com/CarlosAlmRom/ISO2-2022-A05/issues?q=is%3Aissue+is%3Aclosed).

During this meeting we have been working in fix the pom.xml, fix the general use case diagram, rewrite the wiki due to misspellings and release the Alpha version of the program. All the members of the group have been working together.

Now for the next meeting, the 15th December we have to close the following issues:
1. Carlos Almodóvar will work in finish the testing of the iteration 1.
2. Álvaro Ruiz will work in finish the testing of the iteration 2.
3. Alex Gaynetdinov will work in finish the testing of the iteration 3.
4. Gonzalo Torres will work in finish the testing of the iteration 4.
5. Daniel Max Samsón will work in finish the testing of the iteration 5.
6. Antonio Mateo will upload the Configuration Management and Quality Management wiki.
7. All the members of the group will upload the Beta version of the program.
8. Also for the 16th December, for all the members, the final version will be upload.

You can see the issues in the following [link](https://github.com/CarlosAlmRom/ISO2-2022-A05/issues).

# 16th December - 11th meeting

Today meeting has been divided in three parts: 

First, we have checked if all the issues regarding to testing and management have been done correctly and the members closed their respect issues, it can be checked it the closed issues [link](https://github.com/CarlosAlmRom/ISO2-2022-A05/issues?q=is%3Aissue+is%3Aclosed). 

Second, we have created the pull request to merge the iterations in the master branch (main branch), all the iterations except the iteration 2 work correctly so this part have not the beta version of the project but is in the iteration2 branch, Álvaro Ruiz had this work and have not completed it. The unfinished pull request is the [following.](https://github.com/CarlosAlmRom/ISO2-2022-A05/pull/31).

Then, Gonzalo Torres have created the Beta version and final version of the project and the corresponding issues have been closed and all the members have added the self-evaluation wiki section.
