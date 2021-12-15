# Configuration Management #

As of the Configuration Management (from now, CM) regarding our project, we will be performing the following activities:

## Branching ##

The aim of branching is to prevent the work of several programmers from conflicting due to collisions. 
We defined a branching schema when we started the project, which is:

- **Main branch**: this is the default branch of the project. It is where all pull requests done. It stores the most recent version of *the software 
                 development artifact

- **Iteration1 branch**: this branch is created from main and corresponds to the files generated to do the first iteration of our project. After getting them, we ask for a pull request and to merge into the main branch explained above, in order to let main have the most recent version of the code

- **Iteration2 branch**: this branch is created from main (after merging iteration1) and corresponds to the files generated on iteration 2. Then we do a pull request and merge into main, in order to let main have the most recent version of the code

- **Iteration3 branch**: this branch is created from main (after merging iteration2) and corresponds to the files generated on iteration 3. As before, we do a pull request and merge into main, in order to let main have the most recent version of the code

- **Iteration4 branch**: this branch is created from main (after merging iteration3) and corresponds to the files generated on iteration 4. Then we ask for a pull request and merge into main, in order to let main have the most recent version of the code

- **Iteration5 branch**: this branch is created from main (after merging iteration4) and corresponds to the files generated on iteration 5. Then we perform a pull request and merge into main, as before, to have the most recent version of the code in the main branch

As it looks like, right now we have a branch for each iteration that we planned on the Project Planification Wiki, which was the Iteration 0. After doing that 5 branches and getting all those files merged, we made a pre-release alpha that is the result of those iterations done. 
	
## Release management ##

In our project, releases have an important role: to identify the exact version of all objects that comprise a product at a certain point in time. We identify all releases by a combination of a release number and version number.The flow of releases in this project have three stages: which are:

- **Alpha release**: when we have the skeleton of the program done, we send it to well-known people in order to determine if it is worth it. We gather people’s info to improve the software. This feedback is really important for us, as it determines the viability of our vision of the project. If they are not good enough, we might have to throw away this project, and start all over again. Until we get a proper OK from our client, SESCAM, we won't leave this phase. 

- **Beta release**: this version would be tested by more people (even non-programmers) to test the stability of the program. We continue gathering information to improve the software, especially found unknown bugs, or even known ones, to start fixing it, in order to improve the stability of the program that we were talking about just a couple lines above. This phase is important too, because it determines if the program will be functional in a near future, or if it is just trash and we have to re-write the code again. 

- **Final version**: the first version of the product that complies with the minimum viable product. It is supposed the software is capable. Then we stick to the release plan determined by the team. From this time, we are sure our vision of the project is good enough for SESCAM. That is why from now, until the end of life of the project, so we focus on the graphical user interface experiences, application performances, such as speed on the booting sequence, or increasing the speed at which databases work: writing timing, sending timing, and similar.

**NOTE:** At the time of writing this, we have developed an Alpha Release, which has been shared with some teammate's friends, just to have some feedback. They said we needed to develop a better testing phase, so we are redoing the testing phase again with better tests and a proper structure. 
It would be finished soon, and that will the Beta Version. After getting the OK of more people, we will be launching the Final Version. After this event, we will have to stick to the Release Plan, and start to improve the software to gain more maturity and so.

## Version management ##

As an effort to make a good trace of our software development, to not get lost with all the changes done, we have rules for the versioning name of the developing project. As each release is a specific version that can be depending on the changes done in the baseline, we determined three types of releases: which are:
	
- **Major**: Releases are designated as major if the application functionality is significantly altered.
- **Minor**: A release for all other fixes and enhancement and provides backward compatibility
- **Patch**: Releases done because of emergency problems of the program’s capabilities

_All versions in this project_ will follow this schema: **Name_X.Y.Z** (where X=major, Y=minor, Z=patch) 

In our case, we have uploaded with an initial pre-release which has been named as _SESCAMProject_v0.0.0-alpha__. It is on GitHub already, and you can even download it if you click ![here](https://github.com/CarlosAlmRom/ISO2-2022-A05/releases/tag/v0.0.0-alpha)

As we are into the Pre-release stage, we may not be naming the releases like this: we will first develop a valid software artifact and then we will stick to this versioning plan. 
				
### And how will be naming further version, like when we have a public release? ###
Well, imaging that have passed both alpha and beta stages, that were explained above, if we already have a public release, it _must_ be named as **SESCAMProject_v1.0.0**, where the **first number** changed because we have a public release, that defines the functionality of the artifact. It is a 1 because it corresponds to the first major release. **Second number** stands for that minor changes done. Finally, the **third number** stands for patches. The patch version (x.y.Z| x>0) should be increased when only changes compatible with the previous version are introduced. A change is an internal change that corrects wrong behavior, that valorated to fix it or not via the requests of change done. We haven't done any changes into the software **from the client's point of view**, as the first public release, which means it is the first release the client has seen. That's why this is 0 too

## Change management ##

A key principle in the change control process is to push the change authority to the lowest possible level while still maintaining sufficient control. Change authority depends upon the phase of development the project is in and the state of the configuration item. Each role in the change process has a set of guidelines to determine authority for either approving change or escalating the change authority to the next level.

In this project, we have the rule that all changes are subject to the following and _must_ follow a change request review cycle. To put an example, let's look at this scenario:

    - A user finds a bug that he has suffered during the execution of the program, so he decides to write a request of change to the development team (us)
    - A change that may compromise the integrity of the system is requested. 
    - If it is a code change, it will be the development team leader's responsability. 
    - If it is an architecture change, the one in charge of accepting the request will be the system architect.
    - If the change impacts the business part, such as budget, schedules, it is the Change Control Board (CCB), the one that has the ultimate approval authority for these kind of changes

Last, if a request of change has been accepted and applied, it will be notified in the next release of the project, and will have an impact on the version generated. For example, we would name the next version as Name_X.Y.(Z+1), assuming the request was **fixing a bug that could compromise the whole program**.

## Changelogs ##

The introduction of changelogs in our project allows us to formally identify every change, and then trace the state of every change from its requesting to its inclusion. This part is already being done at the moment thanks to Git, and the platform being used: GitHub. At the time of writing this documentation, this action of uploading/editing, would be signed as a commit, making it possible to trace the concrete change that has been done, in order to achieve the coherence between a product and its associated configuration definition. 

Everyone can see throughout the commits and the registry of all activity inside the GitHub repository of the project. We also can see what has a concrete member of the team done, or the amount of activity inside the repo (commiting, closing issues). There is even a commits counter for each branch, to determine the activity inside it.

Last, but not the least, it is important to document all changes done in the development while performing a new release of the program, in order to better understand the trace of our program, even more. Although Git and GitHub saves us a lot of time since we can see the changes that have taken part, while seeing a concrete commit, that allows us look for all changes done compared to the previous commits, it is also important to take into account non-software-related changes. As to put an example For changes related to schedule, design, way of working on the project, we will upload them inside the wiki called Meetings, where, apart from saying the milestones of the meeting, we would be saying these kind of changes that the whole team if needed. 

## Tools used ##

As of making every aspect we said into reality, we are using some tools:

The first we are going to talk about, it has been mentioned previouly: we have been taught how to use Git and GitHub, to achieve a good management of the configuration. While looking at the slides provided and work in pairs about how to use it was a really good idea to do this. In my case I even read a eBook given by the professor called _Pro Git_, which was good to learn useful commands on UNIX systems.

Another most important one is Maven, a tool to build software, manage dependencies, and to document the whole project we are currently developing. This allows us to make the development process with transparency between dependencies (if not found, Maven can automatically download it via the _pom.xml_ file), and to check the current state of a project easily. While following the slides provided while studiying the subject, we were able to install and use this tool. 

