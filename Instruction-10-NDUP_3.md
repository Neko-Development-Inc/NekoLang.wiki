This will DUP (aka duplicate) the last 3 elements (the top/the right-most/the last added element) on the stack, and add a copy of them to the top of the stack, N times.

We start by checking the value N. We then POP the top three elements from the stack.
We then push to the top of the stack, the popped objects, N times.  

<br/>

Example N: ${\space\color{#947cdd}2\color{white}\space}$

Stack before:
${[\space\color{#947cdd}A\space\color{white}, \space\color{#947cdd}B\color{white}\space, \space\color{#947cdd}C\color{white}\space, \space\color{#947cdd}D\color{white}\space]}$

NDUP_3

Stack after:
${[\space\color{#947cdd}A\space\color{white}, \space\color{#947cdd}B\color{white}\space, \space\color{#947cdd}C\color{white}\space, \space\color{#947cdd}D\color{white}\space, \space\color{#947cdd}B\color{white}\space, \space\color{#947cdd}C\color{white}\space, \space\color{#947cdd}D\color{white}\space]}$

Value duplicated:
${[\space\color{#947cdd}B\color{white}\space, \space\color{#947cdd}C\color{white}\space, \space\color{#947cdd}D\color{white}\space]}$  

<br/>

In the example above, since **N** was **2**, this happens in order:
- Stack: `[ A, B, C, D ]`
- **pop(3)**:
	- `D`
	- `C`
	- `B`
- Stack: `[ A ]`
- **push** (N=2):
	- `[ B, C, D ]`
	- `[ B, C, D ]`
- Stack: `[ A, B, C, D, B, C, D ]`
