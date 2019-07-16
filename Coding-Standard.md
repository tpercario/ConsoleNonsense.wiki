This page contains the basic requirements for all written code.

Pull requests that do not follow the standard may not be accepted.

## Comments
* Each file must have header comments containing Author Name, Creation Date, and a Brief File Description
* Comments should not be redundant 
* Comments should not be end line
 
## Project Scheme
* Each console program must be contained in its own Class Library
* All new console programs must have their own menu class that implements the IMenu interface
* IMenu classes should be singletons
* Menus should use the ArrowedMenu class

## Naming
* Interface names should begin with I
* Functions should be named so that a comment is not needed to understand what it does
* Get, Set, and Is functions should be prefixed with Get, Set and Is respectively 
* Class member variables and functions should start with upper case letters followed by camel case (ExampleMember)
* Local variables should be lower starting camel case (exampleVariable)
* Constants should be named in all uppercase with words separated by underscore (EXAMPLE_CONST)
* Variable names should be descriptive of what the variable represents (no `int giraffe = 3.14`)

## Variables
* Variables should be initialized or set at declaration
* One variable declaration per line 

## Brackets
* All if and loop statements must have brackets (even one liners)
* All switch cases must have brackets
* All brackets must follow the [Allman](https://en.wikipedia.org/wiki/Indentation_style#Allman_style) style

## Misc
* Functions should have one return
* Any resources (audio files, I/O files) should be located in the Resources folder
* All switches must have a default case
* No dead code
* Don't use goto
* The console cursor visibility should be false when returning control to the menus
* Any Third Party Libraries should be reference in the Credits 
* Add yourself to the Credits text file for recognition





