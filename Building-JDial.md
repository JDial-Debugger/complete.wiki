To get JDial running on your local machine, there are several components that you will need to build/compile separately.

# Frontend
1. Navigate to frontend folder:
```
cd ./frontend
```
2. Install node dependencies:
```
npm install --save-dev
```
3. Install `gulp` globally on your computer:
```
npm install -g gulp
```
4. Use gulp to build the frontend code:
```
gulp build
```

# Web Server
1. Navigate to server folder:
```
cd ./server
```
2. Install node dependencies:
```
npm install --save-dev
```
# Suggestion Engine

## Prerequisites
1. sketch is available on the system path

## Building the Java project
1. Navigate to the backend suggest folder:
```
cd ./backend/suggest
```
2. Run the makefile:
```
make
```

# Trace Generator
1. Navigate to the backend trace folder:
```
cd ./backend/trace
```
2. Run the makefile:
```
make
```

# Run the project
1. Navigate to the server folder:
```
cd ./server
```
2. Run the server:
```
node server.js
```
3. Open chrome, and go to localhost:5000