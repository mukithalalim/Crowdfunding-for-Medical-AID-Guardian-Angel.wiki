# Naming Conventions:

## Variable Name:

Variable name we'll use in lower case. For multiple word variable, they should in “lower_case_with_underscores”.

Ex:

total_amount_of_money
sum_of_even

For the Boolean type variable start with “is”.
Ex: is_valid = True

## Constants Name:
Constants are usually defined on a module level and written in all capital letters with underscores separating words.

Examples
MAX_OVERFLOW
TOTAL

## Method Name:
Method name should in lower case. For multiple word variable, they should in “lower_case_with_underscores”.

Example:
def my_functioin():


## Package and Module Names:
Package or module name should in lower case and short. For multiple word variable the should in “lower_case_with_underscores”.

## Class Name:
Class names should normally use the Pascal Casing convention.

Example:
class MyClass:

## Exception Names:
Because exceptions should be classes, the class naming convention applies here. However, you should use the suffix “Error” on your exception names (if the exception actually is an error).

## Indentation:
* Use 4 spaces per indentation level. (Python 3 disallows mixing the use of tabs and spaces for indentation)
* Use four space hanging indentation rather than vertical alignment:
  EX:  raise AttributeError(

        'Here is a multiline error message '

        'shortened for clarity.'
* Separate top-level function and classes with two blank lines
* Separate method definition inside the class by one line
* Maximum length of the line should be less than 80 characters
* There should be no trailing white spaces
* Break long lines using parentheses and indent continuation lines by 4 spaces. 
  Include a trailing comma after the last import and put the closing parenthesis on 
  its own line.
* Use a single blank line between the last import and any module-level code, and use 
  two blank lines above the first function or class.

Example:
if (this_is_one_thing and
….that_is_another_thing):
….do_something()