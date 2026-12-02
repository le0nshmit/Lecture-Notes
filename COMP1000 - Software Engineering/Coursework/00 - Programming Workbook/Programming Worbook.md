
## Task 1 

**1a.** 

| **Variable** |   Value   |
| :----------: | :-------: |
|   result1    |     2     |
|   result2    | 2.3333333 |

**1b.**

The first operation does an integer division (7 / 3), which would return an integer (2) before then implicitly becoming a double. The second operation statically converts one of the operands to a double (7.0 / 3) which will return the decimal value (2.3333333333). But if the static cast was like `static_cast<double>(a/b)` the division would have happend before the cast meaning it still done integer division.

**1c.**


| **Information**  | Data Type |                                                                                                           Reason                                                                                                            |
| :--------------: | :-------: | :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: |
|   Person's Age   |  Integer  |                                                                               An age is a whole number which is represented but an 'integer'                                                                                |
| Price of Product |   Float   |                             A product has up to 2-decimal values, which can be represented by the smallest decimal data-type 'float', 32-bit, which can represent up to 7-significant decimals                              |
| Students Initial |   Char    |                                     A students initial is just a character, this means it can be represented by a 'char' data-type which is a 8-bit value, used to represent characters                                     |
|  User Logged In  |  Boolean  | A user logged in has two possible values 'logged in' or 'not logged in'. This is just like a switch 'on' or 'off'. Booleans represent values 'true' or 'false', which can represent the state of the user logged in or not. |


## Task 2

**2a.**

Output: 2:1

This is outputted due to the condition "mark >=60", which the value is 68. The reason why no other branches are executed is because it doesn't meet the specific condition, if the value was 70 then the first condition would be met and output "First"

**2b.**

Output: No Submission

This is outputted due to the first condition checking if submitted is false, if this is met then "No Submission" is output, which in our case is true. 

**2c.**

```
if (18 <= age && age <= 120){
	cout << "Valid\n";
} else{
	cout << "Invalid\n";
}
```

**2d.**

A switch statement would be used when checking the value of one variable. If statements are used to compare values with two or more values with more complex conditions. A switch is easier to read due to the less syntax and has less functionality.


*Switch Example:*

```
int option = 2;

switch case(option){
	case 1: add_student();break;
	case 2: modify_student();break;
	case 3: return 0;
}
```

In terms of a menu, the switch case is cleaner and easier to read, this is alot more readable than a chained if-else condition


*If-Else Example:*

```
int option = 2;

if (option == 1){add_student();}
else if (option == 2){modify_student();}
else if (option == 3){return 0;}
```

The chained if-else has a-lot more syntax and can be a bit more to read, this can also be more prone to human error due to increased syntax.



## Task 3

**3a.**

| Iteration | Value of *I* | Condition | Value of Iteration |
| :-------: | :----------: | :-------: | :----------------: |
|  ***1***  |      1       |   False   |         -1         |
|  ***2***  |      2       |   True    |         1          |
|  ***3***  |      3       |   False   |         0          |
|  ***4***  |      4       |   True    |         4          |
|  ***5***  |      5       |   False   |         3          |

**3b.**

The current program will be stuck in a forever loop as the condition will always be met. 

N is intialised to 5, with the loop checking if the value of N is greater than or equal to 0, which it is. It will run through the program outputting "N ", then incrementing it. This means that the program will continously run, to fix this the program should decrement N after each iteration.


**3c.**

```
int n = 5;

while (n>=0){
	cout << n << " ";
	--n;
}
```


**3d.**

A while loop continously runs until a condition is met, a for loop runs iteratively until a condition is met. This means a while loop can run continously forever whereas a for loop will eventually terminate.

A while loop is suitable for applications that need to run continously until a given condition like a user exiting 

A for loop is suitable for applications that know the range it needs to run, for the example in **3c**, a for loop would be more suitable as we know the given condition when N is equal to 0.



## Task 4

**4a.**

The value value is '51'. Array indexes start the first 'item' at 0, so for the current array with 5 'items', it would be from 0-4. Counting from the first 'item' at the left, it goes  0, 1, 2 which results in the value '51'


**4b**.

The valid index positions would be 0-4, this is because an array starts indexing at 0 instead of 1. This means that the index position 5 is out of range and doesn't exist.


**4c.**

The mistake is in the for loop condition, where I is less than or equal to 5. This means the iteration will be 0-5, which is incorrect as I explained before the array with 5 'items' will have indexes of 0-4 since indexing starts a 0. This means on the the last iteration it would be trying to grab a value out of range for the array.

```
for (int i=0; i<5; i++){
	cout << marks[i] << "\n";
}
```


**4d.**

```
int total=0;

for (int i=0; i<5; i++){
	cout << marks[i] << "\n";
	total += marks[i];
}

cout << "Total: " << total << "\n";
```



## Task 5

**5a.**

The parameters for `addBonus()` are two integer values, mark and bonus. `main()`  will pass the two integer values score which is 64 and extra which is 5. Score is being passed into the parameter score and extra is being passed into the parameter bonus.


**5b.**

it stores the sum of mark and bonus in an integer value called finalMark, finalMark is then returned from `addBonus()` and output in `main()`


**5c.**

|    Variable     | Declared Function | Initial Value |
| :-------------: | :---------------: | :-----------: |
|   ***score***   |      main()       |      64       |
|   ***extra***   |      main()       |       5       |
|   ***mark***    |    addBonus()     |     mark      |
|   ***bonus***   |    addBonus()     |     bonus     |
| ***finalMark*** |    addBonus()     |  mark+bonus   |


**5d.**

1) 15, 5

2) This is because when number is passed into `increase()` it initialises a new variable to store the value, if it was a pointer to number then it would interact with the value itself stored at the memory address, but instead it creates a whole new variable in a different memory slot


**5e.**

1) This allows the code to be easier to read, this will help the programmer debug the program as it can help explain what blocks of code are meant to do, seperating them into their functional sections.

2) This allows code to be reusable, decreasing human error in coding making the program less verbose. This helps the programmer by saving time programming and debugging, if an error is found they would only have to edit the one function instead of multiple sections where the same core functionality is used.


## Task 6

**6a.**

```
FUNCTION getInput ()
	OUTPUT "Enter First Num: "
	INPUT num1
	
	OUTPUT "Enter Second Num: "
	INPUT num2
	
	RETURN num1, num2
END FUNCTION

FUNCTION add (num1, num2)
	RETURN num1 + num2
END FUNCTION

FUNCTION subtract (num1, num2)
	RETURN num1 - num2
END FUNCTION

FUNCTION multiply (num1, num2)
	RETURN num1 * num2
END FUNCTION

WHILE true

	OUTPUT "1. Add Two Numbers"
	OUTPUT "2. Subtract Two Numbers"
	OUTPUT "3. Multiply Two Numbers"
	OUTPUT "4. Exit"
	OUTPUT "Enter choice: "
	INPUT choice

	SWITCH choice
		CASE 1 
			num1, num2 = getInput()
			OUTPUT add(num1, num2) 
		CASE 2
			num1, num2 = getInput()
			OUTPUT subtract(num1, num2) 
		CASE 3
			num1, num2 = getInput()
			OUTPUT multiply(num1, num2) 
		CASE 4
			RETURN
		DEFAULT
			OUTPUT "Invalid Option!"
	END SWITCH			
END WHILE

```




**6b.**

| **Function Name** | Purpose                                       |
| ----------------- | --------------------------------------------- |
| Add()             | To return the value of both inputs added      |
| Subtract()        | To return the value of both inputs subtracted |
| Multiply()        | To return the value of both inputs multiplied |


**6c.**

"7" would be an invalid choice since it is out the range of the menu, meaning there are no functionalities relating to the value "7". The program should handle unexpected inputs like this by displaying an appropriate error message to the user such as "Invalid Option", this lets the user know their mistake without exiting the program completely.


## Task 7

**7a.**


| Problem | What is wrong?                                                                                                                    | Why it is a problem?                                                                                                                                                                                                                                                                                  |
| ------- | --------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| 1       | The program does not exclude minus or zero numbers that aren't -1 such as (-4, -5, -3)                                            | The intended behaviour is meant to ignore non-positive numbers, this will affect the final calculation                                                                                                                                                                                                |
| 2       | The program does not explicitly convert one of the integers to a double before calculating in the return statement                | The programs intended behaviour is to return `double`, in the return statement it does integer division meaning it will return an integer value, if one of the integers was statically converted to the `double` data-type then it will return a decimal value like intended                          |
| 3       | The program does not exclude -1, it allows it to be entered to exit the loop but is still part of the calculation within the loop | This means -1 will affect the final calculation of the program, it needs to be excluded with an if-statement before adding num to sum                                                                                                                                                                 |
| 4       | The program does not intend to return 0.0 if the program has no whole numbers entered                                             | The program wanted to return "0.0" if no positive numbers are entered, if the solution for the first problem has been fixed, this means no numbers will be added to sum leaving sum to the value of 0. In the return statement this would leave sum / count (0/0) which would be result in an error.  |


**7b.**

```
double averagePositive() {
	int sum = 0;
	int count = 0;
	int num = 0;
	
	do { 
		cin >> num;
		
		if (num>0){
			sum += num; 
			count += 1; 
		}
		
	} while (num != -1); 
	
	if (sum==0){
		return 0.0;
	}
	
	return static_cast<double>(sum) / count; 
}
```


**7c.**

1) First I implemented an if statement to filter out any value that was equal to or less than 0. This would only allow positive values to be added to sum, this fixes the behaviour to what was intended.

2) Second I added an if statement to check if sum was equal to 0, if this was true then that would mean no positive numbers were entered, returning 0.0 before the other return statement performing the average calculation, if this wasn't added then an error would occur where there was a division with zero.

3) Last in the return statement calculating the average, I casted the sum into a double before it completed the division to ensure it returned a double value, if it was left alone this would mean that an integer would be returned due to integer division always returning an integer value.



## Task 8

**8a.**

| Test | Input Values       | Expected Result                                                                                                                            | Reason For Test                                                                                        |
| ---- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| 1    | 1, 5, 4, 9, -1     | I expect the program to return the sum of all the integer values divided by the count, excluding the -1 value due to it being a stop input | Test if the programs core functionality works and the stop input correctly                             |
| 2    | -5, -2, -7, -1     | I expect the program to return 0.0 and not try to calculate the average of these values                                                    | To test if the program correctly excluded non-positive values to prevent any errors within the program |
| 3    | 5, -1              | I expect the program to return the same value that has been input                                                                          | Test if the program functionality is not affected to the amount of values that are input               |
| 4    | 0, 5, -2, 1, 8, -1 | I expect the result of the program to correctly sum only the positive values, excluding non-positive values and the stop input             | To check if all test cases put together do not affect the functionality of the program                 |
| 5    | 2, 1, 0, -2,  -1   | I expect the program to exclude invalid values and only return the average of the positive numbers                                         | To test if the program correctly excluded values on the boundary of the valid/invalid values           |


**8b.**

Testing with one normal example doesn't test the programs full functionality / error handling. Boundary/Edge cases are important to test the proper use of input handling to ensure the program does not exit/crash with unexpected errors. A variety of tests is important to ensure the program has full control and handles any expected/unexpected results that may happen. If failed to do, the program can have severe consquences. For example if testing an input that needs to fit within 1-100, boundary cases are useful such as 1, 100 to check if the program does count these as valid inputs. Edge cases are useful such as 0, 101 to ensure the program counts these as invalid inputs. 