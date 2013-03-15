## Index
This class is the Game Engine that we use to encapsulate the Irrlicht engine. In order to have a main loop there always has to be an instance of this class.
## How to
// Include library

In order to run the engine, we have to create one and also add a scene to it.

```
 // Create engine
Game game = Game();

// Create test scene
Game::addScene(new TestScene());
	
// Start the main loop
Game::run();
```
 
## Risks
## Responsibilities
## Variables
## Methods
## Future plans