UML-Team5-Sprint4

De classes die sprint 1,2 en 3 zijn gemaakt door Team 5 in het onderstaande UML diagram:

![UML Diagram Image](http://i944.photobucket.com/albums/ad282/simonkarman/team5_1-2.png~original)

![UML Diagram Image2](http://i944.photobucket.com/albums/ad282/simonkarman/team5_1-1.png~original)

#Classes

__HudComposite__

The _HudComposite_ class holds the reference's to the _HealthBar(s)_ and the _BackButton_.
Along with that this class adds those as components.

__HealthBar__

The _HealthBar_ class generates a progress bar used for Health and Energy. It uses the _draw2DImage_ 
method from the GUI Environment for this. [[Further Reading | HealthBar]]

__BackButton__

The _BackButton_ class generates a button through the GUI Environment class. Along with that there is 
a Event Receiver which listens for a mouse click on the button. [[Further Reading | BackButton]]

__WeaponStation__

The _WeaponStation_ class is a empty shell of where the functionality of the weapon station will be placed in. This class still has to be made.

__HelmStation__

The _HelmStation_ class is a empty shell of where the functionality of the helm station will be placed in. This class still has to be made.

__WeaponCameraMover__

The _WeaponCameraMover_ class has been deleted in the current code base.

__InputManager__

The _InputManager_ class declares all the different keyboard and mouse buttons and uses an event receiver to 
set the booleans of the _isPressed_ of the buttons to true if they are pressed. [[Further Reading | InputManager]]

__Camera__

The _Camera_ class creates a new camera node, and uses the Irrlight Scene Manager to add it to the scene. [[Further Reading | Camera]]

__MainMenuScene__

The _MainMenuScene_ is the first scene the player gets to see when he/she starts the game. First a window is
created with the use of GUI Environment, then buttons are added for the player to join or create a game.
Then labels are added, along with edit boxes. An Event Receiver is used to get the player input. And a method for handling network messages. This class also clears the GUI Environment when a game is started and deactivates the _MainMenuScene_ before adding the _GameScene_.

__MainMenuEventReceiver__

The _MainMenuEventReceiver_ class is used as a custom Event Receiver for handling the Join, Create and Start game button in the _MainMenuScene_, and process their functionality.

#Further Reading

[[Project UML]]

[[Team 1 UML Classes diagram | UML-&-Description-Team1-Sprint4]]

[[Team 2 UML Classes diagram | UML-&-Description-Team2-Sprint4]]

[[Team 3 UML Classes diagram | UML-&-Description-Team3-Sprint4]]

[[Team 4 UML Classes diagram | UML-&-Description-Team4-Sprint4]]

[[Team 6 UML Classes diagram | UML-&-Description-Team6-Sprint4]]