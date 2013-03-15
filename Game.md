This class is the Game Engine that we use to encapsulate the Irrlicht engine. In order to have a main loop there always has to be an instance of this class.


##Index
**How To Use This Class**
 1. [Function](#function)
 2. [How to](#howto)
 3. [Risks](#risks)
 4. [Responsibilities](#responsibilities)


**Variables**
 1. [Device](#device)
 2. [Driver](#driver)
 3. [Messages](#messages)
 4. [Scenes](#scenes)


**Methods**
 1. calculateLoc()
 2. someOtherThing()


**Future plans**



##How To Use This Class {{A0B}}

<a id="function"></a>
###Function
This class manages all the scenes and has connection with the Irrlicht engine.

<a id="howto"></a>
###How to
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

<a id="risks"></a>
###Risks
We tracked down if our own engine implementation had any memory leaks. As it turned out, the Irrlicht engine itself contains memory leaks. There are still memory leaks left which we haven't been able to track down.

<a id="responsibilities"></a>
###Responsibilities
The Game engine is resposible for running the main loop and managing the scenes. Team 1, is the only team that is allowed to edit the Game engine. 

<a id="variables"></a> 
##Variables
### public
<a id="device"></a> 
###static Device* device
Stores an Irrlicht Device.

<a id="driver"></a> 
###static Driver* driver
Stores an Irrlicht Driver. This is needed for loading models. 

<a id="messages"></a> 
###static Message* messages
This variable contains all messages that can be used within the game.

### protected
<a id="scenes"></a> 
###static forward_list* \<scenes*\> scenes
Contains all the scenes. It is a forward list because we want to iterate through it.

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