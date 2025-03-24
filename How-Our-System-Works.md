# How our most recent model (Stream Interpreter v1.0.0-alpha) works

### Compiler compiles language down to simplified version
* Removes any if / else / elif / while statements and replaces them with do statements.
* Removes all function code, and instead creates new files for function code and declares a prototype for the function.

### Interpreter executes code line by line
* All data stored as a single dictionary (or hash map if you use a different language from python).
* When functions are called a new instance of the interpreter is created with the parent instances data, and executes the function data.