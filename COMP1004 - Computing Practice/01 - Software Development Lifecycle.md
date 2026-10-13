
## Content:

1) **[[#-- Steps --|SDLC Steps]]**
2) **[[#-- Waterfall Model -- (Start -To-Finish)|Waterfall Model]]**
3) **[[#-- Iterative Model --|Iterative Model]]**
4) **[[#--  Spiral Model --|Spiral Model]]**
5) **[[#--  Agile Model --|Agile Model]]**


## -- Steps --

1) Planning
2) Requirement Analysis
3) Design
4) Implementation
5) Testing
6) Deployment
7) Maintenence


### 1- Planning

This is where the application is defined, what it will do (e.g login system, dashboard, etc)


### 2- Requirement Analysis

This is where the application requirements are defined (e.g login page will have username/password fields, login will have correct validation, etc)


### 3- Design

This is where the programming language, frameworks and UML diagrams are defined


### 4- Implementation

This is where the application is developed


### 5- Testing

This is where unit testing, integration testing, user testing, etc will happen


### 6- Deployment

The system will be deployed and installed in a customer's premises


### 7- Maintenance

Ongoing updates to fix potential bugs / improve application




## -- Waterfall Model -- (Start -To-Finish)

A linear, sequential approach where each phase must be complete before the next begins. 

- Development flows in only one direction
- One phase cannot be started until the previous phase is completed
- Each phase is completed before moving on
- There should be no requirement changes, mistake sor unexpected factors
- It should be used when:
	- Requirementss are not changing frequently
	- The project is simple and short
	- Requirements are clear
	- Environment is stable


**Problems:**

- Additional features need to be planned out as they can't be added after the development phase is completed - it's too dificult and time-consuming to make significant changes

- Testing phase may happen months after development has completed, if a significant bug or design flaw is discovered the team may need to revisit previous phases

- Resources may be misallocated, such as developers underestimatd the complexity of testing, therefore resulting in overspending or rushed testing leading to a poor final product


**Advantages:**

- Simple and easy to understand / use
- Phases are processed and completed one at a time
- Works well for smaller projects with less requirements that are very well understood

**Disadvantages:**

- Any problems in any part of the proccess affects the whole project process and must be checked
- No working software is produced until later during the life-cycle
- Not appropriate for large projects
- Inflexible model that is difficult for any requirement changes



## -- Iterative Model --

An iterative process that starts with the implementation of a small set of software requirements. 

- Development begins by implementing part of the software
- New software is developed during each iteration
- The iterative SDLC model does not require a complete list of requirements before the project starts
- New product versions in each cycle
- Each iteration includes the development of a separate component of the system

**Advantages:**

- Customers can get a view of a working product early
- Customers can provide responsive feedback to each product increment, ensuring the customers requirements for the final product
- Parallel development can be planned
- Less costly to change scope / requirements

**Disadvantages:**

- Requires disciplined planning and management
- Less predictable timeline and budget
- Requires frequent communication and collaboration
- Potential for scope creep
- May not be suitable for small scale projects
- Documentation can lag behind or become outdated


## -- Spiral Model --

The spiral model is a risk-driven development approach where you build software in cycles, assessing and mitigating risks at each turn

- Spiral allows to adapt to uncertainty through continous risk assessment
- Delivers value incrementally
- Scales from prototypes to enterprise systems
- Addresses problems as they emerge
- Frequent communication with stakeholders


**Advantages:**

- Risk management is built-in
- It is flexible
- Frequent feedback
- Early problem detection
- Scalable

**Disadvantages:**

- Expensive approach
- Requires expertise in risk-management
- Complex to manage multiple iterations, formal phases and documentation
- Overkill for small-scale projects
- Scope creep risk
- Stakeholder fatigue
- Unpredictable timelines


## -- Agile Model --

- Agile is a philosophy instead of a development process
- Agile has many methodologies
- Work is split into iterations ( sprints )
- A functional product is delivered in every sprint ( normally two weeks )
- Feedback is used from each delivery to determine what to build next / how to adapt it

#### **Scrum**

- Short-length sprints ( around 2-weeks )
- Produce deployable software in each sprint
- Contains a development team, product owner and scrum master
- Sprint planning meetings:
	- Which items will be worked on
	- Identify sprint tasks
	
- Daily scrum meetings:
	- Summarize previous days work and work to do
	- Intended to foster collaboration
	
- Sprint review meetings:
	- Demonstration of completed software
	- Project owner determine which items of work are complete


**Scrum Items:**

- Product Backlog: ( changes )
	- List of functioanlity to be added
	- Prioritized list of features ( user stories )
	
- Sprint Backlog:
	- A list of tasks to complete per sprint
	
- User Stories:
	- Describe the desired functionality of backlog items


**Scrum Roles:**

- Product Owner:
	- Work with stakeholders to imagine the product they wish to create and communicate the product vision to scrum team and stakeholders
	- Creates and maintains the *product backlog*
	- Can be a team member

- Development Team:
	- Self-contained team with multiple skills
	- No overall team leader, the team makes decisions
	
- Scrum Master:
	- Removes any obstacles ( team dynamics )
	- Facilitates the meetings
	- Coaching the team
	- No team management authority over team


**Scrum Advantages:**

- Fast release of early product versions
- Flexible allowing for revision and requirement changes
- Low project risk

**Scrum Disadvantages:**
- Difficult to measure final product cost
- New requirements may conflict existing architecture
- Might exceed expected release time because of additional features, etc.