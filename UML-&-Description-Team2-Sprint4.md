_The classes made by team 2 during the first three sprints are collected in the following UML diagram._

![UML Diagram Image]
(http://i1273.photobucket.com/albums/y409/MattiGroot/CompleteUMLscheme2_zps661fdf6f.png)

#Classes

__MapGenerator__

The _MapGenerator_ class extends _Entity_. This class is responsible for generating the game world and its different sectors, including but not limited to home sectors, solar systems and nebulas. [[Further Reading | GalaxyMapGenerator]]

__MapSector__

The _MapSector_ class extends _Entity_.  It is one of the many individual sectors the game world is composed of. It stores a small collection of data and handles the drawing of its appearance.

__GalaxyMap__

The _GalaxyMap_ class initiates a map generator and stores a generated map and its sectors. [[Further Reading | GalaxyMap]]

__BasicMoverComponent__

A _BasicMoverComponent_ can be extended for specific move components. It holds several variables and an update function, as well as a function to network packets.

__ShipMover__

The _ShipMover_ class extends _BasicMoverComponent_. It allows a _Ship_ to move in the 3D game world using several algorithms.

#Further Reading

[[Project UML]]

[[Team 1 UML Classes diagram | UML-&-Description-Team1-Sprint4]]

[[Team 3 UML Classes diagram | UML-&-Description-Team3-Sprint4]]

[[Team 4 UML Classes diagram | UML-&-Description-Team4-Sprint4]]

[[Team 5 UML Classes diagram | UML-&-Description-Team5-Sprint4]]

[[Team 6 UML Classes diagram | UML-&-Description-Team6-Sprint4]]