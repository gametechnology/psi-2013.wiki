This tutorial covers how to use the game engine for the project Stella Incognita.

We start of by including the engine header file for the game engine.
```
#include "Game.h"
```

In our main function we need to create the engine
```
// Create engine
Game game = Game();
```

Before we can run the game engine, we need to have at least one scene added to the game engine. Add the following command right after the game engine is created:
```
// Create tutorial scene
Game::addScene(new TutorialScene());
```

## Create a scene
TutorialScene is a class that does not exist yet, so lets make it. Create a new Class named TutorialScene. We let this class inherit from the Scene Class. The only thing we do in this scene is adding a test model. The header looks like this:
```
#include "Scene.h"
#include "Entity.h"

#ifndef PlayScene
#define PlayScene

class TestScene : public Scene
{
public:
	TestScene(void);
	~TestScene(void);
	void init();

	Entity* testModel;
};

#endif
```
Our main function now looks like this:
```
#include "Game.h"
#include "TestScene.h"

int main()
{
	// Create engine
	Game game = Game();

	// Create test scene
	Game::addScene(new TestScene());
	
	// Start the main loop
	Game::run();

	return 0;
}
```