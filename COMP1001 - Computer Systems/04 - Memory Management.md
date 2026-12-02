
## Contents:

1) Memory management
2) Memory layout of programs
3) Stack
4) Heap
5) Virtual Memory




## -- Memory Management -- 

####  **What is it?**

*Memory Management* is the task carried out by the OS and hardware to accomodate multiple processes in main memory

- This ensures that a program does not conflict memory that is currently being used by other programs by keeping track of what addresses of memoru are being used by what.

- It maps processes to memory locations

- It allocates / deallocates memory space as requested / required


The size of main memory is limited. In most schemes, the kernel occupies some fixed portion of main memory and the rest is shared by multiple processes


#### Introduction

Memory management is a form of resource management applied to the computer memory. 

Each process has its:
- source code
- data

Both are stored into memory, the CPU reads data from memory as well as writes data to it.

For a program to execute a process, it has to be loading into memory by the program loader.

The executable file cotnains the program that consists of serveral regions of the program:

- executable code
- initialised variables
- zero-filled variables
- dynamically allocated data


#### Linking

Complete programs are rarely compiled from a single file of code. Normally they use:
- functions spread across multiple files
- libaries

The seperately compiled files are linked together to create the final executable file, this is called linking



## -- Memory Layout --

A program refers to code that is stored in a file

A process is a prgram plus its execution content, this includes:

- the processes memory map, this identifies the various regions of memory that has been allocated to the process

Before a program starts its execution, it needs memory for its code and (un)-initialised data.

When the program is loaded into memory, additional space is needed for dynamically allocated data and the stack

[ ] **Text**: contains the compiled code - read only

[ ] **Initialised Data**: contains the global and static variables that are initialised by the programmer

[ ] **Uninitiased Data**: contains the global and static variables that are initialised to zero or they do not have explicit initialisation

[ ] **Stack**: it is a last in first out (LIFO) structure that stores temporary variables created by each function

- every time a function is called, its local data, function arguments and return values are pushed onto stack
- every time a function exists, all its locl data are freed
- this is done automatically
- limited size - normally 1MB

[ ] **Heap**: contains all data allocated dynamically

- this is done by the programmer - malloc, calloc, realloc
	- when memory is allocated in heap, it has to deallocated using the free() function, if not then a memory leak occurs
	- the contents are accesible by any function
	- there are no size restrictions



## -- Stack --


The stack is a limited size of storage on the memory used to hold data such as:

- local variables
- function parameters
- return addresses
- function call frames

#### Example

```
int function1(int i, int t){
int g=4; 
float pi=3.14159265;
float res=0.0;
//… 
return res; 
} 

int main(){
//… 
int out=function1(3, 6);
//… 
return 0;
}
```

Stack frame for function1(3,6):

╔══════╗    
║                ║     return
║                ║     address
╚══════╝
╔══════╗    
║                ║     3
║                ║     
╚══════╝
╔══════╗    
║                ║     6
║                ║     
╚══════╝
╔══════╗    
║                ║     4
║                ║     
╚══════╝
╔══════╗    
║                ║     pi
║                ║     
╚══════╝
╔══════╗    
║                ║     0.0
║                ║     
╚══════╝

#### Why is it important?

The stack allows our system to store data currently being used:

- Nested subroutines
- Function local variables




## -- Heap -- 

The heap contains dynamically allocated data that is managed by the programmer

#### Malloc:

Allocates a block of memory without initialising it (leaving garbage values).

malloc: `void *malloc(size_t size)`

- `size`: an unsigned int representing size of values contained

malloc int: `(int*)malloc(sizeof(int))`

- stores 4 integer values



#### Calloc:

Allocates a block of memory and initialised all values to zero.

calloc: `void *calloc(size_t num, size_t size)`

- `num`: an unsigned int representing amount of values contained
- `size`: an unsigned int representing size of values contained

calloc int: `(int*)malloc(4 * sizeof(int))`

- stores 4 integer values


#### Realloc:

Takes a pointer of an allocated array and reallocates the bytes.

realloc: `void *realloc(void *ptr, size_t size);`

- `*ptr`: a pointer that represents a dynamically allocated array
- `size`: an unsigned int representing size of values contained

realloc int: `(int*)realloc(pNums, 10 * sizeof(int));`

- reallocates 10 items into the pNums array (40 bytes)


#### Free:

When dynamically allocated memory is not needed, then we should deallocate it.

calloc: `void free(void *ptr);`

- `ptr`: a pointer that represents the array we want to free

If we don't free memory when it's no longer needed, this can lead to a memory leak

Memory leaks waste memory resources and can lead to allocation failures and bugs


#### Error Handling:

If malloc/calloc cannot allocate the memory requested, it will return NULL

int * nums = (int*)malloc(5 * sizeof(int))

if (nums == NULL){
	printf("Memory not allocated\n");
	return -1;
}