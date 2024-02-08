***

[0 NOP](instruction-0-NOP) - do nothing  

[1 POP](instruction-1-POP) - pop last element from Stack  

[2 POP_N](instruction-2-POP_N) - pop last **N** elements from Stack  
* < **N** > - [Number](Type-‐-Number)  

***

[3 DUP](instruction-3-DUP) - duplicate the last element on the Stack  

[4 DUP_2](instruction-4-DUP_2) - duplicate the last 2 elements on the Stack  

[5 DUP_3](instruction-5-DUP_3) - duplicate the last 3 elements on the Stack  

[6 DUP_N](instruction-6-DUP_N) - duplicate the last N elements on the Stack  
* < N > - [Number](Type-‐-Number)

[7 DUP_ALL](instruction-7-DUP_ALL) - duplicate all the elements on the Stack  

***

[8 NDUP](instruction-8-NDUP) - duplicate the last element on the Stack, N times  
* < N >  - [Number](Type-‐-Number) of times to duplicate  
   
[9 NDUP_2](instruction-9-NDUP_2) - duplicate the last 2 elements on the Stack, N times  
* < N > - [Number](Type-‐-Number) of times to duplicate  
   
[10 NDUP_3](instruction-10-NDUP_3) - duplicate the last 3 elements on the Stack, N times  
* < N > - [Number](Type-‐-Number) of times to duplicate  
   
[11 NDUP_N](instruction-11-NDUP_N) - duplicate the last N elements on the Stack, N times  
* < N1 > - [Number](Type-‐-Number) of elements from the stack to duplicate  
* < N2 > - [Number](Type-‐-Number) of times to duplicate  
   
[12 NDUP_ALL](instruction-12-NDUP_ALL) - duplicate all the elements on the Stack, N times  
* < N > - [Number](Type-‐-Number) of times to duplicate  

***

[20 CS](instruction-20-CS) - clear the stack

***

[1000 LABEL](instruction-1000-LABEL) - label, a specific point in an instruction-set
* < id > - [Number](Type-‐-Number) / [String](Type-‐-String)
   
[1001 RETURN](instruction-1001-RETURN) - return from function

[1002 JUMP](instruction-1002-JUMP) - jump to label instruction
* < id > - Label id ([Number](Type-‐-Number) / [String](Type-‐-String))

***
