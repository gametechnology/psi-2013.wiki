This page is the main page where the Engine is being described.

## Component Based design
The engine is build with a component based architecture. This design was chosen to provide flexibility. The basic flow of the engine is as follows:

The game class contains the game loop and manages scenes, which can be things like levels and menus. Each scene can contain multiple entities which are drawable objects with a position in the game world. Entities can in turn contain components, for example: a mover component handeling the entity's movement by user input. By having seperate components handle behaviour, in this case the movement, we can easily swap components. For example: we can swap the user input component for an AI component when a player drops while the game is running.

But entities can not only contain components, but scince each entity is a component, entities can contain other entities as well. That way, a player can hold a weapon which can also be picked up as a loose object in the game world.
<br/>
<br/>
![Engine UML diagram](http://aggror.com/images/school/CBE%20UML.png)

##Making chages to the engine
Any changes to the engine needs to be made in the engine solution. Both the Debug and the Release version of the engine should be build.

## Tutorial
* [Setting up the game engine](https://github.com/gametechnology/psi-2013/wiki/Tutorial:-Setting-up-game-engine)
* [Create your own scene](https://github.com/gametechnology/psi-2013/wiki/Tutorial:-Create-your-own-scene)

## Classes
* [Game](https://github.com/gametechnology/psi-2013/wiki/Game)
* [Component](https://github.com/gametechnology/psi-2013/wiki/Component)
* [Composite](https://github.com/gametechnology/psi-2013/wiki/Composite)
* [Entity](https://github.com/gametechnology/psi-2013/wiki/Entity)
* [Scene](https://github.com/gametechnology/psi-2013/wiki/Scene)