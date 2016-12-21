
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

In all the functions you will need to implement, you don't need to check the validity of the arguments for the functions.

## Problem Sets 1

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
* Input: `prefix` (string), `ls` - list of pairs, where a pair (name, value) is of type (string, number).
* Output: The sum of values, for all pairs such that `prefix` is a prefix of their name.

Examples:
```scheme
(sum-of-pairs-start-with "a" (list (cons "a" 1) (cons "b" 2) (cons "aa" 33) (cons "ca" 4))) ;; =34
(sum-of-pairs-start-with "aa" (list (cons "a" 1) (cons "b" 2) (cons "aa" 33) (cons "ca" 4))) ;; =33
(sum-of-pairs-start-with "aa" '()) ;; =0
``` 