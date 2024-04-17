# Overview

This project explores new paths of a branch of machine learning : evolutionary computation (https://en.wikipedia.org/wiki/Evolutionary_computation).
Mainly, this project focuses on two models :  
* EvoX, that uses the analogy "DNA = code".
* Code Eaters, which are blocks of code that eat other blocks of code  

The models of this project are strongly based on principles of evolutionary biology.
For example, I explore with computer-like individuals the notions of adaptation, functional specialization, autonomic morphogenesis, teleonomy, and others.  

The main evolutionary concepts that are not in the scope for the moment are : 
* reproduction : for the moment it is replication, involving 1 individual
* enzymatic thresholds effects : cybernetic processes (retro-actions, inhibitions,...) are categorical in this project, there is no continuous energetic potentials allowing enzymes to interact more "smoothly" with the cybernetic process depending on the enzyme concentration.

# EvoX

This model is like a small computer : it has its memory, its assembly language and its way of executing programs.
Unlike usual computers, evox algos don't have a processor, nor RAM and registers,... They are Turing machines with an assembly language. Their memory is split into standard memory and code memory for ease but it is equivalent as with a unique memory.  

What is useful with these algos is that we have full control on them, and their assembly language is built to be understandable for a low-level language. We can write some rubbish programs that don't make the computer crash.
This setup is perfectly suited for evolutionary computing, we can evolve programs on evox algos freely. Actually, not only we can evolve programs on them, but we want to evolve the algo itself, seen as an individual with its own genome.