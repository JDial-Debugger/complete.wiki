# Frontend
### [CodeMirror](https://codemirror.net/)
CodeMirror provides the customizable code editor that is seen when the user edits code in the browser to get suggestions. 
This is most notably used in `frontend/src/scripts/editor-view.js`
### [diff-match-patch](https://github.com/google/diff-match-patch)
An algorithm developed by Google to compute line differences which we use to display the Github-style line diffs when suggestions are made. This code is not used via a package manager because Matt Kramer could not get this to work with ES6 (any ideas welcome) so the source code from an [unofficial es6 port](https://github.com/0nix/es6-diff-match-patch) is directly copied to `frontend/src/scripts/external/diff-match-patch.js`
This is most notably used in `frontend/src/scripts/editor-view.js`

# Backend
### [Sketch](https://bitbucket.org/gatoatigrado/sketch-frontend/wiki/About)
JDial uses Sketch to generate syntactically and semantically similar solutions for suggestions. Read more about how Sketch is used at the [JDial publication](https://arxiv.org/abs/1803.07522).
The JDial project contains an installation of Sketch at `backend/suggest/JDial-debugger/SkechObject/lib/
sketch-1.6.7/`. If errors are encountered with Sketch, a common solution is to bebuild sketch inside of the Vagrant VM by following the instructions in `/vagrant/backend/suggest/JDial-debugger/SkechObject/lib/
sketch-1.6.7/README`.
JDial invokes the Sketch executable in `backend/suggestion/JDial-debugger/SkechObject/src/CallSketch.java`



**This page is incomplete**
TO DO:
* Include entry for parsers
* Include entry for gulp
* Include entry for npm
* Include entry for Go
* Include entry for javaslicer
