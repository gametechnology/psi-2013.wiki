The entire game exists out of several scenes. A scene can be the game loader, the main menu, credits, the game itself etc. For a scene to work we need to add it to the engine.


##Index
**How To Use This Class**
 1. [Function](#function)
 2. [How to](#howto)
 3. [Risks](#risks)
 4. [Responsibilities](#responsibilities)
 5. [Future plans](#futureplans)

**Variables**
 1. [components](#components)


**Methods**
 1. [update](#update)
 2. [handleMessage](#handlemessage)
 3. [addComponent](#addcomponent)
 4. [removeComponent](#removecomponent)



##How To Use This Class

<a id="function"></a>
###Function
A base class for creating a scene. The scene class is not abstract since it is enough for an entire scene to work straight away. Most scenes however want to inherit from this class to add extra functionality.

<a id="howto"></a>
###How to
The following example is a header files that extends the scene class. The only extra functionality from this test scene is that there are 2 loose enities.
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
	Entity* testCamera;

};

#endif
```
 
<a id="risks"></a>
###Risks
Forgetting to add the scene to the game engine will not only do nothing, the scene will also never be initialized. 

<a id="responsibilities"></a>
###Responsibilities
Stores the scenemanager (which contains all nodes). The scene has a state.

<a id="futureplans"></a>
###Future plans
No.

##Variables
### _public_
<a id="state"></a> 
###State state
Holds the current state of the scene. The following states are possible:
```
enum State{
	LOADING,
	PLAYING,
	PAUSED,
	EXITING
};
```

<a id="state"></a> 
###ISceneManager* sceneManager
Every scene has an Irrlicht SceneManager. The scenemanager stores Irrlicht nodes. Click here for more info: [Scene Manager](http://irrlicht.sourceforge.net/docu/classirr_1_1scene_1_1_i_scene_manager.html#details)

