# Frontend
### [CodeMirror](https://codemirror.net/)
CodeMirror provides the customizable code editor that is seen when the user edits code in the browser to get suggestions. 
This is most notably used in `frontend/src/scripts/editor-view.js`
### [diff-match-patch](https://github.com/google/diff-match-patch)
An algorithm developed by Google to compute line differences which we use to display the Github-style line diffs when suggestions are made. This code is not used via a package manager because Matt Kramer could not get this to work with ES6 (any ideas welcome) so the source code from an [unofficial es6 port](https://github.com/0nix/es6-diff-match-patch) is directly copied to `frontend/src/scripts/external/diff-match-patch.js`
This is most notably used in `frontend/src/scripts/editor-view.js`

# Repair Engine
### [JUnit 4](https://github.com/junit-team/junit4/wiki/Getting-started)
Used for unit testing. Test coverage started relatively late in the project. It is currently a goal to increase this test coverage.
### [Maven](https://maven.apache.org/index.html)
Used for managing dependencies. The directory is structured according to [maven best practices](https://maven.apache.org/guides/introduction/introduction-to-the-standard-directory-layout.html)
### [slf4j and Logback](http://www.slf4j.org/index.html)
Logging library. Please use best logging practices and the appropriate log levels (error, warn, info, debug).
### [gson](https://github.com/google/gson/blob/master/UserGuide.md)
Used to parse json input into the repair engine. Turns a json string into useful java objects located in the json_input package.
### [Sketch](https://bitbucket.org/gatoatigrado/sketch-frontend/wiki/About)
JDial uses Sketch to generate syntactically and semantically similar solutions for suggestions. Read more about how Sketch is used at the [JDial publication](https://arxiv.org/abs/1803.07522).
The JDial project contains an installation of Sketch at `backend/suggest/JDial-debugger/SkechObject/lib/
sketch-1.6.7/`. If errors are encountered with Sketch, a common solution is to bebuild sketch inside of the Vagrant VM by following the instructions in `/vagrant/backend/suggest/JDial-debugger/SkechObject/lib/
sketch-1.6.7/README`.
JDial invokes the Sketch executable in `backend/suggestion/JDial-debugger/SkechObject/src/CallSketch.java`

### [ANTLR](https://www.antlr.org/)
ANTLR is a parser generator and is used to create a parser for exectuion trace JSON, and a lightweight Java parser. The JSON parser is located in `backend/suggest/JDial-debugger/SkechObject/src/jsonparser`. It is unclear to me why a custom parser was used for translating the JSON when there are libraries like [gson](https://github.com/google/gson) out there. For the Java parser, the corresponding parse tree that is generated is then traversed to modify it in a way that can be inputted to Sketch. The Java parser is located in `backend/suggest/JDial-debugger/SketchObject/src/jsonparser`.



**This page is incomplete**
TO DO:
* Include entry for parsers
* Include entry for gulp
* Include entry for npm
* Include entry for Go
* Include entry for javaslicer
