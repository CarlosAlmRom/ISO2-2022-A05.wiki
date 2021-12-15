# Quality Management #

The primary goal of the Quality Management plan is to ensure that the project deliverables are of adequate quality and fit-for-purpose. 
Quality assurance and Quality control is an integral part of the Project Quality Management Plan. In other words, the Quality Management
aims to ensure that our project will meet the expected results in an efficient way and that deliverables generated will be accepted 
by our current client, SESCAM.  

It involves overseeing all activities needed to maintain a desired level of excellence. This includes creating and 
implementing quality planning and assurance, as well as quality control and quality improvement. 

The main project quality objectives in our project are:

- The project's quality characteristics are defined, agreed and achieved throughout the project
- Quality assurance activities are performed as planned
- Assure compliance with the organisation’s rules and regulations, as well as with relevant governmental and industry regulations
- Any non-conformity (or opportunity for quality improvements) is identified and implemented;
- Deliverables are accepted by the relevant stakeholders based on the defined quality/acceptance criteria.

The project quality management process comprises all activities (related both to processes and deliverables) that will 
increase the ability to meet the project expected results.

The quality management process for this project is comprised of five key steps:

- **Define (Project) Quality Characteristics:** This identifies the objectives, approach, requirements, activities and responsibilities of the project's quality management process and how it will be implemented throughout the project.

- **Perform Quality Assurance:** This step is required to truly demonstrate the effectiveness and regulations compliment explained above.In this stage we will evaluate: the design of the project controls, by confirming that they are implemented, and by assessing their operational effectiveness, considering the project quality objectives along with the project risks. Also in this step we assure the compliment of the organisation’s rules and regulations, as well as with relevant governmental and industry rules, regulations and legislation.
			
- **Perform Quality Control:** In order to monitor and consolidate results from the quality assurance activities to assess compliance and performance, recommend necessary changes, and plan new or refine existing quality assurance activities. Quality monitoring & controlling is performed throughout the project by the director.

- **Perform Deliverables Acceptance:** The purpose of this step is to obtain formal approval from the Project Owner (PO) for each project deliverable. It comprises the verification if deliverables meet the objectives agreed previously with him/her. After this point, we just need the formalization of closing the project.
										
- **Perform Final (Project) Acceptance:** it is to properly formalize the closing of a project, marking it as completely done and accepted by the Project Owner. It is very related with the key step explained above, but in this case it is the continuation of that step.

## Quality Model ##

As of the Quality Model in our project, we have taken into account several important rules and aspects to ensure the quality we have been saying to get, will be reached as a reality. From now, we are going to explain some of the most important characteristics of our developed Quality Model in this project, which are below:

### Functional Adequacy ###
This is determined by the Sustainability: the software will provide an adequate set of functions for the specified user needs. And also Accuracy: every requirement agreed with the client in the Requirements Phase upon will be met. This last thing is important because the client's needs have to be fullfilled completely with the software we deliver; if it does not such thing, we would get a bad version since the client won't accept it, and we won't get paid for all the efforts done in developing everything. In other words, it represents the software capacity to execute the declared needs, an implicit ones, that we got from our client, SESCAM. Inside functionality there are some aspects that are important to remark too, as we also take them into account:

- **Functional Completeness:** degree about how much client's needs we are able to cover with our software
- **Functional Correctness:** capacity of our developed software to generate correct results with precision
- **Functional appropriateness:** Degree to which the functions facilitate the accomplishment of specified tasks and objectives.

### Security ###

In our project we have remarked some restrictions, in order to secure the _consistency of the code_ we have been developing. The only aspect we really put a bigger effort, the one we want to fullfill, as the most important for us, is the **Integrity** of the development process: an effort to only make consistent changes to the code while developing, from the early beginning until the end-of-life comes. To do so, we have defined several restrictions in our software development project:

        - Only the director can make issues and pull requests. This ensures that the main branch will always have a consistent version of the code. This allows us to always have a working version, even if some member of the team had a big mistake in writing the code. In this case, as the director has to check everything is working, if it does not work, he/she would say to rewrite code again in a concrete iteration because something is wrong and to not have overriden mistakes in the future.

	- About the branches creation, each member can create branches in order to expand the code we have with the generation of files that he/she had developed in order to fullfill a concrete use case. This may not be the best way to act, but we think we have been doing it well so we won't change our decision. On next project, we will add this restriction, to follow the good practices
				
	- About the branches deletion, is restricted: only the project director can do it. This is to ensure that after checking that a branch has not something relevant for the actual (working) code from main, we can delete it. As this can be dellicate, we delegate this task only to the director, as he/she, after checking that the branch is completely useless, to perform a deletion

### Usability ### 
The usability of the software artifact we are currently developing means how well our client can learn and use the software developed
by us to achieve their goals, for example, how well he/she interacts with the up-to-date database regarding diseases that we developed. Also, how much time he/she dedicated to learn how to use the software artifact is really important: we think the least thing a client should do is to waste his/her precious time in reading tons of useless pages until he really finds a solution to his/her problem just because the set-up is complicated.

Usability fields allow us to determine the global usability of our software at a determined release (this only would be performed when we launch the final release, the first public release that our client will receive. The usability fields we have decided to take into account in this software development project is Attractiveness: which means that the client will be involved in the development of the user interface for the software, providing suggestions and feedback from the early sketches of the interface to the final design. The client won't see anything more related to the project, as the interface is the way he/she would act with the system, it is necessary to know an opinion of it. The client will see the final interface design in the final release, or at least most of the design he/she desired.

### Reliability ###
This represents the degree of which a system fullfills the objectives into concrete conditions during a concrete period of time. In this characteristic we have taken into account as the most important thing, the fault tolerance while executing the software developed. For this, we have defined:

- **Protection from user errors:** Proper exception control in the implementation of each use case, which will be 
thoroughly tested during the testing phase. A concrete example in our project could be the management of an empty disease name while creating a disease to upload to the database. An error onto the screen showing _"You have put an empty string, which is not valid"_ should appear, and then let the user put a proper disease name.

- **Testability:** implementation of modular code. This is really important, because it allows us to make tests into concrete parts of the code that may be dellicate in some scenarios, like the case described below: we have to test what happen if the user puts an empty disease name, because it is an alternative, but possible, scenario. Then we manage the error in order to make the program tolerant to that fault, to not finish the execution
flow, and letting the client to choose a proper value. Having only one test case, it may sound unnecessary, but in bigger software artifacts, such as ours, we have more dellicate scenarios to be tested: having the code properly sliced into methods with concrete functionality allow us to set a good behaviour for the globality of the software project.

**NOTE:**Even though we have said that the fault tolerance was the most important aspect taken, we have also defined the maturity grade of the project we are developing. We intend to make a delivery with a full scope of the project, so that under a normal operation, with no dellicate scenarios, and the normal flow of execution of the program, it should not fail, so the maturity grade would be very high. This grade will be numbered in detail after the final release, the first public release for the client.
		  			
## Tools used ##

As a way of complimenting the quality we want to get, we have used some plugins from Maven. These plugins allow us to do testing in order to get at which stage of the coverage of the program we are, for example. The concrete plugins used are:

First, we have used the plugin jUnit, a famous suite formed by several clases that allow us to test our project. In order to do proper tests to our project, and to control the regression tests, that are very useful when we have changed a concrete part (normally a module/method) because of some bug or whatever. With jUnit, we are able to determine the coverage of our project while making programs in order to test those modules, executed automatically. 

Second, we have used a plugin called JaCoCo. JaCoCo runs as a Java agent. It's responsible for instrumenting the byte code while running the tests. JaCoCo drills into each instruction, and shows which lines are exercised during each test. JaCoCo is an actively developed line coverage tool, that is used to measure how many lines of our code are tested. As we can see what parts of the program we have tested, we can determine the coverage of what we have tested up to now.

Third, we have used Surefire plugin. The Surefire Plugin is used during the test phase of the build lifecycle to execute the unit tests of an application. It generates reports in two different file formats Plain text files (.txt) XML files (.xml). We can think of it as the extension of JaCoCo, because Surefire allows to document all this tests in order to get a better trace of the testing coverage done.






