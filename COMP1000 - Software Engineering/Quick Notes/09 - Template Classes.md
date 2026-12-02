

## Objective:

- Undestand template classes:
	- understand concepts and how to create
- Explore practical applications
	- enhance flexibility, reusability and type safety
	- design data algorithms
- Familiarise with STL


## Function Overloading:

A feature that allows multiple functions to have the same name but differ in params

Compiler distinguishes based on param list, enabling the correct func to be called

##### Example:

```
class Printer{
	public:
		void print(int num){
			cout << "Integer: " num << "\n";
		}
		
		void print(double num){
			cout << "Double: " num << "\n";
		}
		
		void print(string text){
			cout << "String: " text << "\n";
		}
};
```

##### Advantages:

- Code Readability:
	- clean and intuitive 
	- consistent function name

- Flexibility:
	- allows different arg types


## Operator Overloading:

Enables intuitive syntax when working with objects such as comparing two custom objects directly

##### Example:

Overloading '+' to add two Vector objects

```
class Vextor{
	int x, y;
	
	public:
		Vector(int a, int b): x(a), y(b) {}
		
		Vector operator+(const Vector& v){
			return Vector(x + v.x, y + v.y);
		}
};
```


## Pointers for Dynamic Objects

Dynamic Object Creation:
- dynamic instantiation creates objects at runtime allowing flexibility

Why pointers?:
- Allows control over object lifetime

Syntax:
- Objects created using `new` keyword
- Example: `ClassName* ptr = new ClassName();`

##### New Operator:

Purpose:

- Allocates memory dynamically from heap and returns pointer
- Initialises the object, calling its constructor

Advantages:

- Provides flexibilty for creating objected needed


##### Delete Operator:

Purpose:

- Frees memory allocated by new, preventing mem leaks
- Calls destructor to clean up resources 

Syntax:

```
Car* pCar = new Car();
delete pCar;
```



## Mem Allocation for Arr Obj:

Dynamically create arrays of objects where size is determined at runtime

Example:

```
int size = 5;
Car* carArr = new Car[size];
```

Deleting Arr:

```
delete[] carArr;
```


## Key Points:

- Dynamic Instantation
- New and Delete
- Best Practices:
	- always pair `new` with `delete`
	- use delete[] for arrays


## Composition:

#### What is it?:

A design principle where one class includes an instance of another as a member

**Example:**

A car class might contain an engine class

```
class Engine {

};

class Wheel {

};

class Car{
	Engine engine;
	Wheel wheels[4];
	
	public:
		Car() {
		
		}
};
```


**Composition vs Inheritance:**

Comp is used to represent relationships where on class is part of another

Inheritance represents an "is-a" relationship


#### Benefits:

- Code Resuability
- Flexiblity
- Encapsulation
- Real-World Analogy
	- a computer class composed of CPU, Memory and Storage classes. Each component can vary without changing overall structure.


#### Practical Applications:

- Complex Objects:
	- house - composed of rooms, library - composed of books and employees

- Data Encapsulation and Modularity:
	- allows modular design
	- encapsulates details within each component class

- Dynamic Flexibility


## Seperating Class Declaration and Definition:

- **Improves Code Organisation:** keeps the class interface (declarations) in one place and implementation (definitions) in another

- **Enhances Reusability**: separating declarations, other files can reference class without needing full code

- **Reduces Comp Time:** only filesthat include decleration need to recompile when header changes

#### Using Header Files for Declarations:

Contain the declaration of the class including its member functions and attributes

Serves as interface of class only exposing what other files need

**Example:**

```
#ifndef CAR_H
#define CAR_H

class Car {
	public:
		Car();
		void accelerate();
	
	private:
		int speed;
};

#endif
```


#### Using Source Files for Definitions:


**Example:**

```
#include "Car.h"

Car::Car() : speed(0) {}

void Car::accelerate() {
	speed += 10;
}
```


#### Benefits of Header and Source:

- Organised Codebase
	- keeps declerations separate from definitions
- Reusability
	- header files allow other code to use class without accessing entire implementation
- Improved Compilation Time



## Why Templates?:

Example Without:

```
int maxInt(int a, int b){
	return (a > b) ? a : b;
}

double maxDouble(double a, double b){
	return (a > b) ? a : b;
}

string maxString(string a, string b){
		return (a > b) ? a : b;
}
```

The same logic copied per type...


##### What are templates?

- Allows functions and classes to operate with generic types, enabling reusability

- Often used for collections, data structures and algorithms

##### Benefits:

- Code Reusability

- Flexibility

##### Common Use Case:

- Standard Tempalate Library (STL) uses templates to provide flexibile data structures like vector, stack and map


##### Function Templates:

One function for any type

```
template <typename T>
template T getMax(T a, T b) { 
	return (a > b) ? a : b; 
} 

int main() { 
	cout << getMax(3, 7); // 7 
	cout << getMax(2.5, 1.5); // 2.5 
	string s1 = "cat", s2 = "dog"; 
	cout << getMax(s1, s2); // dog 
	
		// Explicit type also works: cout << getMax(4, 2.5); 
}
```


**Syntax:**

- Templates are defined with the template keyword followed by a placeholder for data type

- Explanation:
	- `<typename T>`, T is a placeholder for any data type and can be replaced by actual types, when creating and object of the class
	- The `template` keyword signals that the class is a template


#### Non-Type Parameter Example:

```
template <typename T, int Size>
class FixedArr {
	private:
		T data[Size];
	public:
		int size() const { return Size; }
		
		T& operator[] (int i) {
			return data[i];
		}
};

int main(){
	FixedArray<double, 5> marks;
	marks[0] = 72.5;
	cout << marks.size();
}
```


## Template Parameter Deduction:

**Definition:** 

C++ deduces templates types based on function arguments, symplifying calls

- Example: `template<typename T> void func(Tx);`



## Creating Simple Template Class:

```
template <typename T>
class Box{
	private:
		T value;
		
	public:
		Box(T v) : value(v) {}
		T getValue() {
			return value;
		}
};
```

## Using Template:

```
#include <iostream>
#include <string>

int main() {
	Box<int> intBox(42);
	Box<double> priceBox(9.98);
	Box<string> nameBox("Plymouth");
	
	std::cout << intBox.getValue() << "\n";
	std::cout << priceBox.getValue() << "\n";
	std::cout << nameBox.getValue() << "\n";
}
```




