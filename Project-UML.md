The UML Diagram of the total project:

#The Game and Network Diagram
![Project UML](http://i944.photobucket.com/albums/ad282/simonkarman/CompleteUMLschemeon16may-2.png~original)

#The Engine Diagram
![Engine UML](http://i944.photobucket.com/albums/ad282/simonkarman/EngineUMLSchemeon16may.png~original)

#The Game and Network classes

__MainMenuScene__

This class extends _Scene_ and represents the game's main menu. It makes use of GUI elements (buttons, etc) and updates the number of players connected to the game. It makes use of _MainMenuEventReceiver_

__MainMenuEventReceiver__

This class extends _IEventReceiver_ and is used for events that happen on the main menu such as creating a lobby, player's joining, starting and quitting the game.

__GameScene__

This class extends _Scene_ and represents the gameplay scene. When created it'll add required game components(ie: Ship, Camera, etc) and will create a _GalaxyMap_. It contains a _GalaxyMap_ and a _Ship_.

__GalaxyMap__

The _GalaxyMap_ class initiates a map generator and stores a generated map and its sectors. It uses _MapGenerator_. [[Further Reading | GalaxyMap]]

__MapGenerator__

The _MapGenerator_ class extends _Entity_. This class is responsible for generating the game world and its different sectors, including but not limited to home sectors, solar systems and nebulas. It uses _MapSector_. [[Further Reading | GalaxyMapGenerator]]

__MapSector__

The _MapSector_ class extends _Entity_. It is one of the many individual sectors the game world is composed of. It stores a small collection of data and handles the drawing of its appearance.

__Ship__

The _Ship_ class extends _Entity_. _Ship_ holds all the stations and handles their initialisation and update loops. It is also the object of the team that is hurled through the cold vacuum of space. It contains a _ShipMover_ and has the stations _DefenceStation_, _HelmStation_, _WeaponStation_, _PowerStation_ and _NavigatorStation_.

__ShipMover__

The _ShipMover_ class extends _BasicMoverComponent_. It allows a _Ship_ to move in the 3D game world using several algorithms.

__BasicMoverComponent__

A _BasicMoverComponent_ can be extended for specific move components. It holds several variables and an update function, as well as a function to network packets.

__Station__

The _Station_ class is the base class for all of the game's stations; the unique stations extend this class for their specific implementations. This class also has the enumeration _StationType_. If one wishes to add a new unique station it should thus be extended from this class. [[Further Reading | Station Description]]

__StationType__

This enumeration is used to identify the stations. It is also used in maps to store specific station information.

__HelmStation*__

The _HelmStation_ class extends _Station_. Handles moving the _Ship_ through the 3D environment.

__NavigationStation__

The _DefenceStation_ class extends _Station_. Not yet further implemented.

__WeaponStation*__

The _DefenceStation_ class extends _Station_. Handles firing the weapons and has a _WeaponCameraMover_.

__WeaponCameraMover*__

Moves the camera for the _WeaponStation_ based on input, for which it uses _InputManager_.

__DefenceStation__

The _DefenceStation_ class extends _Station_. It holds a map which stores _DefenceStats_ based on _StationType_ and has a _SubcribeStation_ function to add stations to this map. 

__PowerStation__

The _PowerStation_ class extends _Station_. It holds a map which stores _PowerStats_ based on _StationType_, has an user interface and various functions for drawing the UI and handling the power allocation algorithms.

__PowerStationData__

The _PowerStationData_ class accompanies the _PowerStation_ class and stores the data that other stations should be able to retrieve. It also holds the struct _PowerUsage_.

__PowerUsage__

This struct is used to store the current power of a station; it is stored in a map for each _StationType_ in the _PowerStationData_ class.

__PowerStationEventReceiver*__

Handles the events of the _PowerStation_.

__HudComposite__

This class extends _Entity_ and is HUD added to all stations. It has a _HealthBar_ and a _BackButton_.

__HealthBar__

Extends _Component_. It's a health bar. [[Further Reading | HealthBar]], [[Health System | Current Health System]]

__BackButton__

It's a button, that goes back when you press it. [[Further Reading | BackButton]]

_*_ _Can't find code in latest build._


#The Engine classes

__Game__

This is the class where the main _GameLoop_ resides. This class creates a new _InputManager_,
_Device_, _Driver_ and _GuiEnvironment_. This class get's added to the _SceneManager_.
In the _GameLoop_ are two debug statements (K & V). One for showing the scene hierarchy and
the other for switching draw sequence. [[Further Reading | Game]]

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

#Further reading

[[Team 1 UML Classes diagram | UML-&-Description-Team1-Sprint4]]

[[Team 2 UML Classes diagram | UML-&-Description-Team2-Sprint4]]

[[Team 3 UML Classes diagram | UML-&-Description-Team3-Sprint4]]

[[Team 4 UML Classes diagram | UML-&-Description-Team4-Sprint4]]

[[Team 5 UML Classes diagram | UML-&-Description-Team5-Sprint4]]

[[Team 6 UML Classes diagram | UML-&-Description-Team6-Sprint4]]