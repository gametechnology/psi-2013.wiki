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

![Name here](http://img.photobucket.com/albums/v230/Tydrace/station_uml_diagram_zps4ef4513a.png)

## Game
The game class stores an array of teams. There's currently a total of two teams.

## Team
The team class stores an array of ships appointed to that team. A minimal of one team is required.

## Player

The player class stores the player name in case a station requires it (for example: showing which player is manning it).

## Ship

The ship class stores the players and the five stations. It will handle the main purposes such as being hit and serve as a main hub for the stations to collect information needed. A team can exist out of a minimum of two and a maximum of four players.

## Station
Station is an abstract class that lays down the basis each station requires. It has a reference back to the ship, this is so the individual stations can easily request information from the other stations.

StationType is an enum that makes it easy to refer to which station is meant.

`-enum StationType{Power, Defence, Weapon, Helm, Navigation }`

The abstract function _DoShakeCamera()_ has to be implemented by each station individually because of the difference in views, but it required because the view should shake when the ship is hit.

Power and damage will request such information through its reference of the ship class from the PowerStation and DefenceStation.

## PowerStation

The power station uses `Dict<StationType, int) stationPower#` to store the individual power stations. When a station requires to know his current power level it can call this station's GetPower(), which will calculate the power allocated to the station along with the possible modifiers that should be applied to it.

## DefenceStation

Similar to PowerStation this station will store all the damage and shield points from the different stations. When the ship is damage, this station will calculate where the damage is sent to, how damage is received etc.

## NavigationStation & HelmStation & WeaponStation
These stations store their types. More information pending.