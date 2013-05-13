A GalaxyMap is a 2D representation of the galaxy.
When the draw method is called, a 2D (mini)map is drawn to the screen.

![preview](http://i.imgur.com/adS7I7S.jpg)

The map contains a std::list&lt;MapSector*&gt; sectors.
MapSectors contain other MapSectors which represents the wormholes between the two.


A GalaxyMap can be created with a [GalaxyMapGenerator](https://github.com/gametechnology/psi-2013/wiki/GalaxyMapGenerator).

## Static Map

To be able to test all the functionalities you can start a game with a map that is always the same in every game. The map looks like this:

```
HomeBlue <--> Empty Sector <--> HomeRed
```

You can start the game with this map in the menu by pressing the button 'Start Test Game'.