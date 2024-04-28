[0 NOP](instruction-0-NOP) - do nothing  

<br/>

[1 POP](instruction-1-POP) - pop last element from Stack  

<br/>

[2 POP_N](instruction-2-POP_N) - pop last **N** elements from Stack  
   - < **N** > - Number  

<br/>
<br/>
<br/>

[3 DUP](instruction-3-DUP) - duplicate the last element on the Stack  

<br/>

[4 DUP_2](instruction-4-DUP_2) - duplicate the last 2 elements on the Stack  

<br/>

[5 DUP_3](instruction-5-DUP_3) - duplicate the last 3 elements on the Stack  

<br/>

[6 DUP_N](instruction-6-DUP_N) - duplicate the last N elements on the Stack  
   - < N > - Number  

<br/>

[7 DUP_ALL](instruction-7-DUP_ALL) - duplicate all the elements on the Stack  

<br/>
<br/>
<br/>

[8 NDUP](instruction-8-NDUP) - duplicate the last element on the Stack, N times  
   - < N >  - Number of times to duplicate  

<br/>

[9 NDUP_2](instruction-9-NDUP_2) - duplicate the last 2 elements on the Stack, N times  
   - < N > - Number of times to duplicate  

<br/>

[10 NDUP_3](instruction-10-NDUP_3) - duplicate the last 3 elements on the Stack, N times  
   - < N > - Number of times to duplicate  

<br/>

[11 NDUP_N](instruction-11-NDUP_N) - duplicate the last N elements on the Stack, N times  
   - < N1 > - Number of elements from the stack to duplicate  
   - < N2 > - Number of times to duplicate  

<br/>

[12 NDUP_ALL](instruction-12-NDUP_ALL) - duplicate all the elements on the Stack, N times  
   - < N > - Number of times to duplicate  

<br/>

[13 REV_N](instruction-13-REV_N) - reverse the last N elements on the Stack  
   - < N > - Number of elements from the stack to reverse  

<br/>

[14 REV_ALL](instruction-14-REV_ALL) - reverse all the elements on the Stack  
  
<br/>
<br/>
<br/>

[20 CS](instruction-20-CS) - clear the stack

<br/>

[21 SWAP](instruction-21-SWAP) - swap the top two elements on the stack

<br/>

[22 NULL](instruction-22-NULL) - push a null object onto the stack

<br/>
<br/>
<br/>

[1000 LABEL](instruction-1000-LABEL) - label, a specific point in an instruction-set
   - < id > - Number/String

<br/>

[1001 RETURN](instruction-1001-RETURN) - return from function

<br/>

[1002 JUMP](instruction-1002-JUMP) - jump to label instruction
   - < id > - Label id (Number/String)

<br/>
<br/>
<br/>

[1100 JUMP_IF_EQ](instruction-1100-JUMP_IF_EQ) - jump to label if the top two stack elements are (value1 == value2)
   - < id > - Label id (Number/String)

<br/>

[1101 JUMP_IF_NE](instruction-1101-JUMP_IF_NE) - jump to label if the top two stack elements are (value1 != value2)
   - < id > - Label id (Number/String)

<br/>

[1102 JUMP_IF_GT](instruction-1102-JUMP_IF_GT) - jump to label if the top two stack elements are (value1 > value2)
   - < id > - Label id (Number/String)

<br/>

[1103 JUMP_IF_LT](instruction-1103-JUMP_IF_LT) - jump to label if the top two stack elements are (value1 < value2)
   - < id > - Label id (Number/String)

<br/>

[1104 JUMP_IF_GE](instruction-1104-JUMP_IF_GE) - jump to label if the top two stack elements are (value1 >= value2)
   - < id > - Label id (Number/String)

<br/>

[1105 JUMP_IF_LE](instruction-1105-JUMP_IF_LE) - jump to label if the top two stack elements are (value1 <= value2)
   - < id > - Label id (Number/String)

<br/>

[1106 JUMP_IF_IZ](instruction-1106-JUMP_IF_IZ) - jump to label if the top stack element is (value1 == 0)
   - < id > - Label id (Number/String)

<br/>

[1107 JUMP_IF_NT](instruction-1107-JUMP_IF_NT) - jump to label if the top stack element is (value1 != 0)
   - < id > - Label id (Number/String)

<br/>

[1108 JUMP_IF_HD](instruction-1108-JUMP_IF_HD) - jump to label if the top stack element has a decimal
   - < id > - Label id (Number/String)

<br/>

[1109 JUMP_IF_ND](instruction-1109-JUMP_IF_ND) - jump to label if the top stack element has no decimal
   - < id > - Label id (Number/String)

<br/>

[1110 JUMP_IF_NULL](instruction-1110-JUMP_IF_NULL) - jump to label if the top stack element is (value1 == null)
   - < id > - Label id (Number/String)

<br/>

[1111 JUMP_IF_NOT_NULL](instruction-1111-JUMP_IF_NOT_NULL) - jump to label if the top stack element is (value1 != null)
   - < id > - Label id (Number/String)

<br/>
<br/>
<br/>

[1200 STORE](instruction-1200-STORE) - store the top stack element into a local variable
   - < N / S > - Number -- local variable index / String -- local variable by name

<br/>

[1201 FETCH](instruction-1201-FETCH) - get a local variable value and push it onto the stack
   - < N / S > - Number -- local variable index / String -- local variable by name

<br/>

[1202 ASTORE](instruction-1202-ASTORE) - store the second-top stack element into an array at a certain index (first-top stack element Number)
   - < N / S > - Number -- local variable index / String -- local variable by name

<br/>

[1203 AFETCH](instruction-1203-AFETCH) - get a local variable by index or name and push it onto the stack
   - < N / S > - Number -- local variable index / String -- local variable by name

<br/>

[1204 ALEN](instruction-1204-ALEN) - push the length of an array onto the stack
   - < N / S > - Number -- local variable index / String -- local variable by name

<br/>
<br/>
<br/>

[2000 CREATE](instruction-2000-CREATE) - create a new instance of a Box
   - < TYPE > - Type (Type/String)

<br/>

[2001 TYPE](instruction-2001-TYPE) - convert one type to another (WIP)
   - < TYPE > - Type (Type/String)

<br/>

[2002 CALL](instruction-2002-CALL) - execute a function somewhere
   - < PATH > - String (String/Type)  
   - < OWNER > - String (String/Number/Type)  
   - < NAME > - String (String/Number)  
   - < ARGC > - Number (Number/Bool/String)  
   - < SIGN > - String (String/Number/Bool)  
   - < APCR > - BOOL (Bool/Number/String)

<br/><br/><br/>

[3000 NUMBER](instruction-3000-NUMBER) - create a new number instance
   - < N / B / S > - Number (Number/Bool/String)

<br/>

[3001 STRING](instruction-3001-STRING) - create a new string instance
   - < S / N / B > - String (String/Number/Bool)

<br/>

[3002 BOOL](instruction-3002-BOOL) - create a new bool instance
   - < B / N / S > - Bool (Bool/Number/String)

<br/>
<br/>
<br/>

[4000 CONCAT](instruction-4000-CONCAT) - concat the last 2 elements on the stack into one string

<br/>

[4001 CONCAT_N](instruction-4001-CONCAT_N) - concat the last N elements on the stack into one string
   - < N > - Number of elements on the stack to concat

<br/>

[4002 CONCAT_ALL](instruction-4002-CONCAT_ALL) - concat all the elements on the stack into one string

<br/>
<br/>
<br/>

[5000 REPEAT](instruction-5000-REPEAT) - repeat the previous/next instruction, once

<br/>

[5001 REPEAT_N](instruction-5001-REPEAT_N) - repeat the previous/next N instructions, once
   - < N > - Number of instructions to repeat

<br/>

[5002 REPEAT_LL](instruction-5002-REPEAT_LL) - repeat the instructions within two labels, once
   - < L1 > - Label id #1 (Number/String)
   - < L2 > - Label id #2 (Number/String)

<br/>

[5003 REPEAT_LL_N](instruction-5003-REPEAT_LL_N) - repeat the instructions within two labels, N times
   - < L1 > - Label id #1 (Number/String)
   - < L2 > - Label id #2 (Number/String)
   - < N > - Number of times to repeat

<br/>

[5004 NREPEAT](instruction-5004-NREPEAT) - repeat the N previous/next instructions, once
   - < N > - Number of instructions to repeat

<br/>

[5005 NREPEAT_N](instruction-5005-NREPEAT_N) - repeat the N1 previous/next instructions, N2 times
   - < N1 > - Number of instructions to repeat
   - < N2 > - Number of times to repeat

<br/>
<br/>
<br/>

[10000 OUT](instruction-10000-OUT) - print last stack element to stdout  
   - < B > - Bool -- force flush or not (optional)

<br/>

[10001 OUT_ALL](instruction-10001-OUT_ALL) - prints stack elements to stdout  
   - < B > - Bool -- force flush or not (optional)

<br/>

[10010 ERR](instruction-10010-ERR) - print last stack element to stderr  
   - < B > - Bool -- force flush or not (optional)

<br/>

[10011 ERR_ALL](instruction-10011-ERR_ALL) - prints all stack elements to stderr  
   - < B > - Bool -- force flush or not (optional)

<br/>