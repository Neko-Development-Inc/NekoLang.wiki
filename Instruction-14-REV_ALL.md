This will REV (aka reverse) all the elements on the Stack.

<br/>

Stack before:
${[\space\color{#947cdd}A\space\color{white}, \space\color{#947cdd}B\color{white}\space, \space\color{#947cdd}C\color{white}\space, \space\color{#947cdd}D\color{white}\space]}$

REV_ALL

Stack after:
${[\space\color{#947cdd}D\space\color{white}, \space\color{#947cdd}C\color{white}\space, \space\color{#947cdd}B\color{white}\space, \space\color{#947cdd}A\color{white}\space]}$

<br/>

In the example above, this happens in order:
- Stack: `[ A, B, C, D ]`
- **pop** (N=4=ALL):
	- `A`
	- `B`
	- `C`
	- `D`
- Stack: `[ ]`
- **rev**: [**A**, **B**, **C**, **D**] -> [**D**, **C**, **B**, **A**]
- **push** (N=4=ALL):
	- `D`
	- `C`
	- `B`
	- `A`
- Stack: `[ D, C, B, A ]`
