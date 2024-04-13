# X86Algo instructions

## General knowledge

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


## All instructions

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