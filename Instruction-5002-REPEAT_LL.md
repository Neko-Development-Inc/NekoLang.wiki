This will REPEAT every single instruction between two labels, once.

<br/>

Arguments:
- L1 - Label id (required)
- L2 - Label id (required)

Example L1: ${\space\color{#947cdd}test1\color{white}\space}$  
Example L2: ${\space\color{#947cdd}test2\color{white}\space}$

Example:
```
	REPEAT_LL test1 test2
	OUT_ALL
	RETURN
test1:
	STRING 'Hello '
	STRING 'World'
test2:
```
In the example above, we add `Hello ` plus `World` to the stack once, then we print that to the standard output.

Resulting stack:
${[\space\color{#947cdd}'Hello\space '\space\color{white}, \space\color{#947cdd}'World'\space\color{white}]}$

Resulting output:
`Hello World`
