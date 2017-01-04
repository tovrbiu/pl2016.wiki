## Introduction

In this assignment you will practice in ML, specifically you will use:
1. Writing recursive functions in ML
2. Using ML Pattern Matching capabilities
3. Using Clausal functions

## Q1: Mine Sweeper

In this question you will need to write simulator for the famous game "Mine Sweeper". 

In our Mine Sweeper there is an NXN grid, where the content of each square in the grid is either:
* Mine
* Digit: indicates the number of mines in the eight adjacent squares
* Blank: indicate there are no mines in the eight adjacent squares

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
The state of the game is the grid (which is two dimensional array of squares) and its status, thus its data type is:
```sml
type MineSweeperState = (Square list list * GameStatus);
```
