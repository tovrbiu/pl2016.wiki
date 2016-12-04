
Due December 13, 2016 at 11pm

<blockquote>
<h3>Submission Notes</h3>
<li>Assignment name: Ex3
<li>Assignment weight: 24%
<li>The assignment should run on the department computer: u2
<li>Submission via <a href="https://submit.cs.biu.ac.il" target="_blank">submit system</a>.
<li>You must supply (at least) the following files: makefile, ex3.lex ex3.y
<li>At the head of your Flex/Bison files, add a remark with your: name, ID, group, user-name
<li>The running executable must bear the name: a.out
</blockquote>

# Introduction

In this assignment you are requested to implement a simple language with integers, strings and maps.
You will practice in this assignment with flex and bison. Most of the work of this assignment should be done by flex and bison, in other words, the lesser C/C++ code the better your work is.

### Terms
* EOF - End of file
* EOL - End of line `\n` (newline)
* WS - white space: space ` `, tab or `\n`
* VARNAME - a sequence that starts with `a-z A-Z _` that followed by zero or more `a-z A-Z 0-9`

# Types

## Integer 

A sequence of digits (at least one). For example: `13`. If the sequence's length is more than 1, then the first character cannot be `0`, i.e., `06` is NOT a valid integer number.

```javascript
12     // OK
0      // OK
999    // OK
015    // NOT OK
```

### Operators

| Priority   |  Character    |  Description                        | Association |
|:----------:|:--------------|:------------------------------------|:-----------:|
| Highest    |  ()           | Grouping                            |             |
|            |  ~ $          | self decrement (~) / increment ($) |             |
|            | ^             | Power                               |   right     |
|            | - +           | Unary operations                    |             |
|            | * /           | Multiplication, division            |   left      |
|            | + -           | Addition, subtraction               |   left      |
|            | == !=         | Comparison                          |             |
|            | &&            | Logic And                           |   left      |
| Lowest     | \|\|          | Logic Or                            |   left      |

Remarks:

1. `^` is power operator (e.g. `2^3 = 8`). You can assume the exponent is always positive integer (including `0`). 
2. `~, $` operations are the equivalent of `--`, `++` in C/C++, respectively. Can operate only on variables (applying `~, $` on a non-variable is an error). The `~, $` operations can be used in pre/post forms, as in C/C++.
3. For the comparison and logical operations integral, value `!=0` means **true** and `==0` **false**.
4. In `/` (division) you need to check for zero division. Also, always use floor for division (e.g. `2/3 = 0`).
5. Evaluating Boolean arithmetic is according to short circuit rule
    1. `expr1 && expr2`: if `expr1` is false, then `expr2` is not evaluated.
    2. `expr1 || expr2`: if expr1 is true, then `expr2` is not evaluated.

>For Boolean arithmetic this may help you:
 
>Section [3.4.8] 'Actions in Mid-Rule' [http://www.gnu.org/software/bison/manual/bison.html](http://www.gnu.org/software/bison/manual/bison.html)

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

A sequence of ascii characters enclosed by doublequotes (`"`).

```javascript
"father"
"@#$ _ %% xyz"
```

### Escape Sequences (Bonus)

A character preceded by a backslash (`\`) is an escape sequence and has a special meaning. For example, `\n` in a string inserts a newline, `\t` inserts tab, etc. You will need to implement only the escape of `"` (by `\"`), and the escape for backslash `\` itself (by `\\`). All other escape sequences (`\n`, `\t`, etc.) will be considered as errors.

```javascript
"""                  // error!
"\""                 // OK - it's the string that contains only "
"\\"                 // OK - it's the string that contains only \
"\n"                 // error!
```

### Operators

| Priority   |  Character    |  Description                        | Association |
|:----------:|:--------------|:------------------------------------|:-----------:|
| Highest    |  ()           | Grouping                            |             |
|            |  ^            | Reverse                             |             |
|            |  []           | Substring                          |             |
|            |  +            | Concatenation                       |   left      |
| Lowest     |  =~           | Find                                |             |

```javascript
"a" + "b"                   // = "ab"
"a" + "b" + "c"             // = "abc"
"a" + 1                     // = "a1"
1 + "a"                     // = "1a"
^"abc"                      // = "cba"
^"abc" + "d"                // = "cbad"
^("abc" + "d")              // = "dcba"
"abcdefg"[1..3]             // = "bcd" (elements from 1 to 3, including 3)
"abcdefg"[1]                // = "b" (singleton range)
"abc"[1..5]                 // = error! (out of range)
^"abc"[0]                   // = "c"
^("abc"[0])                 // = "a"
"abccde" =~ "c"             // = 2
"I like ice cream" =~ "ice" // = 7
"abccde" =~ "f"             // = -1
2^"abcd"=~"d"               // = 8
2^2^"abcd"=~"d"             // = 256
2^"a"                       // error!
```

Remarks: 

1. The binary `+` operation can operate with String and Int. In this case the integer is automatically cast to string.
2. The substring operator is taking a range, e.g. `"cactus"[1..2]` or singleton range `"cactus"[1]`. If using a non-singleton range, only integer literals can be used, e.g. `"cactus"[1+1..3]` is illegal. For singleton range any int expression can be used, e.g., `"cactus"[1-1^5]` is Okay.
3. In the expression `X =~ Y`, the find operator returns the index of the first occurrence of Y as a substring in X (indices start from 0), or -1 if Y is not in X.
4. The binary `+` operation has higher precedence over `X =~ Y` for both strings and integers. Hence,
```javascript
"abc" =~ "b" + 1     // = -1 
("abc" =~ "b") + 1   // = 2
```

## Map

Map/Dictionary/Associative array is collection which consists pairs of key and value. In this assignment keys will be restricted to String and values to Integer.

```javascript
{} // empty map
{a:1, b:2, c:3}
{fish: 1^5-99, x_1: (19 + 6) / 5, t2: "aa" =~ "b"}
```

A map can't have duplicate keys.
```javascript
{a:1, b:2, a:3}  // error!
```

In the initialization form of maps, the names for the keys have the same limitation as for variable names, i.e. only variable names syntax for map's keys is allowed. For example, the following is an error since `$` cannot be used for a variable name.
```javascript
{a$b:1}
```
As we shall see later, the string `"a$b"` actually can be used as a key in a map, but only when using the subscript operator.

## Variables

Any expressions can be stored into variables. Our language is strongly-typed.

The syntax for declaring a variable is
```javascript 
var <VARNAME> = expr
```

> Notice that in our syntax, upon declaration, a variable *must* be initialized with a value.

Right-hand ```expr``` might be of type `Int`, `String` or `Map`. The type of the variable is the same as the type of the expression. A variable can be declared only once.

> Reminder: Variable name `<VARNAME>` is composed of the following characters: `a-z 0-9` and `_` (i.e., a composition of lower case letters, digits and underscore). A variable name must begin with a letter. Examples of valid names are: `var24, t, myvar`. Examples of invalid names are: `88, 69_, aFG, K, 8i`.

```javascript
var x = 99        // x is Int
var y = 9 * 5     // y is Int
var s = "foo"     // s is String
var m = {xyz:1}   // m is Map   
```
Alternatively, a variable can be declared along with its type.
The syntax for declaring a variable with a type is: `var <VAR_NAME> : <TYPE> = expr`, where `<TYPE>` is  Int, String or Map. The left-hand side type must match the type of the right-hand side expression.

```javascript
var     x :Int       =    99        // OK
var     xx:String    =   "aa"       // OK
var     a: Map       =    {}        // OK
var     y: Int       =    {}        // error!
var     z:String     =    1         // OK - automatic casting from Int to String
```

The syntax for variable assignment is: 
`<VARNAME> = expr` 
Notice that in an assignment the left-hand side variable must be previously declared and its type also must match the type of the expression on the right-hand side.

```javascript
var x:int = 99
var y = 100
x = 15              // now x equals to 15
y = 16              // OK, the type of 'y' is int
x = "12"            // x has type Int => error!
```
## Maps Operations

A value in a map, can be read or set either by the dot operator `.` or the subscript operator `[]`.

**Dot operator**

```javascript
{cat:1+1,dog:2*2}.cat       // = 2
var m = {a:(1+1)-1}
m.a                         // = 1
m.a = 5 * 5                 // m = {a:25}
```

The dot operator allows us only to get/set values in a map, which their name adhere to variable name syntax (e.g. `m.x#b` is invalid, even if the map `m` contains `x#b` as one of its keys). 

With the subscript operator a key can be any string.

**Subscript operator**

```javascript
var m = {x:99}                 // m = {x:99}
m["x"]                         // = 99
m["x"] = 101                   // m = {x:101}
m["x"]                         // = 101
m.x                            // = 101
m["y"] = 15                    // m = {x:101, y:15} (y is a new key)
m["y@#$Z"] = 88                // m = {x:101, y:15, y@#$Z:88}
```
> Trying to get the value for a key that does not exist in a map is an error.

**self increment/decrement operator for map's members (bonus)**

```javascript
var m = {x:99}                 // m = {x:99}
m["x"]$                        // = 99
m                              // m = {x:100}
$m["x"]                        // = 101
m["x"]                         //  m = {x:101}
```

**Destructuring assignment (bonus)**

Destructuring assignment allows to extract or to assign values to variables out of a map.

The syntax for destructuring assignment is:

`{VAR-1, VAR-2, VAR-3, ...} = <map expression>`

Where `VAR-i` is a legal variable name

```javascript
var m = {a:1, b:2, c:3}        // m = {a:1, b:2, c:3} 
var a = 5                      // a = 5
{a,b} = m                      // a = 1, b=2 (b is a new int variable)
a                              // = 1
b                              // = 2
{d} = m                        // error, m has no member for 'd'
var c = "a"                    // c="a"
{c} = m                        // error, type mismatch
{} = m                         // OK, nothing happens
```

## Whitespace

Whitespace ` ` (space) or `\t` (tab) are ignored (only useful to separate tokens).

## Output

Expressions and statements end by `\n` or `;`. Only expressions/statements that are ended with `\n` are outputted. Expressions that end with `;` are not outputted, even if after `;` a `\n` is followed. Empty lines that contain only `\n` or `;` are OK (no error and no feedback).

The format for the outputs:

1.  For expressions: `it:<TYPE>=<EXPRESSION>`
2.  For variables declaration/assignment:`<VARNAME>:<TYPE>=<EXPRESSION>`

**Print Int Expression/Variable**

Input:
```javascript
5 + 99-5
var x = -8
x = 9
```
Ouput:
```javascript
it:Int=99
x:Int=-8
x:Int=9
```

**Print String Expression/Variable**

For strings expressions, we print strings content with enclosing `"`.

Input:
```javascript
"xyz"
var x = "a" + "b"
```

Output:
```javascript
it:String="xyz"
x:String="ab"
```

**Print Map Expression/Variable**

For Maps expressions, we print maps content, such that entries are sorted by lexicographical order according to map's keys names.

Input:
```javascript
{b:1,a:14}
var x = {}
x.a = 5
```

Output:
```javascript
it:Map={a:14,b:1}
x:Map={}
x:Map={a:5}
```

## Handling Errors

An error may occur on:

* Illegal syntax (discovered by flex/bison)
* Duplicate declaration of a variable
* Variable declaration without initialization
* Using undefined variable in expressions or assignments
* The type of a variable on the Left-hand side does not match the right-hand side expression
* Zero division
* Out of bound range/get/set
* Any other error specified/implied earlier in the assignment

Commands that produce feedback are printed regularly, until an error is discovered. On the first error, just print `error` and exit.

## More Examples

Input:
```javascript
var x = 0
$x && $x; x
```

Output:
```javascript
x:Int=0
it:Int=2
```

Input:
```javascript
var x = 0;x$ && $x; x
```

Output:
```javascript
it:Int=1
```
## Notes

You can use the following makefile
```make
ex3: lex.yy.o ex3.tab.o
	g++ ex3.tab.o lex.yy.o -o a.out

ex3.tab.o: ex3.tab.c
	g++ -c ex3.tab.c

lex.yy.o: lex.yy.c
	g++ -c lex.yy.c

lex.yy.c: ex3.lex ex3.tab.h
	flex ex3.lex

ex3.tab.c ex3.tab.h: clean
	bison -d ex3.y

clean:
	rm -f *.h *.c *.o  *.exe
```

<blockquote>
<h3>General Notes</h3>
<li>You can use (and it's recommended) C/C++ standard libraries (e.g. C++ STL: string, set, map,
vector, etc.). Normally, the libraries are used for the grammar semantic (i.e. the actions callback),
which should be kept minimal (most of your work is to define Flex/Bison rules).

<li>Do try and write lots of test cases and check your work. The one supplied by me, does not pretend to
check even 1.78% of what you will be checked later (after the deadline).

<li>You can look at the make file at the end of the PPT #3

<li>Some characters are dierent between Linux and Windows OS (e.g., EOL). Thus, when you write
your own test files, don't forget to `dos2unix` when migrating them from your Win platform to Planets
Linux.

<li>You may consult others (friends, internet, etc...) but copying or communal work is forbidden. Please
do not plagiarize. We make all effort to catch such cases (remember, we have accumulated students
work for already 5 years).

<li>It is a long assignment (denition and implementation). Please read it carefully. Also, make sure to
get update on the Q & A.

<li>See the published input/output examples. Your grade should be (at least) 100 on those.

</blockquote>


**Good Luck!**