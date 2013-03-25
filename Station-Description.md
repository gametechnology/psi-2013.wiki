This wiki page describes the code design of the station classes and those that _might_ interact with them. # means they variable should be networked, - means private / protected and + means public.

# Classes
Classes that are influenced by these designs are the following:
* Game
* Teams
* Player
* Ship
* Station
* PowerStation
* DefenceStation
* NavigationStation
* HelmStation
* WeaponStation



## Game
The game class stores an array of teams.

_Currently there is a total of two teams._

`Team[] teams(2);`

## Team
The team class stores an array of ships appointed to that team.

_A minimal of one ship is required for a team._

`Ships[] ships(1+);`

## Player

The player class stores the player name.

`-string name`

## Ship

The ship class stores the players and the five stations. It will handle the main purposes such as being hit and serve as a main hub for the stations to collect information needed.

_A team can exist out of a minimum of two and a maximum of four players._

`List<Player> players (2-4);`

`PowerStation powerStation;`

`DefenceStation defenceStation;`

`HelmStation helmStation;`

`NavigationStation navigationStation;`

`WeaponStation weaponStation;`

_This function will call the damage function on the defence station._

`+Hit(int damage){};`

## Station
Station is an abstract class that lays down the basis each station requires.

_It has a reference back to the ship, this is so the individual stations can easily request information from the other stations._

`-Ship ship;`

_StationType is an enum that makes it easy to refer to which station is meant._

`-enum StationType{Power, Defence, Weapon, Helm, Navigation }`

_The type of the current station._

`-StationType type`

`-Player player#`

`-float PlayerOnStationTime#`

`-float StunTimeLeft#`

`+Station(Ship ship)'