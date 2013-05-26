_The classes made by team 3 during the first three sprints are collected in the following UML diagram._

![UML Diagram Image]
(http://i1273.photobucket.com/albums/y409/MattiGroot/CompleteUMLscheme3_zps948e3038.png)

#Classes

__Game__

This is the class where the main _GameLoop_ resides. This class creates a new _InputManager_,
_Device_, _Driver_ and _GuiEnvironment_. This class get's added to the _SceneManager_.
In the _GameLoop_ are two debug statements (K & V). One for showing the scene hierarchy and
the other for switching draw sequence.

__Composite__

This is the base class for the shared variables and functions of the _Component_ and _Entity_ class.
There is no extra functionality for this class. [[Further Reading | Composite]]

__Component__

Encapsulates the working functionality that can be applied to an _Entity_. [[Further Reading | Component]], [[Component vs Entity | Difference Component and Entity]]

__Entity__

An object in the game that can have components and always has a transform component, thus it 
has a location and orientation in the game world. [[Further Reading | Entity]], [[Component vs Entity | Difference Component and Entity]]

__Scene__

The _Scene_ holds all the entities, and via the _SceneManager_ it can draw and update all of their
functionality. [[Further Reading | Scene]]

__SceneManager__

The _SceneManager_ hold all the scenes and activates/updates/draws the current _Scene_. It can also
delete the current _Scene_, deleting all its objects.

__Transform__

Extends _Component_ and is used for movement in a 3D environment.

#Further Reading

[[Project UML]]

[[Team 1 UML Classes diagram | UML-&-Description-Team1-Sprint4]]

[[Team 2 UML Classes diagram | UML-&-Description-Team2-Sprint4]]

[[Team 4 UML Classes diagram | UML-&-Description-Team4-Sprint4]]

[[Team 5 UML Classes diagram | UML-&-Description-Team5-Sprint4]]

[[Team 6 UML Classes diagram | UML-&-Description-Team6-Sprint4]]

[[Game Engine]]