Due January 24, 2017 at 11pm

<blockquote>
<h3>Submission Notes</h3>
<li>Assignment name: Ex6
<li>Assignment weight: 28%
<li>The assignment should run on the department computer: u2
<li>Submission via <a href="https://submit.cs.biu.ac.il" target="_blank">submit system</a>.
<li>You must supply the following file: Ex6.sml (for your own convenience, a base file with all required definitions is given; see implementation notes at the end of the assignment).
<li>At the <b>end</b> of your Ex6.sml file, you must add the following line:<br>
<b>use "test.sml";</b>
<li>See the published input/output examples. Your grade should be 100 on those. Later, when coming to
grade you, we will use a different, larger and much more vicious test files.
<li>You may consult others (friends, internet, etc...) but copying or communal work is forbidden. Please
do not plagiaries. We make all effort to catch such cases.
<li>At the head of your file, add a remark with your: name, ID, group, user-name
</blockquote>

## Introduction

In this assignment you will practice in ML. Specifically you will practice in:

1. Writing recursive functions in SML.
2. Using SML Pattern Matching capabilities.
3. Using SML Clausal functions.

In case of an illegal input, that is, the preconditions for a function are not met, for any of the functions you have to implement, you should raise an IllegalArgumentException exception. You will use the following exception for that:
```sml
exception IllegalArgumentException;
```
In case of an invalid input, instead of returning a value, your function will return `raise IllegalArgumentException` (similar to the throw declaration in Java).

###Important note: 
You are <u>**not allowed**</u> to use ML imperative commands (i.e. variable assignment using ref). Works that will use it **will not be checked**.

## Q1: Mine Sweeper

In this question you will need to write simulator for the famous game "Mine Sweeper". 

![Mine Sweeper Game](https://github.com/tovrbiu/pl2016/blob/master/minesweeper.jpg)

In our Mine Sweeper there is an NXN grid, where the content of each square in the grid is either:
* Mine
* Digit: indicates the number of mines in its (at most) eight adjacent squares
* Blank: indicates there are no mines in its (at most) eight adjacent squares

A square is either **revealed** (visible to the player) or **concealed** (not visible to the player).
Each grid is initialized with some mines that are deployed on the grid, and consequently all other squares in the grid are determined to be either blank or digit (with the number of adjacent mines). When a game starts, all squares are concealed, and in each turn the player choose to reveal one of the concealed squares. There are three consequent to the revealed square:

1. A mine was revealed => the player lost the game
2. All the remained concealed squares are mines (also all mines are concealed) => the player won the game
3. A blank square was revealed => all adjacent squares will be recursively revealed

The data types for square-content and square is:
```sml
datatype SquareContent = Mine | Digit of int | Blank;
datatype Square = Revealed of SquareContent | Concealed of SquareContent;
```
The game status at any stage can either be on-going, success (player won) or failure (player lost). Accordingly, the data type is:
```sml
datatype GameStatus = OnGoing | Success | Failure; 
```
The state of the game is a pair, comprise of the grid (which is two dimensional array of squares, represented as list of lists) and the status of the game. Thus, the data type for mine sweeper is:
```sml
type MineSweeperState = (Square list list * GameStatus);
```

Notes:
- For a position (i,j) on the grid: i is the row index and j is the column index.
- For `nxn` grid, the left-top square is at position `(0,0)`, and the bottom-right is at position `(n-1, n-1)`.

You will need to implement the following functions.
### createMineSweeperGrid

**Signature**: 

```sml
val createMineSweeperGrid = fn : int * (int * int) list -> Square list list
```
**Input**: n - the dimension of the grid; mines - a list of positions to deploy the mines.

**Output**: Initialized grid of concealed squares (i.e. of type either mine, digit or blank).

**Pre-conditions**: n > 0, and the positions to deploy the mines are valid (i.e. all positions are within the bounds of the grid, and there is no duplication for the same position). 

Example:
Input:
```sml
- createMineSweeperGrid (5, [(0,1),(2,2),(2,3),(4,0)]);
[
[Concealed (Digit 1),Concealed Mine,Concealed (Digit 1),Concealed Blank,Concealed Blank],
[Concealed (Digit 1),Concealed (Digit 2),Concealed (Digit 3), Concealed (Digit 2),Concealed (Digit 1)],
[Concealed Blank,Concealed (Digit 1),Concealed Mine,Concealed Mine,Concealed (Digit 1)],
[Concealed (Digit 1),Concealed (Digit 2),Concealed (Digit 2),Concealed (Digit 2),Concealed (Digit 1)],
[Concealed Mine,Concealed (Digit 1),Concealed Blank,Concealed Blank,Concealed Blank]
]: Square list list
```
**Illustration** (M denotes mine, B denotes blank):

Mines deployment:

| |0|1|2|3|4|
| --- | --- | --- | --- | --- | --- |
|**0**| | M | | | |
|**1**| | | | | |
|**2**| | | M | M | |
|**3**| | | | | |
|**4**| M | | | | |

Result (initialized grid. Squares are concealed):

| |0|1|2|3|4|
| --- | --- | --- | --- | --- | --- |
|**0**| 1 | M | 1 | B | B |
|**1**| 1 | 2 | 3 | 2 | 1 |
|**2**| B | 1 | M | M | 1 |
|**3**| 1 | 2 | 2 | 2 | 1 |
|**4**| M | 1 | B | B | B |

### determineStatusOf

**Signature**: 

```sml
val determineStatusOf = fn : Square list list -> bool
```
**Input**: grid - the grid.

**Output**: true, if and only if the concealed squares in the grid are mines, false otherwise.

**Pre-conditions**: no preconditions, you can assume the grid is valid (e.g. the grid is indeed NxN, etc.).

Examples:
```sml
- determineStatusOf [
	[Concealed Mine,Concealed (Digit 2),Revealed (Digit 1)],
	[Revealed (Digit 1),Revealed (Digit 2),Concealed Mine],
	[Revealed Blank,Concealed (Digit 1),Concealed (Digit 1)]
	];
val it = false : bool
determineStatusOf [
	[Concealed Mine,Revealed (Digit 2),Revealed (Digit 1)],
	[Revealed (Digit 1),Revealed (Digit 2),Concealed Mine],
	[Revealed Blank,Revealed (Digit 1),Revealed (Digit 1)]
	];
val it = true : bool
determineStatusOf [
	[Concealed Mine,Revealed (Digit 2),Revealed (Digit 1)],
	[Revealed (Digit 1),Revealed (Digit 2),Revealed Mine],
	[Revealed Blank,Revealed (Digit 1),Revealed (Digit 1)]
	];
val it = false : bool
```

### revealSquare

**Signature**: 

```sml
val revealSquares = fn : MineSweeperState * (int * int) list -> Square list list * GameStatus
```
**Input**: mineSweeperState (i.e. a pair of grid and status); move - the position the player chose to reveal.

**Output**: New game state: the selected square gets revealed (and the appropriate consequent is executed as explained above), and the game's status is updated accordingly. 

**Pre-conditions**: You can assume the grid is valid (e.g. the board is indeed NxN, etc.). The position needs to be valid (i.e. within grid's bounds and the selected square have not been revealed yet).

Examples:
```sml
- val mss = ([
	[Concealed Mine,Concealed (Digit 1),Concealed Blank],
	[Concealed (Digit 1),Concealed (Digit 1),Concealed Blank],
	[Concealed Blank,Concealed Blank,Concealed Blank]
   ], OnGoing);
val mss =
  ([[Concealed Mine,Concealed (Digit #),Concealed Blank],
    [Concealed (Digit #),Concealed (Digit #),Concealed Blank],
    [Concealed Blank,Concealed Blank,Concealed Blank]],OnGoing)
  : Square list list * GameStatus
- val mss = revealSquare (mss, (0, 1));
val mss =  ([[Concealed Mine,Revealed (Digit #),Concealed Blank],
    [Concealed (Digit #),Concealed (Digit #),Concealed Blank],
    [Concealed Blank,Concealed Blank,Concealed Blank]],OnGoing)
- val mss = revealSquare (mss, (2, 2));
val mss =
  ([[Concealed Mine,Revealed (Digit #),Revealed Blank],
    [Revealed (Digit #),Revealed (Digit #),Revealed Blank],
    [Revealed Blank,Revealed Blank,Revealed Blank]],Success)
```
## Q2: Evaluate Lambda Expression

In this question you will write a function that evaluates lambda expressions. 
Lambda expressions will be given as strings. For example `"(#x.x) y"` is the expression `"(λx.x) y"` (the `#` symbol is used instead of`λ`). The goal in this question is to simplify lambda expression to its normal form. 
We will assume in this question that:

1. The given expressions have normal form.
2. There would be **no need** to perform alpha conversion at any stage.

Also, we will follow the standard conventions for omitting parentheses:

* Outermost parentheses are dropped: M N instead of (M N)
* Applications are assumed to be left associative: M N P may be written instead of ((M N) P)
* The body of an abstraction extends as far right as possible: λx.M N means λx.(M N) and not (λx.M) N

Notice, that you will **not** have to support the abbreviate form: λx.λy.λz.N is abbreviated as λxyz.N 

We will implement this goal, by breaking it down to sub-goals:
* Separate the input string into tokens
* Build the expression (parsing)
* Simplify
* Convert to string (implementation is given, no need to implement)
* Evaluate (implementation is given, no need to implement)

The tokens for lambda are: **`(`** (left parenthesis), **`)`** (right parenthesis), **`.`** (dot), **`#`** (lambda symbol) and **variables**, where variables have the pattern `[a-zA-Z0-9]+` (e.g. `a`, `a1`, `Ab1`, `1`, `1a`, etc.). You can use SML `Char.isAlphaNum` to check if a character is a letter or digit. 
The corresponding data type for this is:
```sml
datatype LambdaToken = LP | RP | D | L | V of string;
```
The data type that represents lambda expression is:
```sml
datatype LambdaExpr = Var of string | Abs of string * LambdaExpr | App of LambdaExpr * LambdaExpr;
```

We provide the following functions (you will find them useful for testing your code):
```sml
fun lambdaToString (Var(v)) = v
|	lambdaToString (Abs(v, e1)) = "(#" ^ v ^ "." ^ (lambdaToString e1) ^ ")"
|	lambdaToString (App(e1, e2)) = "(" ^ (lambdaToString e1) ^ " " ^(lambdaToString e2) ^ ")";

fun evalLambda str = lambdaToString (simplify (parseLambda (tokenizeLambdaString str)));
```

You will need to implement the following functions.

### tokenizeLambdaString

**Signature**: 

```sml
val tokenizeLambdaString = fn : string -> LambdaToken list
```

**Input**: A string containing the lambda expression

**Output**: The list of tokens. As usual, spaces ` ` are discarded, and they are used only for separating tokens (and for readability). 

**Pre-conditions**: Any other characters sequence other than the tokens and spaces are illegal, including `\t` (tab) and `\n` (newline). 

Examples:
```sml
- tokenizeLambdaString "x y z";
val it = [V "x",V "y",V "z"] : LambdaToken list
- tokenizeLambdaString "(#x.x x) z"
val it = [LP,L,V "x",D,V "x",V "x",RP,V "z"] : LambdaToken list
```

### parseLambda

**Signature**: 

```sml
val parseLambda = fn : LambdaToken list -> LambdaExpr
```

**Input**: list of tokens

**Output**: Lambda expression

**Pre-conditions**: the tokens forms legal lambda expression.

Examples:
```sml
- parseLambda [V "x",V "y",V "z"];
val it = App (App (Var #,Var #),Var "z") : LambdaExpr
- parseLambda [LP,L,V "x",D,V "x",V "x",RP,V "z"]; (* "(#x.x x) z" => App(Abs("x", App(Var("x"), Var("x"))), Var("z")) *)
val it = App (Abs ("x",App #),Var "z") : LambdaExpr 
```
> **Suggestion for the parsing algorithm:** 

>You can use shift-reduce technique to form a lambda expression from a list of tokens, as follows:

>The idea is to write a helper function (the form of clausal function is recommended for that function) that takes a tokens list and a stack (initially empty). Each recursive call it either reduces the stack, by examing the elements at the top of the stack (pattern matching would be very useful for that), or it makes a shift (i.e. moves the next token from the tokens list to the top of the stack). For the reductions, you will need to formulate the rules when to perform reduction to the top of the stack.

>Notes:

>1. The stack will contain terminals (`LambdaToken`) and non-terminals (`LambdaExpr`). For that, you will need to create a new data type, which comprise the union of `LambdaToken` and `LambdaExpr` (note that this new data type can be defined locally inside a `let..in..end` expression of your function).
2. Once you formulate the rules for reduction, most likely you would to add to the end of the tokens list, an additional special token (e.g. `EOF`) that indicates the end of the input. Accordingly, you can change the data type as follows (I'm Okay with that).
```sml
datatype LambdaToken = LP | RP | D | L | V of string | EOF;
```

### simplify

**Signature**: 

```sml
val simplify = fn : LambdaExpr -> LambdaExpr
```

**Input**: Lambda expression

**Output**: Simplified Lambda expression (i.e. in normal form)

**Pre-conditions**: there are no preconditions

Examples:
```sml
- simplify (App((Abs("x", Var("y"))), Var("z"))); (* (#x. y) z *)
val it = Var "y" : LambdaExpr
- simplify (App(Abs("x", App(Var("x"), Var("x"))), Var("z"))); (* "(#x.x x) z" *)
val it = App (Var "z",Var "z") : LambdaExpr
```

## Implementation Notes

* Each function will be scored individually.
* Where appropriate, it is recommended to use `let..in..end` and `case of` for your expressions.
* You are allowed to use only the following standard libraries:
  * [SML List Libraries](http://sml-family.org/Basis/list.html)
  * [SML String Libraries](http://sml-family.org/Basis/string.html)
  * [SML Char Libraries](http://sml-family.org/Basis/char.html)
* One of the caveats when writing code in SML is its errors reporting (i.e. in case you have syntax errors). [This page](http://www.smlnj.org/doc/errors.html) provides some information regarding errors and warnings in SML.
* This file [Ex6.sml](https://github.com/tovrbiu/pl2016/blob/master/Ex6.sml) contains all data types definitions and the exception definition, as well empty implementations of the functions you will need to implement in this assignment. 
  * You are allowed to add functions of your own.
  * In the base file, the types of the functions are explicitly given (it must be, since the implementation is missing), when you implement these functions, you can remove the explicit types and let to ML to do the type inference. You are encouraged to use clausal functions, and to use pattern matching in your clausal functions (it will shorten your code significantly). As an example, see the code of `lambdaToString`.
  * Before submitting: don't forget to uncomment the line `(* use "test.sml"; *)` (used for submission tests)


## Good luck!!