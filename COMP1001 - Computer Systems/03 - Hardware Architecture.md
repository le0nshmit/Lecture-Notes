## Content:

1) Von Neumann Architecture
2) What is the CPU?
3) How CPU work?
	- Arithmetic Logic Unit (**ALU**)
	- Control Unit (**CU**)
	- Bus
	- Memory
	- Registers
	- Clock
4) Main memory
5) How does memory connect with CPU?
6) Basic assembly instructions
7) Machine Language




## -- The Von Neumann Architecture --

Most computers are based on the ***Von Nemuann Architecture***.

It is composed of three characteristics:
1) The computer consists of four main sub-systems:
	- Memory
	- ALU
	- Control Unit
	- I/O System
2) Program is stored in memory during execution
3) Program instruction are executed sequentially


#### **Memory:**

- Loads / stores current data and program


#### **Processor**:

**Arithmetic Logic Unit:** performs arithemtic  / logic operations
**Control Unit**: executes FDE cycle (Fetch, Decode, Execute)
**Registers**: small memory with specific purposes 
**Clock:** regulates instruction execution / synchronizes components


**Input / Output:**

Handles peripherals (keyboard, mouse, microphone, storage, etc)


## -- Central Processing Unit (CPU) --

Responsible for **fetching** program instructions, **decoding** each instruction that is fetched, and **executing** the indicated sequence of operations known as the FDE cycle.

The **CPU** is made up for four key components that work together.


### Fetch-Decode-Execute:

1) The memory address helf in the **program counter** is copied into the **memory address register**
2) The address in the **program counter** is then incremented, holding the address of the next instruction to be fetched
3) The processor sends a signal along the address bus to the memory address held in **memory address register**
4) The data held in the memory address is sent to the **memory data register**
5) The data is copied from **memory data register** to **current instruction register**
6) The data in **current instruction register** is decoded and executed, where results are stored in the **accumulator**
7) The cycle then repeats


### Arithemtic Logic Unit:

The **ALU** carries out ***logic operations*** (comparisons) and ***arithmetic operations*** (add, shift, multiply)

**The ALU must know:**
1) Which operation to perform
2) Where the input data is
3) Where to store ouput
4) All above provided by the **Control Unit**

**The ALU performs:**
1) Integer arithmetic operations
	- Add
	- Subtract
	- Increment
	- Decrement
2) Bitwise logical operations
	- AND
	- OR
	- XOR
	- NOT
	- Arithemtic / logical shift
	- Rotate

ALUs can often handle multiplcation of integer values, since the result is an integer. But they do not typically perform division operations due to floating point results. The **floating-point unit** (FPU) performs operations on float point values.

Modern CPUs may have separate units to perform multiplication faster.


**Arithmetic Shift:**

When shifting to the right, the leftmost bit (the vacant MSB -- Most Significant Bit/Byte) is filled with the value of the previous MSB
- ideal for signed two's complement

**Logical Shift**:

The vacant bits are filled with zero
- the logical and arithmetic left-shifts are exactly the same
- ideal for unsigned binary numbers


### Control Unit:

The control unit handles the central work, which contains two registers:
- **Instruction Register** (IR): current instruction to be executed
- **Program Counter** (PC): address of the next instruction

It's responsible of executing the correct instruction and organises the function units appropriately.

In every clock cycle the CU:
- Loads fromn memory the next instruction to be executed -- PC contains the address
- The instruction is stored into the IR and is decoded
- The CU sends the appropriate signals to the ALU, memory and I/O devices in order to execute the instruction
- The CU increments PC to the next instruction


### Registers:

In a computer the register is the fastest memory, they are fast stand-alone storage locations that temporarily hold data


##### **< General-Purpose Registers >**

These are used for storing temporary data, operands and addresses during arithemtic and logic operations

Within *General-Purpose* registers there are 3 types:

**Data Registers:** 

Data registers consist of four 16-bit data registers used for arithmetic, logical and other operations. There are 4 types of data registers:

- **AX**: this is the ***Accumulator Register***. Its 16 bits are split into two 8-bit registers, **AH** (Upper Half) and **AL** (Lower Half). It is used in arithmatic, logic and data transfer instructions.

- **BX:** this is called a ***Base Register***. Its 16 bits are split into two 8-bit registers, **BH** (Upper Half) and **BL** (Lower Half). It typically includes a data pointer for indirect addressing that is based, based indexed or register indexed.

- **CX**: this is known as the ***Count Register***. It is 16 bits that are split into two 8-bit registers, **CH** (Upper Half) and **CL** (Lower Half). This acts as a counter for loops, shift/rotate instructions and string manipulation both use the ***Count*** register as a counter.

- **DX**: this is known as the ***Data Register***. It is 16 bits that are split into two 8-bit registers, **DH** (Upper Half) and **DL** (Lower Half). It is used for I/O operations but can be used as a port number. It is also applied to division and multiplication.



**Pointer Registers:** 

Pointer registers consist of 16-bit left sections (**SP BP**) and 32-bit (**ESP EBP**) registers.

- **SP**: this is known as the ***Stack Pointer***, which holds the stack pointer offset to identify the current top of the stack. It ensures the processor knows exactly where to place or retrieve data in a **Last-In, First-Out** (LIFO) structure. 

- **BP**: this is known as the ***Base Pointer*** which is used to point data in the stack segments. **BP** is utilized to access data in the other segments, unlike **SP**. It is used to access data such as function parameters, local variables, etc.



**Index Registers:** 

Index registers are primarily used to modify operand addresses, enabling efficient access to data structures.

- **SI**: this is the ***Source Index***, used to identify memory addresses in the data segment that it is addressing. Therefore, it's simple to access successive memory locations when we increment contents of **SI**. Relative to the data segment, it has an offset.

- **DI**: this is the ***Destination Index***, the function is identical to the of **SI**. String operations are a subclass of instructions that employ **DI** to access the memory specified by **ES**. It is generally used as a destination index for string operations.



##### **< Special-Purpose Registers >**

These are registers that are designed for specific functions.

- **PC**: this is the ***Program Counter***, this register holds the memory address of the next instruction to be fetched and executed, which automatically increments or updates during control flow changes

- **MAR**: this is the ***Memory Address Register***, it holds the address of the memory location being accessed

- **MDR**: this is the ***Memory Data Register***, this register holds the data being transferred to or from memory

- **CIR**: this is the ***Current Instruction Register***, this holds the current data being decoded or executed



##### **< Segment Registers >**

These are registers that hold the segment address of various items. These can only be set by general-purpose registers or special instructions. 

- **CS**: this is the ***Code Segment Register***, this points to the memory location containing executable instructions

- **DS**: this is the ***Data Segment Register***, this points to the memory lcoation storing program data and variables

- **SS**: this is the ***Stack Segment Register***, this points to the memory area used for the stack, including return addresses and local variables

- **ES**: this is the ***Extra Segment Register***, this provides additional segment which is often used for string operations

- **FS GS**: these are general-purpose segments; in x86-64 architecture, they are primary used for **Thread Local Storage** (TLS) aswell as system-specific data



##### **< Flag Registers >**

These registers store bits that indicate the state of the processor and results of arithmetic or logical operations.

**Status Flags:**

- **CF**: this is the ***Carry Flag***, this indicated an unsigned carry or borrow

- **PF**: this is the ***Parity Flag***, this is set if the lowest byte result contains an even number of bits

- **AF**: this is the ***Auxiliary Carry Flag***, this indicated a carry between bits 3 & 4, relevant to BCD arithmetic

- **ZF**: this is the ***Zero Flag***, this is set when the result is zero

- **SF**: this is the ***Sign Flag***, this copies the most significant bit of the result

- **OF**: this is the ***Overflow Flag***, this indicates signed arithmetic flow


**Control Flags:**

- **TF**: this is the ***Trap Flag***, this enables single-step debugging behaviour

- **IF**: this is the ***Interrupt Flag***, this controls whether maskable hardware interrupts are enabled

- **DF**: this is the ***Direction Flag***, this controls whether string instructions process data forwards or backwards




### Clock:     

The clock measures the frequency at which the CPU executes instructions in hertz (MHz, GHz), a clock at 3.5GHz performs 3.5-billion cycles per second

![[Clock-Tick.png|Clock-Tick.webp]]
`CPU Freq = 1 / clock period`

The beginning of each cycle is when the clock goes from 0 to 1. All timing are measured in terms of the clock cycles, e.g an addition needs two cycles. A 1GHz clock speed means the processor executes 1-billion cycles per second; this translates to a single cycle lasting 1 nanosecond (10<sup>-9</sup> seconds)

A typical modern system now has many different clocks running at different (but related) speeds for different use cases, e.g system (memory) bus, L2 cache  bus, PCI bus

### Buses:




## -- Main Memory --

The main memory, commonly known as **RAM** (Random Access Memory) is a high-speed, volatile memory component meaning it needs continous power to retain data. It is used to store current data being used by the processor. It acts as a rapid bridge between the processor and long-term storage devices like HDDs and SSDs. It consists of memory cells (storage units) of a fixed size; each cell has an address associated with it.


Key Characteristics:

- **Volatile**: it is volatile memory meaning it loses any stored data when it has no power
- **Direct Access**: the CPU can directly and quickly read from or write to any location in memory
- **Function**: it stores the OS kernel, active application code and working data to ensure efficient multitasking
- **Types**: common technologies include **DRAM** (Dynamic RAM) for general system memory and **SRAM** (Static RAM) for high-speed CPU caches, along with **ROM** (Read-Only Memory)


## -- Main Memory ↔ CPU --



## -- Basic Assembly Instructions --



## -- Machine Language --