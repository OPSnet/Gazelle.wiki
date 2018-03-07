This page affects PHP code written in:
* classes/
* design/
* sections/

This is primarily for maintenance of pre-existing Gazelle code and new features that cannot yet be placed
in the new directory structure. This is largely copied from 
[WhatCD's Coding Standards](https://github.com/WhatCD/Gazelle/blob/master/docs/CodingStandards.txt). 

TABLE OF CONTENTS
-----------------

1. [FILE FORMATTING](#file-formatting)
1. [CODE STYLING](#code-styling)
1. [NAMING CONVENTIONS](#naming-conventions)
    1. [Function names](#function-names)
    1. [Variable names](#variable-names)
    1. [Class names](#class-names)
    1. [Miscellaneous names](#miscellaneous-names)
1. [COMMENTS](#comments)
1. [USER INTERFACE](#user-interface)
1. [EXAMPLES](#examples)

## FILE FORMATTING

Tabs shall always be used for indentation.

Files shall be encoded in ASCII.

Files shall always use Unix-style line endings (LF). The program dos2unix
will take care of this for you, if you have files that use Windows-style
line endings (CR+LF) or old Mac-style line endings (CR).

File names for PHP files shall be all lowercase and
use underscores instead of spaces.

## CODE STYLING

All statement blocks, including functions, shall have the opening brace
at the end of the same line with a space before the brace. The astute
reader will note that this is K&R style with the exception of the opening
brace in function definitions.

There shall be a space between a control structure statement (e.g. `if`,
`elseif` in PHP, `for`) and the following parenthesis.

There shall be a space around conditional operators.

When using ternary operators, spaces shall be used around the operators.

For PHP conditional blocks, `elseif` is to be used instead of `else if`.

In loops and conditional blocks, there shall be braces even if there is
only one statement.

In loops and conditional blocks, the statement(s) shall be placed on the
following lines.

When opening a PHP statement, `<?` shall be used instead of `<?php`. In
other words, use PHP's short tags.

Switch cases in index files shall not contain substantial code. The use
of include statements is acceptable.

When manually type casting, whitespace should not be used between the
cast operator and the variable.

## NAMING CONVENTIONS

Function, variable, and class names shall always be descriptive.

### Function names

PHP function names shall be written in `lowercase_with_underscores`.

### Variable names

PHP variable names shall be written in `CamelCase` with a leading
uppercase letter.

### Class names

PHP class names shall be written in `CamelCase` with a leading uppercase
letter.

PHP class constants shall be written in `CamelCase` with a leading
uppercase letter.

### Miscellaneous names

PHP global constants shall be written in `ALL_CAPS`.

PHP constants `true`, `false`, and `null` shall be written in all lowercase.


## COMMENTS

Use C89-style `/* ... */` comments for multi-line comments.

Use C99-style `// ...` comments for single-line comments.


## USER INTERFACE

All button labels shall use sentence case.

All table headings shall use sentence case.

All text-based buttons shall use the `brackets` CSS class.

Use common sense for design-related code. Microsoft's UI design guidelines
explain when certain form input controls should be used over others to
provide a familiar and intuitive interface. Refer to the following links
for the most likely issues to encounter in web design:

* http://msdn.microsoft.com/en-us/library/windows/desktop/aa511452.aspx
* http://msdn.microsoft.com/en-us/library/windows/desktop/aa511453.aspx
* http://msdn.microsoft.com/en-us/library/windows/desktop/aa511488.aspx
* http://msdn.microsoft.com/en-us/library/windows/desktop/aa511494.aspx


## EXAMPLES
]
```
	if ($Foo >= 0) {
		$SomeString = "this is a string $DiffString with more text";
	} elseif ($Foo == 0) {
		// other things happen
	} else {
		// more magic
	}

	function works_magic($Foo, $Bar) {
		return $Foo;
	}

	echo ($Foo == true ? 'foo is true' : 'foo is false');

	if ($Foo == true) {
		// magic happens
	}

	/*
	 * This is a good, multi-line comment.
	 *
	 * Please comment your code!
	 */

	// This is a good, single-line comment.
```