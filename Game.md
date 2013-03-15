This class is the Game Engine that we use to encapsulate the Irrlicht engine. In order to have a main loop there always has to be an instance of this class.

* "Future plans":#future_plans
...



##Index
**How To Use This Class {{A0B}}**
 1. Function{{A1B}}
 2. How to{{A2B}}
 3. Risks{{A3B}}
 4. Responsibilities{{A4B}}


**Variables{{VB3}}**
 1. Var1{{VB4}}
 2. Var2{{VB5}}
 3. Var3{{VB6}}


**Methods{{MV0}}**
 1. calculateLoc(){{MV1}} 
    1.LocVar1{{MV2}}
    2.LocVar2{{MV3}}
 2. someOtherThing(){{MV4}}
    1. LocVar3{{MV5}}

**Future plans{{FP0}}**



##How To Use This Class {{A0B}}

###Function{{A1B}}
This class manages all the scenes and has connection with the Irrlicht engine.

###How to{{A2B}}
// Include library
It is important that there is only one instance of the game engine. The game Engine contains the main loop, the scenes and therefor all entities. In order to run the engine, we have to create an engine Object. We also have to create a scene and add it to the Game engine.

```
 // Create engine
Game game = Game();

// Create test scene
Game::addScene(new TestScene());
	
// Start the main loop
Game::run();
```

###Risks{{A3B}}
We tracked down if our own engine implementation had any memory leaks. As it turned out, the Irrlicht engine itself contains memory leaks. There are still memory leaks left which we haven't been able to track down.

###Responsibilities{{A4B}}
The Game engine is resposible for running the main loop and managing the scenes. Team 1, is the only team that is allowed to edit the Game engine. 
 
##Variables{{VB3}}
### public
###static Device* device{{VB4}}
Stores an Irrlicht Device.

###static Driver* driver{{VB5}}
Stores an Irrlicht Driver. This is needed for loading models. 

###static Message* messages{{VB6}}
This variable contains all messages that can be used within the game.

### protected
###static Device* device{{VB4}}

##Methods{{MV0}}
### public
###Game(){{MV1}} 
Constructor

###~Game(){{MV1}} 
Destructor

###void run(){{MV1}} 
This function starts the main loop.

###static Scene* getCurrentScene(){{MV1}} 
Retrieves the latest scene that has been added.

###static ISceneManager* getSceneManager(){{MV1}} 
Gets the scene manager from the current scene.  

###static void addScene(Scene* defaultScene){{MV1}} 
Adds a new scene to the forward list. 

###static void removeScene(){{MV1}} 
Remove scene, removes the current scene from the scene manager.


###Future
The engine core design will not be changed. That means, scene managing, components, composites and entities. It is possible that the command API will be extended with usefull functions to create specific entities. For instance a CreateCamera Function.
h3. <a name="future_plans"></a>When compiling gems...