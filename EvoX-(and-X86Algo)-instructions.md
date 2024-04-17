#  General knowledge

The EvoX algos work with a certain assembly-like language, described in this page : this is the genetic language ; genes define programs that can be executed, hence the name genetic language.  

Also, a higher level language is defined in the genome, so that we can build programs (progteins) in a semantic/teleonomical way : this is the meta-genetic language.  


(actually it would be more accurate to call the genetic language the progteic language, because it encodes how progteins behave, and the meta-egenetic language the genetic language, because it it the language of the proper genome)


# Genetic instructions

An instruction lies on 7 numbers :  
1. the instruction number
2. first arg deepness
3. second arg deepness
4. third arg deepness
5. first arg value
6. second arg value
7. third arg value

Arg deepness describes the _pointer level_ of the argument. For example, if arg deepness is 0 and arg value is 100, it corresponds simply to the value _100_.  
Rather, if arg deepness is 1 and arg value is 100, it will correspond to value at the memory address 100.  
The arg deepness corresponds to c++ dereferencing : 
* deepness 0 for arg 1 : arg1
* deepness 1 for arg 1 : *arg1
* deepness 2 for arg 1 : **arg1
* etc.


## All genetic instructions

### MOV

Move :  
data at arg 1 = arg 2 and if arg 2 has deepness>0, data where arg 2 points to becomes 0

### CPY

Copy :  
data at arg 1 = arg 2

### INC

Increment :  
increment data at arg 1

### DEC

Decrement :  
decrement data at arg 1

### JRA

Jump relative add :  
instr ptr += arg 1

### JRG

Jump relative if greater :  
instr ptr += arg 1 if arg2>arg3


# Metagenetic instructions

Those are the instructions interpreted by the progteins to build other progteins.

## All metagenetic instructions

### INIT

Initializes the interpretation/transcription.  
Teleonomical ID : 10000  
Format : INIT arg0  
arg0 is the address of the local heap. for example if arg0=1000 we will set data[98]=1000 and data[1000]=0

### NLV

New local variable.  
Teleonomical ID : 10100
Format : NLV arg0  
arg0 is the position of the new local variable, usually : 100, 101,...

### GILV

Get input in local variable.  
Teleonomical ID : 10200  
Format : GILV arg0 arg1  
arg0 is the variable nb, and arg1 is the index in input

