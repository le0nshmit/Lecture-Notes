
## Why more pipeline stages improves CPU freq:

Imagine a 5-stage pipelined CPU where each stage takes 1ns

Subdividing each pipeline stage into smaller stages will reduce the time required for each stage (0.5ns)

Since each stage performs a smaller portion, the CPUs clock cycle time is halved, doubling the CPU frequency (2GHz)

## Too many stages in pipeline:

Adding more pipeline stages leads to diminishing returns and performance degradation

- Pipeline overhead
- Increased complexity
- Increased latency
- Branch misprediction

## Superscalar Processors:

Superscalar can execute more than one instruction during a clock cycle simultaneously

Does not work well with data dependencies


## Superscalar VS Superpipeline:

Superpipline has increased stages which reduce time required, increasing clock speed

Superscalar 


## Superscalar Hardware:

Extra hardware to simultaneously fetch multiple instructions

Hardware logic to determine data dependencies is needed

Extra hardware to execute/issue parallel instructions



## Superscalar Problems:

If two successive instructions can be executed in parallel the superscalar operation is double impacted by a stall

Superscalar depends on:
- instruction level parallelism
- compiler based optimisation

Limited by:
- data dependencies
- control dependencies


## In/Out of Order Processors:

Out of Order can rearrange instructions in order to hide latencies (dependencies)

In Order executes instructions strictly in the sequence they appear


#### Out of Order Adv:

- Exploit instruction level parallelism
- Hides latencies

#### Out of Order Disadv:

- More expensive, larger chip area with higher power consumption


**Why can't compilers do this instead?**

Compilers can in a very limited way

They lack runtime information:
- conditional branch direction
- data values
- cache hit/miss


**Bypass Network**

Broadcast computed values back to reservation stations


**ReOrder Buffer**

Allows instruction to be committed in-order

De-speculates execution

Flushes the speculative instructions when misprediction discovered



## RISC vs CISC:

CISC: complex instruction set computer
- can execute several low-level operations
- puts emphasis on HW
- was developed to make compiler dev simpler
- typically used for general purpose computers


RISC: reduced instruction set computer
- puts emphases on SW
- developed to make HW simpler
- typically used for smart phones, tablets and other embedded devices


**CISC**

1) instructions take varying amount of cycle time
2) instructions provide complex operations
3) many different instructions
4) fewer registers
5) pipeline is difficult
6) different length instructions
7) opcode has no fixed pos and size

**RISC**

1) 1 cycle instructions
2) simple operations
3) few different instructions
4) more registers
5) pipeline is easy
6) all instructions have the same length (4-bytes)
7) opcode has a fixed pos and size

