
Due January 5, 2017 at 11pm

<blockquote>
<h3>Submission Notes</h3>
<li>Assignment name: Ex5
<li>Assignment weight: 18%
<li>The assignment should run on the department computer: u2
<li>Submission via <a href="https://submit.cs.biu.ac.il" target="_blank">submit system</a>.
<li>You must supply (at least) the following files: Ex5.scm
<li>At the head of your Flex/Bison files, add a remark with your: name, ID, group, user-name
</blockquote>

# Introduction

In all the functions you will need to implement, you don't need to check the validity of the arguments for the functions. If for example, it's written that the input for the function is integer number greater than zero, then your function will be tested with such inputs.

## Problems Set 1

### Function: `starts-with`
* Input: `prefix` (string), `str` (string).
* Output: `true`, if `prefix` is a prefix of `str`, `false` otherwise.

Examples:
```scheme
(starts-with "" "bazinga!")    ;; true
(starts-with "baz" "bazinga!") ;; true
(starts-with "bazinga!!" "bazinga!") ;; false
(starts-with "badinga!!" "bazinga!") ;; false
``` 

### Function: `sum-of-pairs-start-with`
* Input: `prefix` (string), `ls` - list of pairs. The type of a pair (name, value) in `ls` is (string, number).
* Output: The sum of values, for all pairs such that `prefix` is a prefix of their name.
* Note: Multiple pairs in `ls` may have the same name.

Examples:
```scheme
(sum-of-pairs-start-with "a" (list (cons "a" 1) (cons "b" 2) (cons "aa" 33) (cons "ca" 4))) ;; =34
(sum-of-pairs-start-with "aa" (list (cons "a" 1) (cons "b" 2) (cons "aa" 33) (cons "ca" 4))) ;; =33
(sum-of-pairs-start-with "aa" '()) ;; =0
``` 

### Function: `zip`
* Input: `ls1` (list of any type), `ls2` (list of any type).
* Output: The corresponding pairs of the lists. If one list is shorter than the other, excess elements are discarded from the right end of the longer list.

Examples:
```scheme
(zip '(1 2) (list "a" "b")) ;; ((1 . "a") (2 . "b"))
(zip '(1 2) (list "a"))     ;; ((1 . "a"))
(zip '(1) (list "a" "b"))   ;; ((1 . "a"))
(zip '() (list "a" "b"))   ;; ()
``` 

### Function: `rotate`
* Input: `ls` (list of any type), `n` (integer number >= 0).
* Output: a list, which is a `n` rotations of `ls` clock-wise. 

Examples:
```scheme
(rotate '(1 2 3 4) 1) ;; (4 1 2 3)
(rotate '(1 2 3 4) 2) ;; (3 4 1 2)
(rotate '(1 2 3 4) 4) ;; (1 2 3 4)
(rotate '(1 2 3 4) 5) ;; (4 1 2 3)
(rotate '(1 2 3 4) 0) ;; (1 2 3 4)
(rotate '(1 2 3 4) 23);; (2 3 4 1)
(rotate '() 3) ;; ()
``` 

### Function: `quicksort` (curried function)
* Input: `comp` - a comparison function, that takes two argument `x` and `y` and returns negative number if `x<y`, zero if they are equal, and positive number otherwise.
* Output: A sort function that takes a list, and sort its elements according to the given `comp` function.
* Note: You can assume a valid `comp` function and a valid list for your sort function.

Examples:
```scheme
(define ascsort (quicksort (lambda (x y) (- x y)))) ;; will sort numbers in ascending order
(define descsort (quicksort (lambda (x y) (- y x)))) ;; will sort numbers in descending order
(define charsort (quicksort (lambda (x y) (- (char->integer x) (char->integer y))))) ;; will sort characters in ascending order. char->integer returns the ascii code of a character

(ascsort '(1 6 -4 5 12 7))  ;;(-4 1 5 6 7 12)
(descsort '(1 6 -4 5 12 7)) ;;(12 7 6 5 1 -4) 
(charsort '(#\x #\a #\g #\i #\w #\s)) ;;(#\a #\g #\i #\s #\w #\x)
``` 

## Problems Set 2

In this problems sets you will need to implement functions that represents infinite sequence. Two related functions for sequences are `hd` and `tail`:
* `hd` - gets a sequence, and returns the head of the sequence.
* `tail` function - gets a sequence, and returns a sequence that represent the rest of the sequence. 
You will need to implement the functions `hd` and `tail` (which should be extremely trivial, if you are doing it right). Notice that the same implementation of `hd` and `tail` is used for all kinds of sequences.
Remember that you are not allowed to use imperative commands (thus you cannot rely on some mutable global state), so you will have to think how accomplish this task in the "functional way" (BTW, your code for the sequences should be short: 1-2 lines per each). 

### Function: `seq`
* Input: `n` (integer number).
* Output: a sequence that represents: `n, n + 1, n + 2, n + 3, ...`

Examples:
```scheme
(starts-with "" "bazinga!")    ;; true
(starts-with "baz" "bazinga!") ;; true
(starts-with "bazinga!!" "bazinga!") ;; false
(starts-with "badinga!!" "bazinga!") ;; false
``` 