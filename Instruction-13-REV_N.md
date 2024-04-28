This will REV (aka reverse) the last N elements on the Stack.

<br/>

**N**: Number of elements from the stack to reverse

<br/>

Example N: ${\space\color{#947cdd}3\color{white}\space}$

Stack before:
${[\space\color{#947cdd}A\space\color{white}, \space\color{#947cdd}B\color{white}\space, \space\color{#947cdd}C\color{white}\space, \space\color{#947cdd}D\color{white}\space]}$

REV_N < ${\color{#947cdd}3\color{white}\space}$ >

Stack after:
${[\space\color{#947cdd}A\space\color{white}, \space\color{#947cdd}D\color{white}\space, \space\color{#947cdd}C\color{white}\space, \space\color{#947cdd}B\color{white}\space]}$

<br/>

In the example above, since **N** is **3**, this happens in order:
- Stack: `[ A, B, C, D ]`
- **pop** (N=3):
	- `B`
	- `C`
	- `D`
- Stack: `[ A ]`
- **rev**: [**B**, **C**, **D**] -> [**D**, **C**, **B**]
- **push** (N=3):
	- `D`
	- `C`
	- `B`
- Stack: `[ A, D, C, B ]`
