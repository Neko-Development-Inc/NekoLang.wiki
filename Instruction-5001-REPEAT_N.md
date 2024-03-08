This will REPEAT either the previous or the next instruction, N times.

<br/>

Arguments:
- before - Bool (required)  
	true -- will repeat the instruction infront of this one  
	false -- will repeat the instruction after this one

<br/>

Example N: ${\space\color{#947cdd}4\color{white}\space}$

# Example 1:
```
	STRING 'Hello'
	REPEAT_N 4 true
	OUT_ALL
```
In the example above, we add `Hello` to the stack once, then we repeat that four more times.

Resulting stack:
${[\space\color{#947cdd}'Hello'\space\color{white}, \space\color{#947cdd}'Hello'\color{white}\space, \space\color{#947cdd}'Hello'\color{white}\space, \space\color{#947cdd}'Hello'\color{white}\space, \space\color{#947cdd}'Hello'\color{white}\space]}$

Resulting output:
`HelloHelloHelloHelloHello`

One original String + 4 more repeats = a result of 5.

<br/>

# Example 2:
```
	REPEAT_N 4 false
	STRING 'Hello'
	OUT_ALL
```
In the example above, we tell the STRING instruction to repeat four times, then we execute the STRING instruction once as usual, causing it to generate exactly 5 instances of 'Hello'.

Resulting stack:
${[\space\color{#947cdd}'Hello'\space\color{white}, \space\color{#947cdd}'Hello'\color{white}\space, \space\color{#947cdd}'Hello'\color{white}\space, \space\color{#947cdd}'Hello'\color{white}\space, \space\color{#947cdd}'Hello'\color{white}\space]}$

Resulting output:
`HelloHelloHelloHelloHello`

 Four repeats + one original string = a result of 5.