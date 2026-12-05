
## Outline

1) What is an OS?
2) What is the role of the OS?
3) What are the parts of the OS?
4) Comparison of different OS kernels


## What is an OS?

A program that acts as an intermediary between a user and computer hardware

**OS Goals:**
- Execute user's programs
- Make computer more convenient to use
- Use hardware in efficient way

It is software that allows users to run other applications

- provides routines to read/write from disk, output to screen
- manages I/O devices


#### Computer System:

- **Hardware**: provides basic computing resources
- **OS**: controls and co-ordinates use of hardware
- **Applications**: programs ran by the user
- **Users**: people, machines and other computers


#### OS Definition - no clear definition:

- OS is a resource allocator

- OS is a control program


#### Thread, Process and Program:

**Program:**

- Executable file containing a set of instructions

**Process:**

- An executing instance of a program

**Thread:**

- Smallest executable unit of a process
- A process can have multiple threads
- Threads of the same processes share memory


#### OS Classification:

- Multi-User OS

- Multiprocessing OS

- Multithreading OS

- Real Time OS



## What is the role of the OS?


**Resource Allocation**
- Manage the computers resources
- CPU, RAM, I/O


**Process Management**
- Create, load, execute, suspend, resume and terminate processes
- Switch among multiple processes (scheduling)
- Allocate / deallocate resources
- Each process receives enough of the processors time


**Memory Management**
- Ensure program memory doesn't conflict
- Map processes to memory locations
- Allocate / deallocate memory space as requested/required


**I/O Device Management**
- Manages  access to I/O devices
- Drivers translate OS requests to specific hardware operations


**File Management**
- File create/delete
- Support for hierarchal systems
- Update/retrieve operations
- Mapping of files to secondary storage


**Provide a UI**
- GUI
- CLI


**Process Communication**
- Kernel provides methods called Inter Process Communication (IPC)


**Security**
- Authentication
- Authorisation


**Sechduling**
- Kernel uses scheduling algorithms to determine which process running and runtime
- Algorithm sets priority
- Kernel assigns a time slice to every program


**System Calls and Interrupt Handling**
- Mechanism to request a service from OS
- Interface between OS and user program 
- System calls include close, open, read, wait and write



## What are the parts of an OS?

There are four mains parts

**Kernel**: 'brain' of the OS
**Device Drivers**: allows OS to communicate/control
**User Interface:** GUI, CLI
**System Utilities**: programs responsible for specialised tasks


#### Booting Process:

The boostrap program is loaded at power-up / reboot

- Typically stored in ROM or EPROM - firmware
- Initialises system including CPU registers, device controllers and memory
- Locates and loads OS system kernel and starts exec of first process



#### The Kernel:

Core component of the OS

Handles communication between Software and Hardware.


**User Space**: a set of locations where normal processes run

**Kernel Space**: location where the code of the kernel is stored and runs

- proceses under user space only have accesses to limited part of memory, kernel has access to all
- user space doesn't have access to kernel space
- user space can only access a small part of the kernel via system calls


## Comparison of different OS kernels 


**Monolithic Kernel**: most OS services run in a single kernel address space

- support dynamically loadable modules
- can invoke functions directly
- examples: unix, linux

**MicroKernels**: only essential services run in kernel space

- services like device drivers run in user space
- servers are kept separate and run in different address spaces
- servers invoke services via IPC
- examples: QNX, MINIX 3



## Memory

#### What is Memory Management?

The task carried out by OS and hardware

- ensures program does not conflict with memory being used by other programs
	- keeps track of which parts of memory are being used, by what
- Map processes to memory locations
- Allocate / deallocate memory space as requested/required


#### Swapping

Sometimes main memory doesn't have enough storage to hold pages of active processes 

Swapping is the process of moving memory contains between main memory and secondary storage 

- Swap Out: OS moves inactive memory pages from RAM to swap space, freeing up physical memory

- Swap In: OS moves pages needed back into RAM

Traditionally, swapping involved moving whole processes, modern OS typically move individual memory pages

Swapping introduces performance overhead due to secondary storage being much slower than RAM


#### Virtual and Physical Memory

Physical memory is limited, normally 4-16GB

A program may require an address larger than the available space 

This is why programs use virtual memory addresses and not phyiscal

- The OS maintaings mapping between virtual and physical addresses; MMU performs address translation
- Virtual memory is normally divided into 4kb pages
- Using virtual addresses allows to have memory protection
	- allows systems to give processes its own memory spaces isolated from others


#### Virtual Memory

Enables programs to execute without requiring entire address space to reside in physical memory

- efficient utilisation of main memory
- flexibility
- security

Challenges can also arise

- page faults
- address translation from virtual to physical
- this is why MMU is needed


#### Process States

A process can be in one of several states

- Running: prcoess is using CPU and memory resources
- Ready: process is ready to run
- Waiting: cannot run because its waiting for an event


#### Context Switch

When the CPU switches to another process then
- system must save state of previous process
- load the saved state for new process

Context-switch time is an overhead
- no useful work while switching

Time is dependent on hardware support


#### Interrupts

Signals sent to the CPU by external devices

When interrupt, CPU suspends execution of current task and services interrupt

**Hardware Interrupts:**

- generated by hardware devices (transferring data from disk)

**System Calls:**

- generated by programs that request a system call

**Exceptions:**

- generated by CPU to indicate an error



#### Scheduling


**Objectives:**

- Ensure fairness
- Maximise throughput
- Minimise turnaround time
- Maximise CPU utlisation
- Maximise resource allocation
- Prevent starvation
- Minimise response time
- Provide consistent response time
- Fast / predictable response times are important under some conditions

**Algorithms:**

- First Come, First Served
- Shortest Job First
- Priority Scheduling
- Shortest  Remaining Time
- Round Robin
- Pre-emptive
- Non Pre-emptive



#### Virtualisation

The process of running an instance of a computer system in a layer abstracted from the actual hardware

- Relies on software
- Independant computing environments
- Host many virtual computers

The **VMM** or hypervisor software decouples the VMs from the host

- provides VMs with a virtual hardware interface
- dynamically allocates computers resources to each VM


**Benefits**:

- Host is protects from VM
- Freeze or suspend running a VM
- Run multiple OSs on a single machine
- Can increase overall resource utlisation and availability