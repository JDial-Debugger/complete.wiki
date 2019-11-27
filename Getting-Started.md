### This page should
* Explain what JDial does from a frontend user's perspective
* Point to resources on how to get up to speed with the necessary components of the project
* Give a brief overview on the architecture of the project


### What is JDial?
First, it is recommended to read JDial's [publication](http://pages.cs.wisc.edu/~qhu28/papers/sas19.pdf) and be familiar with using debuggers on code. Essentially, this project allows the user to edit basic Java programs in a minimalist in-browser code editor and run a debugger on this code. Like any debugger, the user can step through statements in the source code, and view the current values of variables at any point in the execution of the program. 'Execution point' is a term frequently used in this project and can be thought of as the exact point in the code at which the debugger is currently paused on. Do not confuse this with a line number in the code, as an execution can repeat over the same line number many times, and potentially have different variable values every time.
If the user is stepping through the execution using the debugger, they may notice that the current value of some variable that we'll call x_var is 5 when they actually wanted the value of x_var at this execution point to be 10. JDial allows the user to ask for suggestion on their source code to make the value of x_var be 10 at this execution point, and not 5. JDial then may suggest changing a line in the source code from x_var = y_var + 3 to x_var = y_var + 7. The user can then choose to accept this modification to their source code.

### Architecture Overview
It is helpful to run JDial locally and play around a bit, or watch a few video demos before reading this.
In-browser code editor is created using CodeMirror (see dependency page). 
When the user runs the debugger, the general flow of the program is:
1. Get the source code from CodeMirror and send this to the `/trace` endpoint in server.go
2. server.go calls a Java program in `backend/trace` to generate an execution trace for this source code.
3. An execution trace is a series of trace points that make up the entire execution of the program. So for every possible step in debugging this program, there is a trace point saving the values of the variables at that step.
4. This trace is in [opt-trace format](https://github.com/pgbovine/OnlinePythonTutor/blob/master/v3/docs/opt-trace-format.md) which is JSON, and this is returned back to the Javascript frontend.
5. The frontend saves this trace and creates a graphical view of the trace as seen on the right hand side of the in-browser app. This is done mostly in `frontend/src/scripts/runtime-view.js`
6. As the user steps through different trace points, the frontend loads the variable values from the opt-trace at that trace point and allows the user to edit them, and request suggestions after editing them.
7. The user then hits the 'get suggestions' button. 
8. The trace point that the user is currently on is cloned, and its variable values are updated to what the user edited them to
9. The source code, the entire execution trace, and the modified trace point are sent to the `/suggest` endpoint in server.go
10. server.go calls the meat of JDial in `backend/suggest/JDial-debugger`. This is all Java code
11. JDial generates an AST (read up on ASTs if unfamiliar, they are important to this project) for the user's source code.
12. JDial generates an AST for the execution trace
13. JDial generates a script to input into the sketch synthesizer that minimizes the distance between a potential new script and the original source code (read [JDial publication](http://pages.cs.wisc.edu/~qhu28/papers/sas19.pdf) to get better understanding).
14. Based on what sketch outputs, the java backend sends updated lines in the source code back to the frontend.