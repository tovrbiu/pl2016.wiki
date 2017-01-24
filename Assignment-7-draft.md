Due February 05, 2017 at 11pm

<blockquote>
<h3>Submission Notes</h3>
<li>Assignment name: Ex7
<li>Assignment weight: 10%
<li>The assignment should run on the department computer: u2
<li>Submission via <a href="https://submit.cs.biu.ac.il" target="_blank">submit system</a>.
<li>You must supply the following file: Ex7.pl 
<li>See the published input/output examples. Your grade should be 100 on those. Later, when coming to
grade you, we will use a different, larger and much more vicious test files.
<li>You may consult others (friends, internet, etc...) but copying (including from the internet) or communal work is forbidden. Please do not plagiaries. We make all effort to catch such cases.
<li>At the head of your file, add a remark with your: name, ID, group, user-name
</blockquote>

## Introduction

In this assignment you will practice in Prolog. In any of the following questions, when coming to test your code, you can assume that a legal query will be used.

## Questions

### Q1: getElement
Write a relation `getElement (L,N,R)`, where `L` is a list and `N` is an index. `getElement` sets `R` to the value of the element in the Nth position of the list (the counting starts from 0), and sets `R` to `undefined`, if the index is out of the boundaries of the given list.

Examples:
```prolog
?- getElement([45,12,3],1, R).
R = 12 % feedback
?- getElement([45,12,3],0, R).
R = 45
?- getElement([1,b(1),c],2, R).
R = c
?- getElement([45,12,3],-2, R).
R = undefined
```
### Q2: sumList

Write a relation `sumList(List,Result)`, such that `Result` is the sum of the elements in `List`. The sum of an
empty list is `0`. You can assume that all the elements of the `List` are numbers.

Examples:
```prolog
?- sumList([1,2,3],R).
R = 6. % feedback
?- sumList([1,4,-2],R).
R = 3.
?- sumList([],R).
R = 0.
```

### Q3: pairs

Write a relation `pairs(LS,R)`. `LS` is a list. `R` is set to be the list that contains all pairs from `L` (for the order of the pairs in the result list, see the examples). if `LS` contains less than two elements, then `R` is set to `[]`.

Examples:
```prolog
?- pairs([1,2,3,4,5], R).
R = [[1,2],[1,3],[1,4],[1,5],[2,3],[2,4],[2,5],[3,4],[3,5],[4,5]]. % feedback
?- pairs([a,b,c], R).
R = [[a, b], [a, c], [b, c]]
?- pairs([1],R).
R=[]
?- pairs([[]],R).
R=[]
```

### Q4: transpose

A)
Write a relation `takeFirst(LSS,Result)`, such that `LSS` is a list of lists and `Result` is a list, such that its ith element is the first element of the ith list in `LSS`.
```prolog
?- takeFirst([[1,2,3],[4,5,6],[7,8,9]],R).
R = [1, 4, 7]. % feedback
?- takeFirst([[a,2,3],[12],[x,8,y,z]],R).
R = [a, 12, x].
?- takeFirst([[a,2,3],[],[x,8,y,z]],R).
false.
```

B)
Write a relation `dropFirst(LSS,Result)`, such that `LSS` is a list of lists and `Result` is a list of lists, where the ith list in `Result` is the ith list in `LSS` without the first element.
```prolog
?- dropFirst([[1,2,3],[4,5,6],[7,8,9]],R).
R = [[2, 3], [5, 6], [8, 9]]. % feedback
?- dropFirst([[a,2,3],[12],[x,8,y,z]],R).
R = [[2, 3], [], [8, y, z]].
?- dropFirst([[a,2,3],[],[x,8,y,z]],R).
false.
```

Notice you should implement this relation almost exactly as in (A); the purpose of the relation is to ease the implementation of the next relation you'll need to write.

C)
Write a relation `selectCol(LSS,N,Result)`, such that `LSS` is a list of lists, `N` is an index, and `Result` is a list that its elements is the Nth element of each list in `LSS`. 
> Note: the counting here starts from `1`, not `0`.

```prolog
?- selectCol([[1,2,3],[4,5,6],[7,8,9]],1,R).
R = [1, 4, 7]. % feedback
?- selectCol([[1,2,3],[4,5,6],[7,8,9]],3,R).
R = [3, 6, 9].
?- selectCol([[1,2,3],[4,5,6],[7,8,9]],4,R).
false.
?- selectCol([[1,2,3],[4,5,6],[7,8,9]],0,R).
false.
?- selectCol([[a,2,3],[12,1],[x,8,y,z]],1,R).
R = [a, 12, x].
?- selectCol([[a,2,3],[12],[x,8,y,z]],2,R).
false.
```

>Hint: use `takeFirst` and `dropFirst`.

D)
Write a relation `transpose(M, Result)`, such that `M` is a list of lists (a matrix), and `Result` is the transpose matrix of `M`. You can assume `M` is a legal `N x N` square matrix (`N>0`)).

```prolog
?- transpose([[1,2,3],[4,5,6],[7,8,9]],R).
R = [[1, 4, 7], [2, 5, 8], [3, 6, 9]]. % feedback
?- transpose([[1]],R).
R = [[1]].
?- transpose([[a,b],[c,d]],R).
R = [[a, c], [b, d]].
```

## Additional Questions

The following questions are **not mandatory**, and are just for your own practice. You **will not** be graded on these questions (i.e. these are not bonus questions).

### Q5: tupleOccurrences

Write a relation `tupleOccurrences(Tuple, N, List)`, such that it returns true for a tuple (Tuple=`t(a, b)`) a
number `N` and a list `List`, only if the number of occurrence of `t(a, b)` or `t(b, a)` in `List` is at least `N`.
Examples:
```prolog
?- tupleOccurrences(t(x,y), 1,[1,t(x,y),a(1,2,3),t(2,2),t(1,2),t(1,1),t(2,1)]).
true. % feedback
?- tupleOccurrences(t(1,2), 1,[1,t(x,y),t(2,2),t(1,2),t(1,1),t(2,1)]).
true.
?- tupleOccurrences(t(1,2), 2,[1,t(x,y),t(2,2),t(1,2),t(1,1),t(2,1)]).
true.
?- tupleOccurrences(t(1,2), 3,[1,t(x,y),t(2,2),t(1,2),t(1,1),t(2,1)]).
false.
```
### Q6: hasPath

Consider the following matrix (left bottom has coordinated of `(0, 0)`).


|1|1|1|
| --- | --- | --- | 
|**1**| **0** | **1** | 
|**1**| **1** | **0** |

Assume you are in cell `A=(x,y)`, you can go from cell `A,` **regardless** to its content, to its neighbor cell `B`, only if `B` has a content of `1` (i.e. which means it accessible). The allowed movement to the neighboring cells is only axis aligned (i.e., up, down, left and right). 

We will represent such matrices in Prolog by indicating the accessible cells as facts. The fact `accessible(x,y)` means that the cell `(x,y)` has content `1`. If there is not fact for a cell, then its content is assumed to be `0`. For example, the above matrix will be represented by:
```prolog
accessible(0,0).
accessible(0,1).
accessible(0,2).
accessible(1,0).
accessible(1,2).
accessible(2,1).
accessible(2,2).
```
Write a relation `haspath(X,Y,TX,TY,R)` which sets `R=1` if there is a path from `(X,Y)` to `(TX,TY)` in the given matrix (represented by the facts), and `R=0` otherwise.
If the input is out of the matrix boundaries (either `X`, `Y`, `TX`, or `TY` are less than `0`), then `R` should be set to `0`.  
Examples (for the above matrix):
```prolog
-? haspath(2,0,2,0,R).
R=1
-? haspath(2,0,2,1,R).
R=1
-? haspath(2,0,1,1,R).
R=0
-? haspath(2,0,2,2,R).
R=1
-? haspath(-2,0,12,10,R).
R=0
```

## General Notes

Notice that all the relations you need to implement in this assignment find, at most, a single solution.
> **A note about 'cut'**: 

>You may want to use cut (`!`) for some of the relations in this assignment. In all the mandatory questions of this assignment, cut helps you to prevent unwanted additional results, i.e. your first result is the correct result, however if the user asks for more results (using `;`), due to Prolog backtracking, your relation may produce additional wrong results. You can design your relation to overcome this issue without cut, but my suggestion is to keep it as it is (i.e. your relation may return additional wrong results) for the meanwhile until next week, which will have a dedicated lesson on Prolog's cut (and then the fix for this issue will be simply adding `!` where needed). 

>Regarding non-mandatory questions, the cut seems more essential for these questions, so I suggest to wait with the implementation of them until the next lesson.

Other Notes:

1. The output is handled by Prolog/Tests, so don't write any output.
2. You are allowed to use only the following built-in relations: length, member, not, append and reverse.
For example, if you want to use sort you must implement it by yourself. Also, use of any external software
(that writes your code) is not allowed.
