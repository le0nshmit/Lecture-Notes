
## Contents:

1) Memory hierarchy 
2) Cache memories
3) Cache design
	- cache hit/miss
	- direct mapped, set associative, fully associative
	- replacement policy




## -- Memory Hierarchy -- 


![[memory-hierarchy.webp|375]]

Imagine the CPU needed to perform a load instruction.



do you not learn your lesson

- First it would inspect **L1** data cache. If the datum is present, it retrieves the data and no other memory is accessed (**L1 hit**). If the datum wasn't present (**L1 miss**), the CPU would then look into **L2** cache.

- If the CPU then searched in **L2** cache and the datum was present (**L2 hit**) , no other memory is accessed. If not then it would carry on to look into **L3** cache. If the datum wasn't present in **L3** then it would continue to look into main memory.


**L1** cache access time:     1-4 CPU cycles
**L2** cache access time:     6-14 CPU cycles
**L3** cache access time:     40-70 CPU cycles
**DDR**  access time:            100-200 CPU cycles

![[Cache-Hierarchy.webp|469]]



#### Memory Wall Problem:

The term "memory wall" was first coined in 1994 to define that processor performance was outpacing memory bandwidth. Memory access was bottlenecking the compute performance.

![[Memory-Wall.png]]




## -- Cache Memories -- 

Cache is small pieces of memory that are designed to be fast. Cache is more expensive than typical main memory.


**How does it work?**

- Cache goes between the processor and main memory (**DDR**)

- It keeps a copy of the most frequently used data from the main memory

- Faster reads and writes to the most frequently used addresses

- We only need to access the slower main memory for less frequently used data



Cache memories occupy the largest part of the chip area. They consume a significant amount of the total power consumption. They are a key importance regarding performance but adds complexity to the design.



## -- Cache Designs -- 


#### Cache Design:

Caches are dividided into blocks, which may be of various sizes

- the number of blocks in cache memories are always in the power of 2


#### Where Data Is Put Into Cache:

A direct-mapped cache is the simpleset approach, each main memory address maps to exactly one cache block

In the following figure, a 16-entry main memory and a 4-entry cache are shown

Memory locations 0, 4, 8 and 12 all map to cache block 0

Addresses 1, 5, 9 and 13 maps to cache block 1, etc

![[Cache-Diagram.png]]


###### Modulus Equation

A way to figure out memory to cache mapping is to use the modulo operator ( % )

If **x** is the block number in cache, **y** is the block number of DDR and **n** is the total of blocks in cache. Mapping is done with the equation:

- **x** = **y** mod **n**


For example, for the **4**-block cache address **14** would map to cache block **2**

- **14** mod **4** = **2**


###### Least Significant Bit:

Another way to find the placement of a memory address in cache is to look at the least significant bits of the address

With the same example using a four-entry cache, we would check the two least significant bits of our memory addresses

The address 14 in decimal would be 1110, the last two bits 10 would map to its cache block.



#### Data Already In Cache:

How can we tell if a word is already in cache or if it has been fetched from main memory first?


