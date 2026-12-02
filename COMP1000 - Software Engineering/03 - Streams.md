
## Contents:


## -- What are streams? --

A stream is an abstraction that represents a sequence of data. It is essential for file operations, data processing and interfacing with external devices.

#### Types:

- **Input Streams:** used for reading data from files or input
- **Output Streams:** used for writing data to files or other destinations
- **Update Streams**: can be used for both input and output operations

#### Purpose: 

- Simplify data handling
- Provide a uniform interface for I/O operations


#### **Buffering in Streams**:

Buffering is the process of storing data in a memory are called a buffer while it is being transferred

It reduces the number of direct read/write operations on hardware, enhancing performance


#### Buffered VS Unbuffered:

Buffered streams temporarily hold data in a buffer, improving efficiency for large data transfers

Unbuffered streams handle data directly without intermediate storage, used where immediate processing is required




## -- Streams in C --

#### **Characteristics**:

- Included through ***stdio*** library
- Handles streams as pointers to ***FILE*** objects
- Operations are generally function based

#### **Standard:**

- **stdin**: standard input stream
- **stdout**: standard output stream
- **stderr**: standard error stream

#### File I/O:

**Create File Pointer** - ```FILE *pFile = fopen(<path>, <mode>)```

**Modes** - 

(" r ", read file)  
(" w ", write file)  
(" a ", append file)  
(" r+ ", read and write)  
(" a+ ", read and append)
(" w+ ", read and write, truncate to zero length)  

**Functions**:

- fopen(): used to open a file with a specified path and mode
- fclose(): used to close a file
- setbuf(): configured buffering of a stream

**Importance of Closing Files:**

- Resource Management: 
- Data Corruption: 
- Consistent State: 

**Error Handling**:

- **fopen() Pointer**
	- Check if pointer is NULL
	- `if (pFile == NULL) {}`

- **fclose() Return**
	- Check if fclose returns 0
	- `if (fclose(pFile) !=0){}`



## -- Streams in C++ --

#### **Characteristics**:

- Included through ***iostream*** library
- Handles I/O operations

#### Iostream Components:

- **cin**: standard input stream
- **cout**: standard output stream
- **cerr**: standard error stream
- **clog**: standard log stream


**CIN Object**:

**cin** stands for console input, it is used to retrieve input from the standard input device

It waits for the user to input data and press enter, assigning the value to a variable

Advantages:

- supports reading a wide variety of data-types
- skips leading whitespace and stops at the next space or newline


**COUT Object**:

**cout** stands for console output, it sends data the to standard output device

It is commonly used to display messages, values of variables and formatted output to the console

Advantages:

- supports reading a wide variety of data-types
- allows formatted output using manipulators (endl, setw)


**CERR Object**:

**cerr** stands for console error, this stream outputs error messages directly to the console

It is unbuffered unlike cout, cerr. This means the output is immediately flushed and displayed to the console.

It's ideal for runtime errors, making it easier for users/developers to diagnose issues


**CLOG Object**:

**clog** stands for console log, it is primarily used for logging purposes

It is best suited for logging information during program execution which may not require immediate display

| Stream | Purpose | Buffered/Unbuffered |    Use Case    |
| :----: | :-----: | :-----------------: | :------------: |
| `cin`  |  input  |      buffered       |   user input   |
| `cout` | output  |      buffered       | regular output |
| `cerr` |  error  |     unbuffered      | error messages |
| `clog` | logging |      buffered       |  log messages  |


#### Iostream Benefits Over Stdio:

- **Type Safety:** C++ iostream supports type-safety operations, it automatically recognised the data type being processed which reduces the risk of errors

- **Ease of Use**: Stream based I/O operations are simpler and more readable compared to the printf and scanf functions

- **OOP**: Streams in C++ are objects, which means they can be easily passed to functions, manipulated and extended

- **Flexibility**: Allows formatted output through stream manipulators


#### Stream Manipulators:

Stream manipulators format the output in specific ways, they can help improve readability for users by formatting the output, common manipulators include:

- **endl** inserts a new line and flushes the stream
- **setw** sets thewidth of the next output field

x 