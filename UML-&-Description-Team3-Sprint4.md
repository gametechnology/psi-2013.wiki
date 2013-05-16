UML-Team3-Sprint4

De classes die sprint 1,2 en 3 zijn gemaakt door Team 3 in het onderstaande UML diagram:

![UML Diagram Image]
(http://i1273.photobucket.com/albums/y409/MattiGroot/CompleteUMLscheme3_zps948e3038.png)

#Classes

__Game__
This is the class where the main GameLoop resides. This class creates a new InputManager,
Device, Driver and GuiEnvironment. This class get's added to the SceneManager.
In the Game loop are two debug statements (K & V). One for showing the scene hierarchy and
the other for switching draw sequence.

__Composite__
This is the base class for the shared variables and functions of the Component and Entity class.
There is no extra functionality for this class.

__Component__
Encapsulates the working functionality that can be applied to an entity.

__Entity__
An object in the game that can have components and always has a transform component, thus it 
has a location and orientation in the game world.

__Scene__
The scene holds all the entity's, and via the Scene Manager it can draw and update all of their
functionality.

__SceneManager__
The Scene Manager hold all the scene's and activates/updates/draws the current scene. It can also
delete the current scene, deleting all it's objects.