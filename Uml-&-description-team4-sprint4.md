_The classes made by team 4 are collected in the following UML diagram._
![uml_diagram](http://i944.photobucket.com/albums/ad282/simonkarman/Enemies.png~original)

#Classes
__Entity__

The _Entity_ class is the base class for all game objects. It has functions for drawing, updating, adding and removing components and entities, handling messages.

__Enemy__

The _Enemy_ class is the base class for all enemies that are (to be) implemented in the game. It has a wide range of variables and functions for different statistics and algorithms, including but not limited to health and damage, movement physics and AI, collision detection, line of sight, targets, and much more. [[Template | Enemy Template]]

__EnemyAsteroid__

This class extends the _Enemy_ class and is an enemy with specific variables and appearance. Because Asteroids are mindless it has basic AI. [[Further Reading | Enemy Asteroid]]

__EnemyDrone__

This class extends the _Enemy_ class and is an enemy with specific variables and appearance. It has a more advanced AI than an asteroid and has the chase and wander steering behaviours. It also contains a _StateSwitchDrone_ which handles switching between the different AI states. [[Further Reading | Enemy Drone]]

__EnemyFighter__

This class extends the _Enemy_ class and is an enemy with specific variables and appearance. It has more advanced AI than an asteroid and can set targets and fire a _Laser_ at them. It also uses _StateSwitchFighter_ which handles switching between the different AI states. [[Further Reading | Enemy Fighter]]

__Laser__

A _Laser_ is a weapon that can be fired and will inflict damage on collision. It has a limited lifespan.

__ObjectPool__

Holds a pool of objects that can be re-used.

__StateSwitch__

A base class for switching different AI states. Holds the new, current and old state and different functions for setting, handling and updating the states. (removed for the new stateswitch interface called IStateSwitch)

__IStateSwitch__

An interface for both the _StateSwitchDrone_ and _StatesSitchFighter_. _(for the new uml diagram look in the docs map of the developer branch)_

__StateSwitchFighter__

Implements _IStateSwitch_ and is created specifically for _EnemyFighter_. It allows for different AI states to be set for a fighter.

__StateSwitchDrone__

Implements _IStateSwitch_ and is created specifically for _EnemyDrone_. It allows for different AI states to be set for a drone enemy.

#Further Reading

[[Project UML]]

[[Team 1 UML Classes diagram | UML-&-Description-Team1-Sprint4]]

[[Team 2 UML Classes diagram | UML-&-Description-Team2-Sprint4]]

[[Team 3 UML Classes diagram | UML-&-Description-Team3-Sprint4]]

[[Team 5 UML Classes diagram | UML-&-Description-Team5-Sprint4]]

[[Team 6 UML Classes diagram | UML-&-Description-Team6-Sprint4]]