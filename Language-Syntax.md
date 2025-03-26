### This is all of the syntax information for the language

**NOTE:** Some legacy languages may not have all of these features. Please read the information in your versions wiki for more details about the specific features your model has.

## COMMENTS

* You can write full line comments as follows:
```python
# My comment
```
* You can also write comments after statements:
```python
let x: int = 0 # My comment
```
* Or, you can write comments in between multiple statements:
```python
let x: int = 0 # My comment; let y: int = 1; # My second comment
```

## DECLARE VARIABLES

* You can declare variables as follows:
```python
let x: int = 0
```
* However, you do not need to enter all the types and `let` declaration for the statement:
```python
x = 0
```
* The language has several base types:
```python
x = 0                       # int
y = 1.2                     # float
a = 'a'                     # char (NOTE: You must have single line quotes)
word = 'Hello'              # str  (NOTE: You must have double line quotes)
conditional = if a == 'a'   # bool
conditional_2 = true
```
* However, the language also provides several higher level types:
```python
let my_list:list>int = [1, 2, 3]
let my_dict:dict>int>char = {1: 'a', 2: 'b'}
```

## OBJECT ATTRIBUTES

* You can access attributes of an object as follows:
```python
let my_list:list>int = [1, 2, 3]
x = my_list.1:int  # Returns 2
let my_dict:dict>int>char = {1: 'a', 2: 'b'}
y = my_list.2:int  # Returns 'b'
```

## RETURN STATEMENTS

* You can return a variable with:
```python
return 1
```
* You can do the same in functions to allow functions to return values

## OPERATIONS

* You can execute operations on variables as follows:
```python
x = 1
x = x + 1       # Returns 2 (Addition)
x = x - 1       # Returns 1 (Subtraction)
x = x * 4       # Returns 4 (Multiplication)
x = x / 2       # Returns 2 (Division)
x = x ** 3      # Returns 8 (Powers)
x = x // 3      # Returns 2 (Roots)
x = x % 1       # Returns 0 (remainder)
x = x + 0.5 ~   # Returns 0 (floor)

let my_dict:dict>int>char = {1: 'a', 2: 'b'}
y = my_dict | {3: 'c'}:dict>int>char  # Returns {1: 'a', 2: 'b', 3: 'c'} (Merge objects)
```
* You can execute these operations on any object (Some of them may not be supported)

## IF / ELSE / ELIF STATEMENTS

* You can declare if / else / elif statements as follows:
```python
x = 12
if x == 12 {

}
elif x == 13 {

}
else {

}
```

## WHILE STATEMENTS

* You can declare a while statements as follows:
```python
x = 0
check = if x == 3
while check {
   x = x + 1
   check = if x == 3
}
# Returns 3
```

## FUNCTIONS

* You can define functions as follows:
```python
def foo -> int (x: int) {
   return 0
}
```
* You can also import compiled Stream files (.fsl) or files of other languages as functions with:
```python
prototype my_foo_name "path\to\my\foo.fsl" -> int (word: str)
```
* With this you can call functions with:
```python
foo(0)
```