This will CONCAT (aka concentrate or add) the last N elements (the top/the right-most/the last added element) on the stack together.  
It first pops all the N elements, then adds them together as strings, and puts the resulting string back onto the stack.

<br/>

Example N: ${\space\color{#947cdd}3\color{white}\space}$

Pseudo: string(A..) + string(..B..) + string(..C) = string(A..B..C)

Stack before:
${[\space\color{#947cdd}'Hello'\space\color{white}, \space\color{#947cdd}'\space world'\color{white}\space, \space\color{#947cdd}'\space :)'\color{white}\space]}$

CONCAT_N < ${\space\color{#947cdd}3\color{white}\space}$ >

Stack after:
${[\space\color{#947cdd}'Hello\space world\space :)'\space\color{white}]}$
