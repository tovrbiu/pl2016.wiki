# Programming Languages: Assignment #2 (Flex)

Due November 24, 2016 at 11pm

<blockquote>
<h3>Submission Notes</h3>
<li>Assignment name: Ex2.
<li>Assignment weight: 10%.
<li>The assignment should run on the department computer: u2.
<li>Submission via <a href="https://submit.cs.biu.ac.il" target="_blank">submit system</a>.
<li>You must supply (at least) the following files: makefile, ex2.lex.
<li>At the head of your Flex files, add a remark with your: name, ID, group, user-name.
<li>The running executable must bear the name: a.out.
</blockquote>

## Introduction

In this assignment you will write a preprocessor that converts CSS to Sass (i.e. transpiler - source-to-source compiler). 

**Background**: CSS (Cascading Style Sheets) is a style sheet language, and an important technology for websites, where its purpose is to describe the visual style of HTML documents. Sass extends CSS and provides additional features that don't exists in CSS, however, as it cannot be used directly in websites, it needs to be translated to a standard CSS file. The preprocessor you will write will only support a subset of Saas features. 
>Note: No prior knowledge in CSS/Sass is required for this assignment.

**Goals**: The goals in this assignment:

1. Practice flex & flex-automata.
2. Understand the power and limitation when parsing using regex/flex-automata.

## Description

### Terms
* EOF - End of file
* EOL - End of line `\n`
* WS - white space: space, tab or `\n`
* WSS - white spaces sequence: a sequence of zero or more WS
* NEWSS - non empty WSS
* NAME - sequence that starts with `a-z A-Z _` and followed by zero or more `a-z A-Z 0-9 - _`

### Supported Sass Features

**Variables**

Using variables allows to store style information in a variable, and to reuse the stored information throughout the stylesheet document.

Example:

Input (Saas):
```css
$font-stack:    Helvetica, sans-serif;
$primary-color: #333;

body {
  font: 100% $font-stack;
  color: $primary-color;
}
```

Output (CSS):
```css
body {
  font: 100% Helvetica, sans-serif;
  color: #333;
}
```

Variable declaration syntax:
`$ NAME WSS : WSS WORD WSS ;`

WORD here is a non-empty sequence of any character other than `;`.

Variable usage syntax:
`$ NAME`

When used,`$NAME` is replaced with the content of `WORD` (i.e. excluding the surrendering WSS). 

**import**

Import allows to include other Saas files into a Saas file.

Input (Sass):
```css
// this file will import a file named 'reset' into this file

@import 'reset';

body {
  font: 100% Helvetica, sans-serif;
  background-color: #efefef;
}
```

Output(CSS):
```css
// this file will import a file named 'reset' to this file



body {
  font: 100% Helvetica, sans-serif;
  background-color: #efefef;
}
```

In this assignment you do not actually need to include files, instead, you just need to check that the import command syntax is legal whenever used. Hence, the affect on the output (for a legal import) will only be to erase the import command from the output (i.e. the part that starts from @import up to the ending semi-colon), or to report on error in case of invalid syntax.

Import syntax:
`@import NEWSS ' NAME ' WSS ;`

**Mixin/Include**

Mixin command lets you define a parameterized block, that can be later on be used by include commands.

Input (Sass):
```css
@mixin border-radius($radius) {
  -webkit-border-radius: $radius;
     -moz-border-radius: $radius;
      -ms-border-radius: $radius;
          border-radius: $radius;
}

.box { @include border-radius(10px); }
```

Output(CSS):
```css
.box {
  -webkit-border-radius: 10px;
  -moz-border-radius: 10px;
  -ms-border-radius: 10px;
  border-radius: 10px;
}
```

The mixin command is erased from the output, and the include command is replaced by the parameterized block of the mixin command.

Mixin command syntax:
@mixin NEWSS NAME WSS ( $ NAME ) WSS { CONTENT }

CONTENT here is a non-empty sequence of any character, other than "}".

>Note: you may also assume `CONTENT` does not contain '@' or other variable declarations, other than the formal parameter to the block. In short, you don't need to check Sass content legality of CONTENT.

Include command syntax:

@include NEWSS NAME WSS ( VAL ) WSS ;

VAL here is a non empty sequence of `a-z A-Z 0-9`.

## Output

In case of a valid Saas, you will output the processed file to the standard output. Your output will copy the source text as is, except for the substitutions/erases you need to perform, as explained earlier.
> Note: even if a Saas file is valid, it may be produce invalid CSS. You **don't need** to check for the validity of the produced CSS. For example, the following is a legal Saas file, though it produces invalid CSS file.
```css
$font-stack:    Helvetica, sans-serif;
body {
  font: 100% $font-stack;
  color: $primary-color: #333;
}
```

If the input contains error, only the first error is printed, according to the following rules:


### Duplicate variable. Print: "Duplicate variable"

Input
```css
$x: aaa;
$x: bbb;
```
Output
```
Duplicate variable
```

### Unknown command. Print: "Unknown command"

Input
```css
@improt
```
Output
```
Unknown command
```

### Invalid VAR/IMPORT/MIXIN/INCLUDE command. Print "Invalid <COMMAND> command", where command is either IMPORT/MIXIN/INCLUDE.

Input
```css
@import 'qqq' #
```
Output
```
Invalid IMPORT command
```

### Unknown variable (i.e. a variable that is used without definition or prior to its definition). Print "Unknown variable"

Input
```css
body {
  font: 100% $font-stack;
  color: $primary-color;
}
```
Output
```
Unknown variable
```

Input
```css
$xy?z
```
Output
```
Unknown variable
```
> The variable here is `xy`, since `?` is not part of the pattern.

## General Notes

You can write in C/C++, but it's highly recommended (for your own benefit) to use C++ for its STL libraries. You are allowed to use the following functions in your code:
```c++
string trim(string s) {
    s.erase(s.begin(), find_if(s.begin(), s.end(), not1(ptr_fun<int, int>(isspace))));
	s.erase(find_if(s.rbegin(), s.rend(), not1(ptr_fun<int, int>(isspace))).base(), s.end());
    return s;
}

string replaceAll(string str, const string& from, const string& to) {
    size_t start_pos = 0;
    while((start_pos = str.find(from, start_pos)) != string::npos) {
        str.replace(start_pos, from.length(), to);
        start_pos += to.length(); 
    }
    return str;
}
```

For your make file you can use:
```make
a.out: lex.yy.c
	g++ lex.yy.c

lex.yy.c: clean
	flex ex2.lex
	
clean:
	rm -f *.out *.c
```

Notes:

1. You must use Flex's states functionality.
2. Your code will probably be also checked manually. In order to achieve a high grade, you should make sure
the action (of the pattern) is as short as possible. Long or complex code (e.g., string manipulation)
implies you did not use the full power of Flex (which will reflect in a lower grade).
3. You can get some preliminary help at:
    1. Compiler Design Using Flex And Yacc, ch. 3.7, p.30
    2. http://dinosaur.compilertools.net/flex/flex_11.html#SEC11
4. You may consult others (friends, internet, etc...) but copying or communal work is forbidden. Please
do not plagiaries. We make all effort to catch such cases.
5. Some characters are different between Linux and Windows OS (e.g., EOL). Thus, when you write
your own test files, don't forget to `dos2unix` when migrating them from your Win platform to u2 Linux.
6. Remember that your work will be checked (after the deadline) against tougher test files. Therefore,
make sure to write your own (malicious) test files.
7. If you have any confusion regarding the expected output, do consult with test files first.
