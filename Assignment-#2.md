# Programming Languages: Assignment #2 (Flex)

Due November 3, 2015 at 11pm

## Introduction

In this assignment you will write preprocessor that converts CSS to Sass. 

**Background**: CSS (Cascading Style Sheets) is a style sheet language and an important technology for websites. Its purpose is to describe the visual style of HTML document. Sass extends CSS and provides additional features that don't exists in CSS, however as it cannot be used directly in websites, thus needs to be translated to a standard CSS file. The preprocessor you will write will only support processing of subset of Saas. No prior knowledge in CSS/Sass is required for this assignment.

**Goals**: The goals in this assignment:
1. Practice flex & flex automata.
2. Understand the parsing limits of regex/automate

## Description

### Terms
* EOF - End of file
* EOL - End of line '\n'
* WS - white space: space, tab or '\n'
* WSS - white spaces sequence: a sequence of zero or more WS
* NEWSS - non empty WSS
* NAME - sequence that starts with a-z, A-Z and followed by zero or more a-z, A-Z, 0-9, '-', '_'

### Supported Sass Features

**Variables**

Allow to store style information in variable and reuse the stored information throughout the stylesheet.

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

Input (CSS):
```css
body {
  font: 100% Helvetica, sans-serif;
  color: #333;
}
```

Variable declaration syntax:
'$' NAME WSS ':' WSS WORD ';'

WORD here is a non-empty sequence of characters, other than ';'.

Variable usage syntax:
'$' NAME

**import**

Import allows to include other Saas files into a Saas file.

```css
// this file will import a file named 'reset' to this file

@import 'reset';

body {
  font: 100% Helvetica, sans-serif;
  background-color: #efefef;
}
```
