# Programming Languages: Assignment #2 (Flex)

Due November 3, 2015 at 11pm

## Introduction

In this assignment you will write preprocessor that converts CSS to Sass. 

**Background**: CSS (Cascading Style Sheets) is a style sheet language, and an important technology for websites, where its purpose is to describe the visual style of HTML document. Sass extends CSS and provides additional features that don't exists in CSS, however, as it cannot be used directly in websites, thus it needs to be translated to a standard CSS file. The preprocessor you will write will only support a subset of Saas features. 
>Note: No prior knowledge in CSS/Sass is required for this assignment.

**Goals**: The goals in this assignment:
1. Practice flex & flex automata.
2. Understand the power and the limitation of parsing using regex/automate.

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

Allow to store style information in a variable and to reuse the stored information throughout the stylesheet document.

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

The `$NAME` is replaced with `WORD` (i.e. without the surrendering WSS). 

**import**

Import allows to include other Saas files into a Saas file.

Input (Sass):
```css
// this file will import a file named 'reset' to this file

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

In this assignment we will not actually include files, but only check that the import command syntax is legal whenever used. Therefore, the affect on the output (for a legal import) will only be to erase the import command from the output (i.e. the part that starts from @import up to the ending semi-colon).

Import syntax:
@import NEWSS 'NAME' WSS ;

**Mixin/Include**

Mixin command let you define a parameterized block, that can be further used by include commands.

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

>Note: you may also assume it does not contain '@' or other variable declaration other than the formal parameter to the block. In short, you don't need to check the content legality of CONTENT.

Include command syntax:

@include WSS NAME WSS ( VAL ) WSS ;

VAL here is a non empty sequence of a-z A-Z 0-9.

## Output

In case of a valid Saas, you will output the processed file to the standard output.
> Note: even if a Saas file is valid, it may be that the produced file is not a valid CSS. You don't need to check the validity of the produced CSS. For example, the following is a legal Saas file, though it produces invalid CSS file.
```css
body {
  font: 100% $font-stack;
  color: $primary-color: #333;
}
```

If the input contains error, only the first error is printed as follows:

### Bad variable. Print: "Bad variable name"

Input
```css
$xyz?
```
Output
```
Bad variable name
```

### Duplicate variable. Print: "Duplicate variable"

### Unknown command. Print: "Unknown command"

Input
```css
@import1
```
Output
```
Unknown command
```

### Invalid VAR/IMPORT/MIXIN/INCLUDE command. Print "Invalid <COMMAND> command", where command is either VAR/IMPORT/MIXIN/INCLUDE.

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

You can write in C/C++, but it's highly recommended to use C++ for its STL libraries. You are allowed to use the following functions in your code:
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