A GalaxyMap is a 2D representation of the galaxy.
When the draw method is called, a 2D (mini)map is drawn to the screen.

![preview](http://i.imgur.com/adS7I7S.jpg)

The map contains a std::list&lt;MapSector*&gt; of MapSectors.
MapSectors contain other MapSectors which represents the wormholes between the two.


A GalaxyMap can be created with a [GalaxyMapGenerator](https://github.com/gametechnology/psi-2013/wiki/GalaxyMapGenerator).