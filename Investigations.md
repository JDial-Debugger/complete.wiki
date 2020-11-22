This page is meant to document current investigations for the project direction.
# Java Debugger Interface (JDI)
We use the JDI to capture a program's state so that we can inspect it in order to create meaningful repairs.
## How it works
The JDI is a component of the larger [Java Platform Debugger Architecture](https://docs.oracle.com/javase/7/docs/technotes/guides/jpda/index.html) (JDPA). The JDPA provides a modular interface for debugger programs to interact with a debuggee process running on some JVM. The JDPA can be thought of as having a backend (the interfaces that allow interactions with the debuggee process) and a frontend (a client that makes requests and receives events to the backend). The JDI is the interface that this frontend will use to communicate with the backend.
The JDI enables a way to connect to a virtual machine running the debuggee process. Once connected, the interface provides methods for receiving events from the debuggee process, such as a breakpoint being hit, or sending requests to the debuggee process such as request to reveal the value of a variable.
## How we use it
...Coming soon
