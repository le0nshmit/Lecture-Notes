

## Contents:

1) Instruction Pipeline
2) Instruction Pipeline Hazards


## -- Instruction Pipeline -- 

The FDE cycle (fetch, decode, execute) uses a different functional unit, but the units are idle most of the time.

We shouldn't have to wait for an entire instruction to complete before we can re-use the function units, pipelining solves that inefficiency

Pipelining is a general technique that is applied to our everyday life, not just computers

Pipelining can increase throughput, but increases latency due to added overhead 

**Throughput**: number of instructions completed per clock cycle

**Latency:** the time it takes for a single instruction to travel from input to output

#### **What is Overhead?**

Pipeline overhead refers to additional time or resources required to mange the pipeline stages. Overhead primarily consists of pipeline register delay and clock skew.

Imagine a clock cycle, from one rising edge to another. There are 3 relevant steps within this clock cycle.

1) **Data Release**: at the rising clock edge the previous register releases its data
2) **Data Processing**: logic processes the data during the clock cycle 
3) **Data Store**: the next rising clock edge, the current pipeline register captures the output 

**Cycle 1** 

Register A   →   Logic   →   Register B

   *Release*     →  *Process*  →    *Store*

**Cycle 2**

Register B  →   Logic    → Register C

   *Release*     →  *Process*  →    *Store*

**Clock-to-Q:**

However at the rising clock edge, the register doesn't immediately output its stored data, it takes a small amount of time for the registers output (Q) to become valid. This is referred to as the clock-to-Q (register) delay.

**Clock skew:**

Imagine we have two pipeline stage registers, A and B. Ideally they both recieve the rising edge at the same time, 100ns. But in reality A would recieve at 100ns and B might recieve at 103ns, this is called clock skew.

This happens due to how the clock signal travels through the physical circuit connecting to registers.



#### Pipeline Stages:

The classic 5 stage (Fetch, Decode, Execute, Memory, Write-Back) is still used in smaller machines such as mobile phones, embedded systems, etc. 

Different processors have a different number of pipeline stages, this will typically range from 14-19 for most modern high-perfomance CPUs.



#### Performance Issues:

A non-pipelined machine with 5 execution stages (50ns, 60ns, 60ns, 40ns, 50ns) would have a total latency of 260ns. To execute 100 instructions it would take 26000ns 

On a pipelined machine each stage is capped to the speed of the slowest stage, meaning the total latency is 60ns x 5, 300ns. This means it takes 300ns for the first instruction to complete, then because it is pipelined, every 60ns after that a new instruction is complete until everything is emptied. So to calculate 100 instructions:

Calculate Latency: 60ns x 5 = 300ns -- First Instruction

Calculate Instruction Completion: 60ns x 99 = 5940ns -- Rest of Instructions

So the total time would be 6240ns, which is much faster completion than a non-pipelined but with a little bit of increased latency



#### Pipeline Hazards:

Pieplining can have limits, hazards prevent the next instruction from executing during its designated clock cycle, known as a stall.

**Structural Hazards**

A structural hazard , also called a resource conflict, occurs when two or more instructions require access to the same hardware resource simultaneously and the hardware cannot support the required parallel access.

For example if two instructions try to access memory, one of them will be stalled until that module is free. This created a *bubble* in the pipeline.

To minimise stalls, one common technique is **Resource Duplication** or **Memory Split** where:

- Instruction memory stores program instructions
- Data memory stores program data

This will allow simultaneous access, one stage can fetch instructions while another accesses data, thus, avoiding memory-related structural dependencies


**Data Hazards:**

A data hazard occurs when instructions have data dependencies on the previous instruction that has not yet completed in the pipeline.

For example:

L1: ADD R1, R2
L2: SUB R5, R1

Here L2 depends on the result of R1 + R2.

Types of Data Dependencies:

- **True Dependency** (Read After Write - RAW): A later instruction needs a value that an earlier instruction writes

- **Anti-Dependency** (Write After Read - WAR): A later instruction writes to a location that an earlier instruction is reading

- **Output Dependency** (Write After Write - WAW): Two instructions write to the same destination register or memory location 


Solutions for Data Hazards:

- **Forwarding** (Data Bypassing): Transfers results directly from one pipeline stage to another before they are written to registers

- **Pipeline Interlocks**: Detection hardware automatically inserts stalls until data becomes available

- **Instruction Scheduling**: Compiler rearranges instructions to reduce dependencies


**Data Hazards:**

A control hazard (also known as a branch hazard) arises when the flow instruction execution is altered by branch or jump instructions. 


## -- RISC Pipeline --

1) **I**nstruction **F**etch: read an instruction from memory

2) **I**nstruction **D**ecode: identify the instruction and its operand

3) **Ex**ecute: execute an arithmetical instruction or compute the address of load/store

4) **Mem**ory: load or store from/to memory

5) **W**rite-**B**ack: store the result in dest register


