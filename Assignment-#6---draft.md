## Introduction

In this assignment you will practice in ML, specifically you will use:
1. Writing recursive functions in ML
2. Using ML Pattern Matching capabilities
3. Using Clausal functions

Notes:
* It is recommended to use `let..in..end` and `case of` for expressions, where appropriate.
* You are allowed to use only the following standard libraries:
  * [SML List Libraries](http://sml-family.org/Basis/list.html)
  * [SML String Libraries](http://sml-family.org/Basis/string.html)
  * [SML Char Libraries](http://sml-family.org/Basis/char.html)
* This [file](http://sml-family.org/Basis/char.html) contains all data types definitions and empty implementation of the functions you have to implement. You are allowed to add any function of your own.
* Your will get score for each function, independently to the other functions you've implemented.


## Q1: Mine Sweeper

In this question you will need to write simulator for the famous game "Mine Sweeper". 

In our Mine Sweeper there is an NXN grid, where the content of each square in the grid is either:
* Mine
* Digit: indicates the number of mines in its (at most) eight adjacent squares
* Blank: indicate there are no mines in its (at most) eight adjacent squares

A square is either **revealed** (visible to the player) or **concealed** (not visible to the player).
Each grid is initialized with some mines on some squares, and consequently all other squares are determined to be either blank or digit (with the number of adjacent mines). When the game starts, all squares' content are concealed, and in each turn the player to reveal one of the concealed squares. There are three consequent to the revealed square:

1. A Mine was revealed => the player lost the game
2. All the concealed squares are mines => the player won the game
3. A blank square was revealed => all adjacent squares will be recursively revealed

The data types for square content and square is:
```sml
datatype SquareContent = Mine | Digit of int | Blank;
datatype Square = Revealed of SquareContent | Concealed of SquareContent;
```
The game state can be either on-going, player won or player lost. The data type accordingly is:
```sml
datatype GameStatus = OnGoing | Success | Failure; 
```
The state of the game is the grid (which is two dimensional array of squares, represented as list of lists) and its status, thus its data type is:
```sml
type MineSweeperState = (Square list list * GameStatus);
```
In case of an illegal input, you will use the following exception:
```sml
exception IllegalArgumentException;
```
In case of an invalid input you will return `raise IllegalArgumentException` (similar to the throw declaration in Java) instead of returning a value.

You will need to implement the following functions.

Notes:
- If the preconditions for a function are not met (here and henceforth), you should raise an IllegalArgumentException exception.
- Position (i,j): i is the row index and j is the column index.
- The left-top square is at position `(0,0)`, and the bottom-right is at position `(n-1, n-1)`.

### createMineSweeperGrid

**Signature**: 

```sml
val createMineSweeperGrid = fn : int * (int * int) list -> Square list list
```
**Input**: n - the dimension of the grid; mines - a list of positions for the mines.

**Output**: Initialized grid with concealed squares (i.e. of type either mine, digit or blank).

**Pre-conditions**: n > 0 and the positions for the mines are valid (in the bounds of the grid, and no duplication for the same position). 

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
**Illustration ** (M denotes mine, B denotes blank):

Positions form mines:

| |0|1|2|3|4|
| --- | --- | --- | --- | --- | --- |
|**0**| | M | | | |
|**1**| | | | | |
|**2**| | | M | M | |
|**3**| | | | | |
|**4**| M | | | | |

Result (concealed grid):

| |0|1|2|3|4|
| --- | --- | --- | --- | --- | --- |
|**0**| 1 | M | 1 | B | B |
|**1**| 1 | 2 | 3 | 2 | 1 |
|**2**| B | 1 | M | M | 1 |
|**3**| 1 | 2 | 2 | 2 | 2 |
|**4**| M | 1 | B | B | B |

### determineStatusOf

**Signature**: 

```sml
val determineStatusOf = fn : Square list list -> bool
```
**Input**: grid - the grid.

**Output**: true if the concealed squares in the grid are only mines, false otherwise.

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
**Input**: mineSweeperState (i.e. a pair of grid and status); move - the position the player selected to reveal.

**Output**: New game state: the selected square gets revealed (where the appropriate consequent is executed as explained above), and the game's status is updated accordingly. 

**Pre-conditions**: You can assume the grid is valid (e.g. the board is indeed NxN, etc.). The position needs to be valid (i.e. in grid's bounds and the selected square have not been revealed yet).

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
## Q2: Simplify Lambda Expression

