Coding Standard
1. Naming Conventions
1.1 Variable Names

Variable names should be in lowercase.
For multiple-word variable names, use lower_case_with_underscores.
Boolean variables should preferably start with is / has / have (not mandatory but recommended).

Examples
price_of_tea_in_china
my_name
is_student = True
has_permission = False


1.2 Constant Names

Constants must be written in ALL CAPS.
Words should be separated using underscores.
Constants should be defined at the module level.

Examples
MAX_OVERFLOW
TOTAL_USERS
API_KEY


1.3 Method Names
Method/function names should be written in lower_case_with_underscores.
Method names should be descriptive and action-oriented.
Example
def my_function():
    print("Hello from a function")

1.4 Package and Module Names
Package and module names must be in lowercase.
If multiple words are required, use lower_case_with_underscores.
Name should be short, meaningful, and easy to import.
Examples
utils
data_processing
api_services


1.5 Class Names
Class names must use PascalCase (each word starts with a capital letter).
Class names should represent objects, not actions.
Example
class MyClass:
    x = 5

1.6 Exception Names
Exception names follow the class naming convention (PascalCase).
If the class represents an error, its name must end with Error.
Example
class InvalidUserError(Exception):
    pass

. Indentation Standard
Use 4 spaces per indentation level.
Never use tabs; use spaces only.
For long conditional statements or expressions, the next line should be indented.

Example
if (this_is_one_thing and
        that_is_another_thing):
    do_something()