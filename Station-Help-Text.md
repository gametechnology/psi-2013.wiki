The HudHelpText component can be used to display text boxes with customized help texts for the player throughout the ship.

The ship class contains the variable 'help' which holds a reference to the HudHelpText object.

By pressing the 'P' key, the player can display the help text for the station he is in, or the ship map if he's not in a station.

## Modifying the help text
The function 'setHelpText' is used to modify the text to be displayed by passing a variable of type 'const wchar_t*'.

The example below demonstrates how the text is changed from the Ship class:

`help->setHelpText(L"New help text");`

The second example shows how the text can be modified from a station:

`((Ship*)parent)->help->setHelpText(L"todo: Exit station: 'Esc'");`

## Current texts
The current texts that are being displayed are (ordered by their location):

General:
* Press 'P' to show help

Ship map
* Move your player with 'WASD
* Press 'E' to enter a station

Power station
* Select a station by clicking on it's button
* Give power to the selected station by adjusting the slider
* Exit station: 'Esc'

Helm station
* Forward: 'W'
* Backwards: 'S'
* Roll left: 'A'
* Roll right: 'D'
* Pitch up: 'down'
* Pitch down: 'up'
* Jaw left: 'left'
* Jaw right: 'right'
* Exit station: 'Esc'

Navigation station
* Exit station: 'Esc'

Weapon station
* Shoot: 'space'
* Exit station: 'Esc'

Defense station
* Exit station: 'Esc'