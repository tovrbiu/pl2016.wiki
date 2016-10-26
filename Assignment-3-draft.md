# Introduction

In this assignment you are requested to implement a simple language with integers, strings and maps.
You will practice in this assignment with flex and bison. Most of the work of this assignment should be done by flex and bison, in other words, the lesser C/C++ code the better your work is.

### Terms
* EOF - End of file
* EOL - End of line '\n'
* WS - white space: space, tab or '\n'
* NAME - a sequence that starts with a-z, A-Z, '_' and followed by zero or more a-z, A-Z, 0-9, '_'

# Types

**Integer**

a sequence of digits (at least one). For example: $13$. If the sequence‟s length is more than 1 than the first character cannot be $0$, i.e., $06$ is NOT a valid integer number.

```javascript
12
0
999
```

**String**

A sequence of ascii characters enclosed by doublequotes.

```javascript
"father"
"@#$ _ %% xyz"
```

**Map**

Associative array with key-value. In this assignment keys will be restricted to String and the values to Integer.

```javascript
{} // empty map
{a:1, b:2, c:3}
```
# Operators

## Integer Operators

| Priority   |  Character    |  Description                        | Association |
|:----------:|:--------------|:------------------------------------|:-----------:|
| Highest    |  ()           | Grouping                            |             |
|            |  ~ $          | self decrement (~) / incremeant (~) |             |
|            | ^             | Power                               |   right     |
|            | - +           | Unary operations                    |             |
|            | * /           | Multiplication, division            |   left      |
|            | + -           | Addition, subtraction               |   left      |
|            | == !=         | Comparison                          |             |

