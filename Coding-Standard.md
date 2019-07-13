# Coding Standard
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
* New menus should use the ArrowedMenu class

## Naming
* Interface names should begin with I
* Functions should be named so that a comment is not needed to understand what it does
* Class member variables and functions should start with upper case letters followed by camel case (ExampleMember)
* Local variables should be lower starting camel case (exampleVariable)

## Brackets
* All ifs and loops statements must have brackets (even one liners)
* All switch cases must have brackets
* All brackets must follow the [Allman](https://en.wikipedia.org/wiki/Indentation_style#Allman_style) style

## Misc
* Variables should initialized or set at declaration
* Functions should have one return
* Any resources (audio files, I/O files) should be located in the Resources folder
* All switches must have a default case
* Add yourself to the Credits text file for recognition




