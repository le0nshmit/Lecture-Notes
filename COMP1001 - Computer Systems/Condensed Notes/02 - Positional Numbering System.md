## Content:

1) Positional Numbering Systems
	- Decimal System
	- Binary System
	- Octal System
	- Hexadecimal System
2) General Case
3) Binary Addition 
4) Binary Multiplication

For Decimal and Octal:

1) Starting from the LSB (0), multiply each digit by (2 - decimal, 8 - octal) while incrementing the power fold, starting at 0.
2) The sum of these values is the result

For Hexadecimal:

1) Split the binary into 4-bit chunks
2) Convert each chunk into decimal
3) Convert values to letters representation if needed



## Decimal System

**Decimal** is base-10, meaning its possible digits are 0-9


**Convert To Another Base:**

1) Divide the value by the base subscript
2) Multiply the remainder by the subscript, that value is the result. For binary if there is a remainder, that represents 1. Carry the result of the division
3) Divide the result again and repeat until 0



## Octal System

**Octal** is base-8, meaning its possible digits are 0-7


**Convert To Another Base:**

To Decimal:

1) Starting from the LSB (0), multiply each digit by 8 while incrementing the power fold, starting at 0.
2) The sum of these values is the result


To Binary:

1) Split each digit into an 3-bit binary value (0-7)
2) Put the binary values together 



##  Hexadecimal System

**Hexadecimal** is base-16, its possible values are 0-15. The digits 10-15 are represented by letters (A, B, C, D, E, F)


**Convert To Another Base:**

To Decimal:

1) Starting from the LSB (0), multiply each digit by 16 while incrementing the power fold, starting at 0.
2) The sum of these values is the result

To Binary:

1) Split each digit into an 4-bit binary value (0-15)
2) Put the binary values together 