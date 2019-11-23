Read 10 Call Stack Debugging 👍 
A call stack is a mechanism for an interpreter to keep track of its place in a script that calls multiple functions. 
When a script calls a function, the interpreter adds it to the call stack, then starts carrying it out of the function.
Any functions that are called by that function are added to the call stack further up, and run where their calls are reached. 
When the current function is finished, the interpreter takes it off the stack and resumes execution.
If the stack takes up more space than it had assigned to it, it results in a stack overflow error.
The call stack is primarily used for function invocation(call). 
Since the call stack is single, function(s) execution, is done, one at a time, from top to bottom. 
It means the call stack is synchronous. 
It is important to know how vital the call stack is to Asynchronous programming.
The break down of a call stack function is that it uses the last in, first out principle to temporarily store and manage function invocation(call)
Understanding errors- We obviously know that when we see the error message on the console, something is wrong. -Reference errors -syntax errors -range errors...
THE END Read-10 ......