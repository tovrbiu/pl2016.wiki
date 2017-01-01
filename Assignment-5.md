
Due January 5, 2017 at 11pm

<blockquote>
<h3>Submission Notes</h3>
<li>Assignment name: Ex5
<li>Assignment weight: 18%
<li>The assignment should run on the department computer: u2
<li>Submission via <a href="https://submit.cs.biu.ac.il" target="_blank">submit system</a>.
<li>You must supply the following file: Ex5.scm
<li>At the <b>end</b> of your Ex5.scm file, you must add the following line:<br>
<b>(load "test.scm")</b>
<li>See the published input/output examples. Your grade should be 100 on those. Later, when coming to
grade you, we will use a different, larger and much more vicious test files.
<li>You may consult others (friends, internet, etc...) but copying or communal work is forbidden. Please
do not plagiaries. We make all effort to catch such cases.
<li>At the head of your file, add a remark with your: name, ID, group, user-name
</blockquote>

## General Notes (please read carefully!)

In this assignment, you will be practicing Scheme language. Make sure to use the `R5RS` dialect (as taught in class)

* You are allowed (and encouraged) to use the filter/map/reduce functions that were given in class.
* You are also allowed to use [built-in functions](https://people.csail.mit.edu/jaffer/r5rs_8.html) for: string (all functions, excluding `substr`, e.g. `string->list`, `string=?`), char, integer and boolean. For pair/list you can use the following basic functions: `car`, `cdr` (incl. `cddr`, etc.), `cons`, `length`, `null?`, `pair?`, `list-ref`, `reverse`, `append`. Other built-in functions of scheme are not allowed.
* In particular, you are **not allowed** to use `set!` operator (or any other imperative function), works that will use it **will not be checked**.
* For the functions you need to write, you don't need to check the validity of the type or the number of
arguments for your function. For example, if the function you write should receive a list of positive integers,
you can assume that it indeed will receive a list of positive integers.

## Q. 1

### Function: `starts-with`
* Input: `prefix` (string), `str` (string).
* Output: Returns `true`, if `prefix` is a prefix of `str`, `false` otherwise.

Examples:
```scheme
(starts-with "" "bazinga!")    ;; true
(starts-with "baz" "bazinga!") ;; true
(starts-with "bazinga!!" "bazinga!") ;; false
(starts-with "badinga!" "bazinga!") ;; false
``` 

### Function: `sum-of-pairs-start-with`
* Input: `prefix` (string), `ls` - list of pairs. The type of a pair (name, value) in `ls` is (string, number).
* Output: Returns the sum of values, for all pairs such that `prefix` is a prefix of their name.
* Note: Multiple pairs in `ls` may have the same name.

Examples:
```scheme
(sum-of-pairs-start-with "a" (list (cons "a" 1) (cons "b" 2) (cons "aa" 33) (cons "ca" 4))) ;; =34
(sum-of-pairs-start-with "aa" (list (cons "a" 1) (cons "b" 2) (cons "aa" 33) (cons "ca" 4))) ;; =33
(sum-of-pairs-start-with "aa" '()) ;; =0
``` 

### Function: `zip`
* Input: `ls1` (list of any type), `ls2` (list of any type).
* Output: Returns the corresponding pairs of the lists. If one list is shorter than the other, excess elements are discarded from the right end of the longer list.

Examples:
```scheme
(zip '(1 2) (list "a" "b")) ;; ((1 . "a") (2 . "b"))
(zip '(1 2) (list "a"))     ;; ((1 . "a"))
(zip '(1) (list "a" "b"))   ;; ((1 . "a"))
(zip '() (list "a" "b"))   ;; ()
``` 

### Function: `rotate`
* Input: `ls` (list of any type), `n` (integer number >= 0).
* Output: Returns a list, which is an `n` rotations of `ls` clock-wise. 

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
* Output: Returns a sort function (using quick-sort algorithm) that takes a list, and sorts its elements according to the provided `comp` function.
* Note: You can assume a valid `comp` function, and an appropriate list for your sort function.

Examples:
```scheme
(define ascsort (quicksort (lambda (x y) (- x y)))) ;; will sort numbers in ascending order
(define descsort (quicksort (lambda (x y) (- y x)))) ;; will sort numbers in descending order
(define charsort (quicksort (lambda (x y) (- (char->integer x) (char->integer y))))) ;; will sort characters in ascending order. char->integer returns the ascii code of a character

(ascsort '(1 6 -4 5 12 7))  ;;(-4 1 5 6 7 12)
(descsort '(1 6 -4 5 12 7)) ;;(12 7 6 5 1 -4) 
(charsort '(#\x #\a #\g #\i #\w #\s)) ;;(#\a #\g #\i #\s #\w #\x)
``` 

## Q. 2

In this question you will need to implement functions that represents some infinite sequences. For our sequences we have the following two complementing functions:
* `hd` - gets a sequence, and returns the head of the sequence.
* `tail` - gets a sequence, and returns a sequence that represent the rest of the sequence. 

You will need to implement the functions `hd` and `tail` (which should be extremely trivial, if you are doing it right). Notice that `hd` and `tail` will have a single definition, that will be used throughout for all sequences.

Also remember that you are not allowed to use imperative commands (thus you cannot rely on some mutable global state). You will have to figure out how accomplish this task in the "functional way" (your code for the sequences should be short: 1-2 lines per each). 

### Function: `seq`
* Input: `n` (integer number).
* Output: A function that represents the sequence: `n, n + 1, n + 2, n + 3, ...`

Examples:
```scheme
(define s (seq 3)) ;; the sequence 3, 4, 5, 6, ...
(hd s) ;; 3
(define s1 (tail s)) ;; the sequence 4, 5, 6, ...
(hd s1) ;; 4
(hd (tail s1)) ;; 5
(define s2 (tail (tail (tail s1)))) ;; the sequence: 7, 8, 9, ...
(hd s2) ;; 7
(hd (tail (tail (tail s2)))) ;; 10
(define s3 (seq -15)) ;; the sequence -15, -14, -13, ...
(hd (tail s3)) ;; -14
``` 

Notice that the output of `hd`, `tail` and `seq` is not given explicitly, but your implementation for the functions should match the `seq` specification as given.

### Function: `seq-gen`
* Input: `u` (any type), `g` - a function that generates the next number of the sequence.
* Output: Returns a function that represents the sequence: `u, g(u), g(g(u)), g(g(g(u))), ...`

Examples:
```scheme
(define s1 (seq-gen 3 (lambda (n) (- n 1)))) ;; the sequence 3, 2, 1, 0, ...
(define s2 (seq-gen 2 (lambda (n) (* n n)))) ;; the sequence 2, 4, 16, 256, ...
(hd s1) ;; 3
(hd (tail s1)) ;; 2
(hd (tail (tail s1))) ;; 1

(hd s2) ;; 2
(hd (tail s2)) ;; 4
(hd (tail (tail s2))) ;; 16
``` 

### Function: `cyclic-seq`
* Input: `ls` (a nonempty list of any type). 
* Output: Let `n` be the length of `ls`, and let `ls[i]` be the ith element in `ls`. Returns a function that represents the sequence: `ls[0], ls[1], ls[2], ..., ls[n-1], ls[0], ls[1], ...`

Examples:
```scheme
(define s (cyclic-seq '(1 2 3 4)))
(hd s) ;; 1
(hd (tail s)) ;; 2
(hd (tail (tail (tail s)))) ;; 4
(hd (tail (tail (tail (tail s))))) ;; 1
(hd (tail (tail (tail (tail (tail s)))))) ;; 2
``` 

## Q. 3

### Function: `make-dictionary`
* Input: have no arguments.
* Output: Returns an empty dictionary (a.k.a map/associative-array). 

A dictionary stores key-value entries. The key is of type string, and the value is of any type (possibly, different entries can have different types for their values). 

The operations of dictionary:
* Given a dictionary `d`, in order to add a new key-value entry to `d`, we apply a pair of type (string, any-type) as an argument to `d`: `(define new-d (d (cons "a" 5)))`. The value that is bound to `new-d` is a new dictionary. It contains all entries of `d` plus the new entry `("a", 5)`. In case the dictionary already has an entry with the same key, the old entry is replaced with the new one.
* To get the associated value to a key in a dictionary `d`, we apply the key (which is string) on `d`, for example: `(d "a")`. If the dictionary contains the key, its values is returned, otherwise a `'()` is returned (i.e. `'()` represents `null`). You may assume `'()` will never be given as a value for an entry.
* To get all entries of a dictionary `d` as list of pairs, we apply `d` with `'()`: `(d '())`. The order of the entries in the returned list is not important.

You can use the built-in functions `pair?` and `null?` in order to check if the argument for your function is a pair or an empty list, accordingly. You can also assume that the argument you will get could only be one of the following: string, a pair of (string, any type) or `'()`.  

Examples:
```scheme
(define d (make-dictionary)) ;; creates an empty dictionary (bind it to d)
(define d1 (d (cons "a" 1))) ;; d1 is a dictionary with a single entry ("a", 1)
(d1 "a") ;; = 1
(define d2 (d1 (cons "b" 15))) ;; d2 is a dictionary with the entries ("a", 1), ("b", 15)
(d2 "a") ;; = 1
(d2 "b") ;; = 15
(define d3 (d2 (cons "a" 66))) ;; d2 is a dictionary with the entries ("a", 66), ("b", 15)
(d3 "a") ;; = 66
(d3 '()) ;; = (("a" . 66) ("b" . 15))
(define d4 (make-dictionary)) ;; creates an empty dictionary (bind it to d4)
((d4 (cons "a" 99)) "a") ;; = 99
``` 

### Function: `most-common-word`
* Input: `str` (string).
* Output: Returns the pair (w, number-of-occurrences), where `w` is the most common word (a word is a nonempty sequence of characters, excluding white-spaces) in `str`.

The words in the input string are separated by ` ` (a single space). You can assume the words in `str` will always be separated by a single space, and it will not have preceding or succeeding spaces. In other words, you can assume the following structure for `str`: "W1 W2 W3 ... Wn", where Wi is a word. `str` will not be empty, but may contain only a single word. You may also assume, the most common word is unique (i.e no ties in the number of occurrences). 

Examples:
```scheme
(most-common-word "cat") ;; ("cat" . 1)
(most-common-word "a dd a bb a bb cc bb bb aa") ;; ("bb" . 4)
``` 

# Good luck!!