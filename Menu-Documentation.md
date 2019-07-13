# Menu Documentation
This page contains basic information about how to use the IMenu interface and the ArrowedMenu class

## ArrowedMenu
This class deals with using up/down arrows and the enter key to select menu options in the console.

All IMenu classes should use this class. 
The basic functions needed to make a menu are:

### GetInstance - public static void GetInstance()

***
The ArrowedMenu class is a singleton so this function is used to get the One and Only instance of it.

Example:<br>
ArrowedMenu copyOfMenu = ArrowedMenu.GetInstance();

### Load - public void Load(string header, string footer, param string[] menuItems)
***
This function is used to load a new menu into the ArrowedMenu class.
Parameters
* (string) header - Text that appears above the menu options, use "" for no header
* (string) footer - Text that appears below the menu options, use "" for no footer
* (params string[])  menuItems - List of string parameters that are the menu options

This function should be called before the menu can be used

Example:<br>
ArrowedMenu.GetInstance().Load("Example Header", "Example Footer", "option1", "option2", "option3");

Output:<br>
Example Header

option1<br>
option2<br>
option3<br>

Example Footer

### Display - public void Display()
***
This function simply clears the console and prints out the currently loaded menu.

Example:<br>
ArrowedMenu.GetInstance().Display();

### GetNextMenu - public IMenu GetNextMenu()
***
This function is used to get the next menu from the user.

Returns the IMenu that represents the option that the user chose.
This function interacts with the user.

This function is used to determine the next menu to load or action to take.

Example:<br>
IMenu nextMenuToLoad = ArrowedMenu.GetInstance().GetNextMenu();

## IMenu
This interface is used as the base for all menus that are used.

All menus should implement this interface, be singletons, and use the ArrowedMenu class.

The functions used to make a menu work are:

### Display - public void Display()
***
This function should call the Load and Display funtions of the ArrowedMenu class.

### GetNextMenu - public IMenu GetNextMenu()
***
This function should call ArrowedMenu.GetNextMenu() and then process/start any console programs.

The return should be the next menu to load based on the users input.

<b>Look at one of the menu classes in the source code for examples of how the menus work.<b>
