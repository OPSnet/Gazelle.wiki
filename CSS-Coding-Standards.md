TABLE OF CONTENTS
-----------------

1. [FILE FORMATTING](#file-formatting)
1. [CODE STYLING](#code-styling)
1. [NAMING CONVENTIONS](#naming-conventions)
1. [USER INTERFACE](#user-interface)
1. [EXAMPLES](#examples)
    1. [PHP examples](#php-examples)
    1. [CSS examples](#css-examples)
    1. [SQL examples](#sql-examples)

## FILE FORMATTING

Tabs shall always be used for indentation.

Files shall be encoded in ASCII.

Files shall always use Unix-style line endings (LF). The program dos2unix
will take care of this for you, if you have files that use Windows-style
line endings (CR+LF) or old Mac-style line endings (CR).

## CODE STYLING

`property: value;` pairs shall be separated by a space, and the value
shall be followed by a semi-colon.

Multiple, related CSS selectors with the same declarations shall appear
on multiple lines to improve readability.

The opening brace shall be on the same line as the last related
selector with a space between the selector and the brace.

## NAMING CONVENTIONS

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

```
	<a href="foobar.php" style="font-weight: bold;">link text</a>

	.spellcheck {
		margin: 10px 0;
		font-size: 1.25em;
		font-weight: bold;
	}

	.linkbox .brackets:before,
	.linkbox .brackets:after,
	.top10_quantity_links .brackets:before,
	.top10_quantity_links .brackets:after {
		color: #757575;
	}
```
