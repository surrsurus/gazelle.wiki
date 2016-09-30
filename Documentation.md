# Documentation
Here is a breakdown of all builtin functions of deercode

# Basic Overview

## How to comment
Code comments are created with the `#` function. A comment looks like

    (# I'm a comment!)

## What's an atom?
The documentation refers heavily to 'atoms' which is simply deercode's way of referring to strings, ints, or floats. An atom is in a sense, just a variable or constant that's not a function (yet).

## Recursion
deercode is capable of recursion. Take a look at the `lamb` function for defining lambdas and recursive functions. A recursive function can be defined like:

    (set fib (lamb (n) (if (< n 2) 1 (+ (fib (- n 1)) (fib (- n 2))))))

## Currying
The following is an example of currying in deercode:

    (set curry (lamb (a b c) (+ c ((lamb (a b) (* a b)) a b)))

Running `(curry 5 4 3)` will multiply the first two numbers and add the third, resulting in 23. This nesting can continue down as far as you'd like.

## Mathematical Operations
deercode as builtin mathematical operations. As a matter of fact, if the python `math` module has it, deercode has it as well. This makes deercode particularly good at math by default.

Here are some example functions:

Addition: `(+ 1 2 3 4) => 10`

Absolute value: `(abs -1) => 1`

Sine: `(sin (/ pi 2) => 1.0` (pi is a default constant)

Floor: `(floor 1.1) => 1`

Logarithms: `(log e) => 1.0` (e is a default constant)

## Builtin-functions

### And
`(and bool bool)`

Returns boolean and for arguments

### Append
`(append list atom)`

Appends an atom to any list

### Car
`(car list)`

Extract first element of list

### Cdr
`(cdr list)`

Extract everything that's not the first element of a list

### Cons
`(cons (atom atom atom ... atom))`

Create a list

### Deer
`(deer can be anything)`

Prints out the line in its entirety without evaluating

### Even?
`(even? int)`

Returns true if the int is even, false if not

### Env
`(env)`

See the all variables and functions in the current environment

### False
`(false)`

Returns false

### Global
`(global var expression)`

Define a global variable

### Grange
`(grange int)` or `(grange int int)`

Get a list of numbers from 0 to int or int to int depending on arguments

### If
`(if expression if_true if_false)`

if will evaluate the expression and if it's true it will evaluate the if_true expression. Otherwise if expression is false it will evaluate the if_false expression.

### Int
`(int atom)`

Converts an atom into an integer. Used for string to int conversion. Make sure string is a valid integer before converting!

### Lamb
`(lamb params expression)`

Define a lambda function. Here are some examples:
Define a squaring function: `(set square (lamb (x) (* x x))` then call it with `(square 5)`
Define a lambda with multiple params: `(set area (lamb (x y) (* x y))` then call it with `(area 5 6)`
Define a recursive lambda: `(set fib (lamb (n) (if (< n 2) 1 (+ (fib (- n 1)) (fib (- n 2))))))` then call with `(fib 5)`

### Len
`(len list)`

Get the length of a list as an int

### List
`(list atom atom atom ... atom)`

Make a list of atoms

### List?
`(list? arg)`

Returns true if arg is a list, false if not

### Map
`(map lambda list)`

Map a function to a list of atoms

### Max
`(max list)` or `(max int int int ... int)`

Return max value of a list

### Min
`(min list)` or `(min int int int ... int )`

Return min value of a list

### Not
`(not bool)`

Returns boolean not for bool input. Bool can also be an atom

### Null?
`(null? list)`

Returns true if a list is empty

### Number?
`(number? atom)`

Returns true if the atom is an int or float

### Or
`(or bool bool)`

Returns boolean or for inputs

### Odd?
`(odd? int)`

Returns true if int is odd, false if not

### Override
`(override var expression)`

Override a global variable with an expression. Can be an atom, list, or lambda

### Prin
`(prin atom_or_list)`

Can print out individual atoms or lists

### Prinv
`(prinv var)`

Print the value of a variable

### Proc?
`(proc? lambda)`

Returns true if lambda is callable, false if not

### Quit
`(quit)`

Leave deercode

### Randint
`(randint lower upper)`

Return a random integer between bounds

### Readchar
`(readchar style)`

Read input as a string

### Readfloat
`(readfloat stlye)`

Read input as a float

### Readint
`(readint style)`

Read input as an int

### Repl
`(repl)`

Start a deercode repl in deercode. Yes you're reading that right, deercode can run itself.

### Round
`(round float)`

Round a float to the nearest whole int

### Set
`(set var atom)` or `(set var list)` or `(set var lambda)`

Set a variable to an atom, list, or lambda

### Symbol?
`(symbol? atom)`

Returns true if atom is a symbol or string

### True
`(true)`

Returns boolean true

### Xor
`(xor bool bool)`

Returns boolean xor of inputs