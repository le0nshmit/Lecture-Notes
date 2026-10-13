



## -- Why Is It Important? --

This phase ensures the development team clearly undersatnds what the software should achieve with the specific conditions met. This means gathering and analyzing requirements at the start of the project to help avoid misunderstanding and reduces the likelihood of costly changes later.


## -- Categories of Requirements --

- Functional vs Non-Functional
- Safety and Security
- Quality, Domain, Interoperability, CRUD
- High Level vs Detailed


## -- Requirements Management --

- Business managers and users will happily:
	- Ask for every possible requirement they can think of
	- Change their requirements as and when they see fit

- They do not consider cost, time, effort or your sanity

- Unless managed, this can sink your project
	- ensure requirements can be traced back to business objectives
	- employ prioritisation, staged delivery, cost estimation and change control


## -- Requirements  --

- Think about what you know about the tasks being carried out
	- this is part of requirements modelling

- Think about what you know about the essential elements of the requiremens
	- this goes into requirements model



## -- Requirements -> Analysis  --

- Analysis activities use the documents output from the requirements gathering

- Identify what the system must do

- An analyst seeks to understand the organisation, requirements and objectives

- The esigner will seek to specify a system that fits the organisation, provides requirements and assists in meeting objectives


## -- Analysis Model  --

- The model must confirm what users want a new system to do

- It must be:
	- understandable for users
	- correct scope
	- correct detail
	- consisten between different diagrams and models
	- complete



## -- UML Diagrams --

- **U**nified **M**odelling **L**anguage

- We use UML diagrams to model:
	- software solutions
	- application structures
	- system behaviour
	- business procedures

- There are 14 different UML diagrams to model these behaviours


|      Structure Diagrams      |     Behavioural Diagrams      |
| :--------------------------: | :---------------------------: |
|        Class Diagrams        |       Use Case Diagrams       |
|      Component Diagrams      |       Activity Diagrams       |
|     Deployment Diagrams      |    State Machine Diagrams     |
|       Object Diagrams        |       Sequence Diagrams       |
|       Package Diagrams       |    Communication Diagrams     |
|       Profile Diagrams       | Interaction Overview Diagrams |
| Composite Structure Diagrams |        Timing Diagrams        |


#### Class Diagrams:

- A graphical notation used to construct and visualise OOP systems

- A type of static structure diagram that describes the structure showing:
	- classes
	- attributes / data-fields
	- operations or methods
	- relationships between objects


- What is a class?
	- a class is a blueprint for an object
	- OOP is about classes not about objects
	- a class defines what an object can be but isn't the object itself

- Class Diagram Example:
	- it represents a concept which encapsulates state and behaviour
		- each attribute has a type
		- each operation has a signature
		- class name is the only mandatory information


	![[Class-Diagram-Example.png|464]]

	![[Class-Op-Diagram.png|467]]


- Class Notation:
	- Class Name: 
		- name of class appears in first partition

	- Class Attributes:
		- attributes are show in the second partition
		- attribute type is shown second after the colon

	- Class Operators:
		- operators are shown in the third partition
		- they are services the class provides
		- the return type is shown after the colon

- Relationships Between Classes:
	- UML conveys how code should be implemented
	- If interpreted correctly, the code will reflect the intent of the designer
	- A class may be involved in one or more relationships with other classes

	![[Class-Relationships.png|343]]

	 - **Association:**
		- a structural link between two peer classes
		- there is an association between the two classes

	- **Inheritance / Generalisation**:
		- each instance of the specific classifier is and indirect
		- instance of the general classifer
		- an abstract class name shown in italics

	- **Realization:**
		- a relationship between the blueprint class and object
		- this object is said to realize the blueprint class

	- **Dependency:**
		- a special type of association
		- exists between two classes, changes of definites may cause changes to other

	- **Aggregration:**
		- it represents a "part of" relationship
		- many instances of one class can be associated with another
		- objects of one class and another class have seperate lifetimes

	- **Composition:**
		- a special type of aggregation where parts are destroyed when a whole part is destroyed
		- objects of one class live and die with another class
		- a class cannot stand by itself

	- **Cardinality:**
		- zero or one `0..1`
		- one to one `1`
		- one to many 
		- many to many

## -- User Stories --