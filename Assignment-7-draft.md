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
<li>You may consult others (friends, internet, etc...) but copying or communal work is forbidden. Please
do not plagiaries. We make all effort to catch such cases.
<li>At the head of your file, add a remark with your: name, ID, group, user-name
</blockquote>

## Introduction

In this assignment you will practice in Prolog.   

## Questions

### Q1: getElement
Write a relation getElement (L,N,R), where L is a list and N is an index. getElement sets R to the value of the element in the Nth position (first index is 0) in the list, and set R=undefined, if the index is out of the boundaries of the given list.
Examples:
```prolog
?- getElement ([45,12,3],1, R).
R=12 % feedback
?- getElement ([45,12,3],0, R).
R=45
?- getElement([45,12,3],-2, R).
R=undefined
```
### Q2: sumList

Write a relation sumList(List,Result), such that Result is the sum of the elements in List. The sum of an
empty list is 0. You can assume all the elements in List are numbers.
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

Write a relation pairs (LS,R). LS is a list. R is set to be a list that contains all pairs from L (for the order of the pairs in the result list, see the examples). R is set to [], if the list contains less than two elements.
Examples:
```prolog
?- pairs ([1,2,3,4,5], R).
R = [[1,2],[1,3],[1,4],[1,5],[2,3],[2,4],[2,5],[3,4],[3,5],[4,5]]. % feedback
?- pairs ([a,b,c], R).
R = [[a, b], [a, c], [b, c]]
?- pairs ([1],R).
R=[]
?- pairs ([[]],R).
R=[]
```

### Q4: transpose

A)
Write a relation `takeFirst(LSS,Result)`, such that `LSS` is a list of lists and `Result` is a list that its ith element is the first element of the ith list in `LSS`.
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

Notice you should implement this relation almost exactly as in (A), the purpose of the relation is to ease the implementation of the next relation you need to write.

C)
Write a relation `selectCol(LSS,N,Result)`, such that `LSS` is a list of lists, `N` is an index, and `Result` is a list that its elements is the Nth element of each list in `LSS`. Note: here, counting starts from `1`, not `0`.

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

Hint: use `takeFirst` and `dropFirst`.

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

The following questions are not mandatory, and are just for your own practice. You will not be graded on these questions.

### Q5: tupleOccurrences

Write a relation tupleOccurrences(Tuple;N; List), such that it returns true for a tuple Tuple = t(a, b) a
number N and a list List, only if the number of occurrence of t(a, b) or t(,; a) in List is at least N.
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

## General Notes

1. Notice that all the relations you need to implement in this assignment find, at most, a single solution.
Don't forget to use cut where appropriate.
2. The output is handled by Prolog/Tests, so don't write any output.
3. You are allowed to use only the following built-in relations: length, member, not, append and reverse.
For example, if you want to use sort you must implement it by yourself. Also, use of any external software
(that writes your code) is not allowed.
