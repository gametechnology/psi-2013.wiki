A component is an interface that can be updated and can handle message. A component can be added to a composite and an entity.


##Index
**How To Use This Class**
 1. [Function](#function)
 2. [How to](#howto)
 3. [Risks](#risks)
 4. [Responsibilities](#responsibilities)
 5. [Future plans](#futureplans)

**Variables**
 1. [parent](#parent)


**Methods**
 1. [init](#init)
 2. [update](#update)
 3. [handleMessage](#handlemessage)

**Example**
 1. [CameraMover.h](#cameramover.h)
 2. [CameraMover.cpp](#cameramover.cpp)
 3. [Camera.h](#camera.h)
 4. [Camera.cpp](#camera.cpp)

##How To Use This Class

<a id="function"></a>
###Function
Since our game engine has a component based design, the component class fills in a rather obvious role. The Component can be seen as the top class for the component structure: Component <-- Composite <-- Entity. A component however, can also have a composite as parent.

<a id="howto"></a>
###How to
A component is an interface. It will be used as an extension to another class. For instance the Composite class.
```
//Extend Composite with component
class Composite: public Component
```
 
<a id="risks"></a>
###Risks
Forgetting to pass a parent to the Component. 

<a id="responsibilities"></a>
###Responsibilities
Component is one of the core features of the engine. Parenting and inheriting have to be set up properly for it to function.


<a id="futureplans"></a>
###Future plans
...No...Oh wait...no....no... 0_0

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

##Examples

<a id="cameramover.h"></a>
###CameraMover.h
<pre>
#include "Component.h"
#include "Camera.h"

#ifndef CAMERAMOVER
#define CAMERAMOVER

class CameraMover :	public Component
{
public:
	
	CameraMover(Camera* parent);
	virtual ~CameraMover();
	virtual void update();
	virtual void draw(){};
	virtual void handleMessage(unsigned int message, void* data) {};

private:
	vector3df oldParentPosition;
	vector3df oldParentOrientation;
};

#endif
</pre>
<a id="cameramover.cpp"></a>
###CameraMover.cpp
<pre>
#include "Engine\CameraMover.h"


CameraMover::CameraMover(Camera* parent):Component(parent)
{

}

void CameraMover::update()
{
	Camera* cam = (Camera*)(parent);
	cam->position = cam->node->getPosition();
	cam->orientation = cam->node->getRotation();
	if (cam->parentIsEntity)
	{
		cam->position -= oldParentPosition;
		cam->orientation -= oldParentOrientation;
		cam->position += cam->getEntity()->position;
		cam->orientation += cam->getEntity()->orientation;
	}
}

CameraMover::~CameraMover()
{
}
</pre>
<a id="camera.h"></a>
###Camera.h
<pre>
#include "Entity.h"

#ifndef CAMERA
#define CAMERA

using namespace irr;
using namespace core;

class Camera : public Entity

{

public:
	
	Camera(Composite* parent, vector3df position = vector3df(0, 0, 0), vector3df lookAt = vector3df(0, 0, 100));

	virtual ~Camera();
	irr::scene::ICameraSceneNode* getCameraNode();
	Entity* getEntity();
	bool parentIsEntity;
	
private:
};

#endif
</pre>
<a id="camera.cpp"></a>
###Camera.cpp
<pre>
#include "Engine\Camera.h"
#include "Engine\Game.h"
#include "Engine\CameraMover.h"


Camera::Camera(Composite* parent, vector3df position, vector3df lookAt):Entity(parent)
{
	if (parent != NULL && dynamic_cast<Entity*>(parent) != NULL)
		parentIsEntity = true;
	else parentIsEntity = false; 
	node = Game::getSceneManager()->addCameraSceneNode(NULL, position, lookAt);
	
	addComponent(new CameraMover(this));
}

irr::scene::ICameraSceneNode* Camera::getCameraNode()
{
	return ((irr::scene::ICameraSceneNode*)(node));
}

Entity* Camera::getEntity()
{
	if (parentIsEntity)
		return (Entity*)(parent);
	else return NULL;
}

Camera::~Camera()
{
	Entity::~Entity();
}
</pre>