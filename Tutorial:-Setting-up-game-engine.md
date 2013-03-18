## Irrlicht.dll
We must ensure that we have the irrlicht.dll in our system32 folder.

## Create the engine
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

Just after loading the game.h we add the following line:
```
#include "TutorialScene.h";
```

## Create a scene
TutorialScene is a class that does not exist yet, so lets make it. Create a new Class named TutorialScene. We let this class inherit from the Scene Class. The only thing we do in this scene is adding a test model. The header looks like this:
```
#include "Scene.h"
#include "Entity.h"

#ifndef TutorialScene
#define TutorialScene

class TutorialScene: public Scene
{
public:
	TutorialScene(void);
	~TutorialScene(void);
	void init();

	Entity* testModel;
        camera* testCamera;
};
#endif
```

## Create an entity
The test entity we have declared in the header file needs an actual model and a camera to be able to show something the engine. Creating the entity always happens in the init function later on, but never in the scene constructor. We load the model inside the init() function. We create an entity and specify a path of the model that we want to load.
```
// Create a test model
Entity* testModel = new Entity();
testModel->createNode("sydney.md2");
addComponent(entity);
```

Now that we have loaded a model, we also need to create a camera. The camera needs to be positioned backwards a little to be able to see the entire model

```
// Create camera entity
Entity* testCamera= new Entity(this);
testCamera->node =  sceneManager->addCameraSceneNode(0, vector3df(0,4,-40), vector3df(0,4,0));
testCamera->position = vector3df(0,4,-40);
addComponent(testCamera);
```

##Summary of the main function
Now that the Tutotial Scene is created we can go back to the main.cpp. Our main() function now looks like this:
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