Call stack
 

"A call stack is a mechanism for an interpreter (like the JavaScript interpreter in a web browser) to keep track of its place in a script that calls multiple functions (Links to an external site.) — what function is currently being run and what functions are called from within that function, etc." _MDN-Web-Doc

"At the most basic level, a call stack is a data structure that uses the Last In, First Out (LIFO) principle to temporarily store and manage function invocation (call). " _FREE-CODE-CAMP

If a function called, the browser interpreter places it on the stack and starts running it.
the other functions called by that are added to the stack and will be executed where their call is reached.
If the stack takes up more space than the one assigned to it the browser generates an overflow error.

 

Example From MDN
function greeting() {
   // [1] Some codes here
   sayHi();
   // [2] Some codes here
}
function sayHi() {
   return "Hi!";
}

// Invoke the `greeting` function
greeting();

// [3] Some codes here
The code above would be executed like this:

Ignore all functions, until it reaches the greeting() function invocation.
Add the greeting() function to the call stack list.
Call stack list:
- greeting

Execute all lines of code inside the greeting() function.
Get to the sayHi() function invocation.
Add the sayHi() function to the call stack list.
Call stack list:
- greeting
- sayHi

Execute all lines of code inside the sayHi() function, until reaches its end.
Return execution to the line that invoked sayHi() and continue executing the rest of the greeting() function.
Delete the sayHi() function from our call stack list.
Call stack list:
- greeting

When everything inside the greeting() function has been executed, return to its invoking line to continue executing the rest of the JS code.
Delete the greeting() function from the call stack list.
Call stack list:
EMPTY

We started with an empty Call Stack, and whenever we invoke a function, it is automatically added to the Call Stack, after executing all of its codes, it is automatically removed from the Call Stack. At the end, we ended up with an empty stack too.

 

JavaScript error messages && debugging
the best way to know if our code presents errors is to consult the console.

So we can see mistakes like : Uncaught ReferenceError: foo is not defined  for : console.log(foo);

to fix this error wejust need to declare the variable foo:

exp:  let foo = 'Hello'

.....

 