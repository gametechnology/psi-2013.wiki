The HudHelpText component can be used to display text boxes with customized help texts for the player throughout the ship.

The ship class contains the variable 'help' which holds a reference to the HudHelpText object.

By pressing the 'P' key, the player can display the help text for the station he is in, or the ship map if he's not in a station.

## Modifying the help text
The function 'setHelpText' is used to modify the text to be displayed by passing a variable of type 'const wchar_t*'.

The example below demonstrates how the text is changed from the Ship class:

`help->setHelpText(L"New help text");`

The second example shows how the text can be modified from a station:

`((Ship*)parent)->help->setHelpText(L"todo: Exit station: 'Esc'");`