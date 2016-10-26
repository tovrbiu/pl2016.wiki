# Introduction

In this assignment you are requested to implement a simple language with integers, strings and maps.
You will practice in this assignment with flex and bison. Most of the work of this assignment should be done by flex and bison, in other words, the lesser C/C++ code the better your work is.

### Terms
* EOF - End of file
* EOL - End of line '\n'
* WS - white space: space, tab or '\n'
* NAME - a sequence that starts with a-z, A-Z, '_' and followed by zero or more a-z, A-Z, 0-9, '_'

# Types


## Integer 

a sequence of digits (at least one). For example: $13$. If the sequence‟s length is more than 1 than the first character cannot be $0$, i.e., $06$ is NOT a valid integer number.

```javascript
12
0
999
```

### Operators

| Priority   |  Character    |  Description                        | Association |
|:----------:|:--------------|:------------------------------------|:-----------:|
| Highest    |  ()           | Grouping                            |             |
|            |  ~ $          | self decrement (~) / incremeant (~) |             |
|            | ^             | Power                               |   right     |
|            | - +           | Unary operations                    |             |
|            | * /           | Multiplication, division            |   left      |
|            | + -           | Addition, subtraction               |   left      |
|            | == !=         | Comparison                          |             |
|            | &&            | Logic And                           |   left      |
| Lowest     | \|\|          | Logic Or                            |   left      |

Remarks:

1. ```^``` is power operator (e.g. ```2^3 = 8```). You can assume the exponent is always positive integer (including ```0```).
2. ```~, $``` operation are the equivalent of ```--```, ```++``` in C/C++, respectively. Can operate only on variables.
3. For the comparison and logical operations integral, value ```!=0``` means **true** and ```==0``` **false**.
4. In ```/``` (division) you need to check for zero division. Also, always use floor for division (e.g. ```2/3 = 0```).
5. Evaluating Boolean arithmetic is according to short circuit rule
    1. ```expr1 && expr2```: if ```expr1``` is false, then ```expr2``` is not evaluated.
    2. ```expr1 || expr2```: if expr1 is true, then ```expr2``` is not evaluated.

```javascript
1 + 3 * 5^2                 // = 76
-2 - 5                      // = -7
-2 - - 5                    // = 3
-2 - - -5                   // = -7
-2 + + -5                   // = -7
11 == 1 + 6                 // = 0 (false)
11 == 5 + 6                 // = 1 (true)
6 && 5                      // = 1
6 && 5 && 0                 // = 0
6 && 5 || 0                 // = 1
-6 && (5 || 0)              // = 1
```

## String

A sequence of ascii characters enclosed by doublequotes.

```javascript
"father"
"@#$ _ %% xyz"
```

### Operators

| Priority   |  Character    |  Description                        | Association |
|:----------:|:--------------|:------------------------------------|:-----------:|
| Highest    |  ()           | Grouping                            |             |
|            |  ^            | Reverse                             |             |
|            |  []           | Sub-string                          |             |
|            |  +            | Concatenation                       |   left      |
| Lowest     |  =~           | Find                                |             |

## Map

Associative array with key-value. In this assignment keys will be restricted to String and the values to Integer.

```javascript
{} // empty map
{a:1, b:2, c:3}
```

## Variables

The syntax for declaring a variable is
```javascript 
var <VAR_NAME> = expr
```

Right-hand ```expr``` might be of type ```Int```, ```String``` or ```Map```.

Variable name ```<VAR_NAME>``` is composed of the following characters:\verb|'a'-'z'|, \verb|'0'-'9'| and \verb|'_'| (i.e., a composition of lower case letters, digits and underscore). A variable name must begin with a letter. Examples of valid names are: \verb|"var24", "t", "myvar"|. Examples of invalid names are: \verb|"88", "69_", "aFG", "K", "8i"|.

```javascript
var x = 99
var y = 9 * 5
var arr = [1,2]
var a = [1,2] @ [3]
```

Alternatively, a variable can be declared along with its type.
The syntax for declaring a variable with a type is: ```<TYPE> <VAR_NAME> = expr```, where ```<TYPE>``` is  Int, String or Map. The left-hand side type must match the type of the right-hand side expression.

```javascript
int     x   =    99        # OK
var     xx  =    []        # OK
Array   a   =    []        # OK
int     y   =    []        # error!
Array   z   =    1         # error!
```

The syntax for variable assignment is: ```<VAR_NAME> = expr```. Notice that in assignment the left-hand side variable must be previously declared and its type must match the type of the right-hand side expression.

```javascript
int x = 99
var y = 100
x = 15              # now x equals to 15
y = 16              # OK, the type of 'y' is int
x = []              # error!
```

## Whitespace

Whitespace ```' '``` (space) or ```\t``` (tab) are ignored (only useful to separate tokens).