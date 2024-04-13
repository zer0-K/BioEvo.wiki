# JMP01 architecture

The EvoX algos are given so far a certain architecture - called JMP01 architectrue - so that they can execute functions in an automatic way.  

This architecture comes from the fact that :  
* first memory address is the function pointer, pointing to the stack of function calls (program pointer)
* first genetic instruction is a jump to the main func
* first function defined in the genome is the meta-exec function (jumping to function with ID provided in arg)  

So it means that when jumping to first

# Functional architecture

The EvoX algos are used for certain purposes, typically for evolutionary machine learning.

In the context of evolution, the main function directly calls the core switcher, a function that aims at triggering the right behavior/metabolism depending on the the provided input :  
* if phase flag is 0 : train phase
* if phase flag is 1 : test phase
* if phase flag is 2 : triggers replication
* if phase flag is 3 : acquire function
* if phase flag is 4 : dispose function
* otherwise, call function with ID given in input