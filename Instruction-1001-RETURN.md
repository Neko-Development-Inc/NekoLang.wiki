The return statement is meant to immediately exit the current Function.
We can either return a value, or nothing.

Example:
```
	STRING 'Hello :)'
	OUT
	RETURN -- This return statement will exit the current function,
	       -- not executing the code below.
	
	STRING 'owo'
	OUT
	RETURN
```
In the example above, we print out 'Hello :)', then exit the function. The 'owo' print below will be ignored.