This page contains basic information about how to use the ArrowedMenu, IMenu interface, and the MenuFactory.

## ArrowedMenu
This class deals with using up/down arrows and the enter key to select menu options in the console.

All IMenu classes should use this class. 
The basic functions needed to make a menu are:

### GetInstance 
           public static void GetInstance()
The ArrowedMenu class is a singleton so this function is used to get the One and Only instance of it.

Example:<br>
`ArrowedMenu copyOfMenu = ArrowedMenu.GetInstance();`

### Load
           public void Load(string header, string footer, param string[] menuItems)
           public void Load(param string[] menuItems)
           public void Load(string headerOrFooter, bool useAsHeader, param string[] menuItems)

This function is used to load a new menu into the ArrowedMenu class.

Parameters:
* (string) header - Text that appears above the menu options, use "" for no header
* (string) footer - Text that appears below the menu options, use "" for no footer
* (string) headerOrFooter - Uses the bool param to use this string as a header or footer
* (bool) useAsHeader - Determines whether the headerOrFooter is used as a header or footer
* (params string[])  menuItems - List of string parameters that are the menu options

This function should be called before the menu can be used

Example:<br>
`ArrowedMenu.GetInstance().Load("Example Header", "Example Footer", "option1", "option2", "option3");`

### Display
           public void Display()

This function simply clears the console and prints out the first page of the currently loaded menu.

Example:<br>
`ArrowedMenu.GetInstance().Display();`

### GetNextMenu 
           public IMenu GetNextMenu()
           public IMenu GetNextMenu(out string chosenString)

This function is used to get the next menu from the user.

Parameters:
* (out string) chosenString - The raw string of the option that is chosen will be put into this out string

Returns the IMenu that represents the option that the user chose.
This function interacts with the user.

This function is used to determine the next menu to load or action to take.

Returns null if the next menu could not be determined.
The out parameter will be the string representation of the option chosen by the user. 

Example:<br>
`string outString = "will become the option chosen by the user";`<br>
`IMenu nextMenuToLoad = ArrowedMenu.GetInstance().GetNextMenu(out outString);`

## IMenu
This interface is used as the base for all menus that are used.

All menus should implement this interface, be singletons, and use the ArrowedMenu class.

The functions used to make a menu work are:

### Display 
           public void Display()

This function should call the Load and Display functions of the ArrowedMenu class.

Example:<br>
`ArrowedMenu.GetInstance().Load("Example Header", "Example Footer", "Option1, "Option2");`<br>
`ArrowedMenu.GetInstance().Display();`<br>

Output:<br>
Example Header

Page 1/1<br>
Option1<br>
Option2<br>

Example Footer

### GetNextMenu 
           public IMenu GetNextMenu()

This function should call ArrowedMenu.GetNextMenu() and then process/start any console programs.

The return should be the next menu to load based on the users input.

<b>Look at one of the menu classes in the source code for examples of how the menus work.<b>

## MenuFactory

The menu  factory is used by the ArrowedMenu class for getting correct IMenu objects.

### GetMenuFromString
           public static IMenu GetMenuFromString(string menuString)

This function returns the corresponding menu with the given string.
The default return value is null.

Parameters:
* (string) menuString - the string that the function will look up to associate with an IMenu object to return

Example:<br>
`HomeMenu homeExample = (HomeMenu)MenuFactory.GetMenuFromString("Home");`<br>

Each IMenu class should contain a constant string that represents the string value that is associated with that menu object in the MenuFactory. This constant string should be added to the MenuFactory switch so that it can return any newly added IMenu type.

Example in HomeMenu:<br>
`public const string HOME_MENU_STRING = "Home";`<br>
