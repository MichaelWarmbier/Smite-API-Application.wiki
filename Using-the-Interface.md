

This application uses a command-line interface (CLI) that works by outputting information, awaiting input, and then using that input accordingly. While most incorrect input is handled correctly, doing so will potentially break the flow logic. If the application seems not to respond or work properly, please reload it. To make it easier to view old information, the screen never clears on its own.

### Login

You can login to the application by using your Hi-Rez provided Developer ID and Authorization Key. These are required as they are used to access the API itself. None of the information you provide is collected and will only be used for the purpose of contacting the API. You can also set a custom login using the 'preferences' sub-menu.

### Main Menu

Every time you enter this menu, the current patch, timestamp, return language and return format will be provided. When approached with a menu listed with numerical options, type in the number of the desired option and press enter to continue.

### Preferences

Through the main menu, you can enter the _preferences_ menu and change the following:

`Set Custom Login` - Set login information associated with previously entered credentials to avoid circumvent typing them in the future.<br>
`Set Custom Download Path` - Set location for downloaded files to go.<br>
`Set Return Language` - Sets the language that supported methods will return in.<br>
`Set Return Format` - Sets the format data will be returned in; either JSON or XML.<br>

### Sub-menus

These menus work exactly the same as the main menu, but offer an extra option to go back by entering lowercase 'b'.

### Parameter Menus

Depending on the option you select, you may be asked to provide more information. That information may include:

- How you want to receive the results, with options for either a saved file, a link to the API or both.
- A player name.
- A God name.
- A match id number.
- A game mode to associate with.

If incorrect information is entered, the API may return an error or a null data set.

### Results

Once all this is complete, your results will be returned in either json or xml format, by link, file or both depending on your choices. The program will continue to run and start back at the main menu, and may be exited at any time by pressing CTRL + C on the keyboard.