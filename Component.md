A component is an interface that can be updated and can handle message. A component can be added to a composite and an entity.


##Index
**How To Use This Class**
 1. [Function](#function)
 2. [How to](#howto)
 3. [Risks](#risks)
 4. [Responsibilities](#responsibilities)


**Variables**
 1. [parent](#parent)


**Methods**
 1. [init](#init)
 2. [update](#update)
 3. [handleMessage](#handlemessage)


**[Future plans](#futureplans)**



##How To Use This Class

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

##Variables
### _protected_
<a id="parent"></a> 
###Composite* parent
Stores its parent composite. Is not perse required.


##Methods
#### _public_
<a id="init"></a> 
###virtual void init() 
Initializes the Component.

<a id="update"></a> 
###virtual void update() 
Updates the Component.

<a id="handlemessage"></a> 
###virtual void handleMessage(unsigned int message, void* data) 
Handles all messages. An integer can be used to specify the message. The data is used is often an entity.


<a id="futureplans"></a>

##Future plans
The engine core design will not be changed. That means, scene managing, components, composites and entities. It is possible that the command API will be extended with usefull functions to create specific entities. For instance a CreateCamera Function.