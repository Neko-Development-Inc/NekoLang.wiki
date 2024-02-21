The jump instruction (same as GOTO in many other languages) lets us jump/go/travel directly to a specific label, often skipping other code in the process.

Example:
```
	JUMP LABEL_1 >----------------|
LABEL_0:                              |
	STRING 'Hello :)'             |
	OUT -- print the text above   |
	RETURN                        |
LABEL_1: <----------------------------|
	STRING 'owo'
	OUT -- print owo
	RETURN
```
In the example above, we immediately jump to the last label, skipping over printing 'Hello :)' and printing 'owo' instead.