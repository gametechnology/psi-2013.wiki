This class is the Game Engine that we use to encapsulate the Irrlicht engine. In order to have a main loop there always has to be an instance of this class.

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


##How to use this class

###Functions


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
 
###Responsibilities{{A4B}}
 
##Variables{{VB3}}
public
###static Device* device{{VB4}}

###static Driver* driver{{VB5}}

###static Message* messages{{VB6}}


##Methods{{MV0}}
 
###calculateLoc(){{MV1}} 
    
####LocVar1{{MV2}}
    
####LocVar2{{MV3}}

###someOtherThing(){{MV4}}

####LocVar3{{MV5}}


###Future plans{{FP0}}
The engine core design will not be changed. That means, scene managing, components, composites and entities. It is possible that the command API will be extended with usefull functions to create specific entities. For instance a CreateCamera Function.