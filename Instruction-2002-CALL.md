The call (aka execute or run) instruction will call a function somewhere.

<br/>

Arguments:
- path
	- String - path (**a/b/c**)
- owner
	- String - owner (**Box1**)
- name
	- String - function name (**test_function**)
- argc
	- Number - number of arguments (optional)
- sign
	- String - signature of function to be called (optional)
- apcr
	- Bool - **A**uto **P**op **C**all **R**esult (optional)

<br/>

Example (pseudo code):
```js
< box a/b/c/Box1 >.<
	< fun test1 >w<
		print('a')
		test2() // <- here, we call test2, with 0 arguments, acpr=true
		print('c')
	>
	< fun test2 >u< // <- this is the called function
		print('b')
	>
>
```
This will print 'a', 'b', 'c' in order.

Example bytecode for the example above:
```
  CALL a/b/c Box1 test2
  -- path  = a/b/c
  -- owner = Box1
  -- name  = test2
  -- argc  = not used
  -- sign  = not used
  -- apcr  = true
```