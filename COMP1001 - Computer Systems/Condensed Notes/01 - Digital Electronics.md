
## Content:

1) **[[#How Computers Are Made]]**
2) **[[#Digital Computing |Digital Computing]]**
3) **[[#Truth Tables |Truth Tables]]**
4) **[[#Logical Gates|Logical Gates]]**
5) **[[#Boolean Axioms and Theorems|Boolean Axioms and Theorems]]**



## How Computers Are Made

Computers are made from alot of **transistors**. 

These transistors have two possible values, **1** or **0**, **True** or **False**.


## Digital Computing

Computers use **digital logic** by converting **binary signals** (1s and 0s), processed through **logic gates**

**Digital Logic:**

- **Physical** - transistors wired together to form logic gates
- **Logical** - rules that dictate how gates are combined


## Truth Tables

A mathematical table that lists every possible combination of values

**5 Standard Connectives:**

- Negation - *not*
- Conjunction - *and*
- Disjunction - *or*
- Exclusive Disjunction - *xor*
- Implication - *if* ... *then* ...
- Biconditional - ... *if and only if* ...


## Logical Gates

**NOT** - outputs opposite of input
**AND** - outputs 1 if both inputs are 1
**OR** - outputs 1 if one or more are 1
**XOR** - outputs 1 if inputs are different
**NAND** - opposite of and
**NOR** - opposite of or


## Boolean Axioms and Theorems

**Axioms** are definitions of three logic operations (AND, OR, NOT)

**Boolean Theorems** are rules derrived from axioms


#### **Boolean Axioms:**

1)  **Identity Property** 
	- *OR* with 0 leaves it unchanged
	- *AND* with 1 leaves it unchanged
	- *OR* with 1 produces 1
	- *AND* with 0 produces 0

2)  **Complement Property**
	- *OR* with its inverse is 1
	- *AND* with its inverse is 0

3)  **Involution Property**
	- Applying *NOT* twice leaves original value

4)  **Commutative Property**
	- *OR* and *AND* are symmetric

5)  **Associative Property**
	- The way you group *(OR)* or *(AND)* does not matter


#### **Boolean Theorems:**

1) **Indeompotent Law**
	- The same operation twice with the same value does nothing

2) **Absorption Law**
	- A smaller term becomes redundant as it does not affect the output

3) **Distributive Law**
	- *AND* distributes over *OR*, and vice versa. Just like bracket expansion

4) **De Morgan's Law**
	- Invert *OR* or *AND* operation will result in opposite logic with inverted signals