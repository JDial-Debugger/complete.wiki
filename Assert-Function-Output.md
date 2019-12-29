# This feature is not implemented yet and this page serves as a plan for implementation

1. Frontend finds any assert statements in the code
2. When getting traces, frontend removes these statements from the code
3. When getting a suggestion, frontend pastes a list of all assertions into a field on the manipulated trace
4. Suggestion engine parses these suggestions a list of strings from the Trace parse tree
5. Suggestion engine creates a parse tree for each suggestion, with the root as a StmtAssert node
6. Suggestion engine only cares about asserts with a function call on a single side of the conditional and the function call is at root of the expression. For example: assert func1(x, y + 5) == z - 2; Examples that will be ignored: assert func1(4, 5) + 4 == 5; assert func1(4, 5) == func1(4, 6);
7. The function calls from every assert statement will be inserted into the main method of the java source code
8. The parse tree for the modified java source code will be generated and a sketch input will be generated as normal (without a manipulation)
9. Every assert node is mapped to the corresponding function node. 
10. Statements asserting the return values of all the functions in the assert statements will be inserted into the sketch script.
