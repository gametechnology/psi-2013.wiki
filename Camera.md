A Camera is an Entity that holds the camera and has the same abilities as normal Entity.


##Index
**How To Use This Class**
 1. [Function](#function)
 2. [How to](#howto)
 3. [Risks](#risks)
 4. [Responsibilities](#responsibilities)
 5. [Future plans](#futureplans)

**Variables**
 1. [parentIsEntity](#parentIsEntity)


**Methods**
 1. [getCameraNode](#getCameraNode)
 2. [getEntity](#getEntity)

##How To Use This Class

<a id="function"></a>
###Function
Since our game needs a camera, this object can do the job. It has an velocity and acceleration like any Entity.

<a id="howto"></a>
###How to
Just add it to the scene and it works.
```
// Create camera entity
Camera* camera = new Camera(this, vector3df(0,4,-4), vector3df(0,4,0));
camera->velocity.Z -= 0.001;
addComponent(camera);
```
 
<a id="risks"></a>
###Risks
Adding more than one Camera to the scene will probably disable the first one.

<a id="responsibilities"></a>
###Responsibilities
Camera has the responsibility about the camera which is very important in the most games.


<a id="futureplans"></a>
###Future plans
Not yet.

##Variables
### _public_
<a id="parentIsEntity"></a> 
###bool parentIsEntity
Stores if the parent is an Entity and if so the camera will move along with it.


##Methods
#### _public_
<a id="getCameraNode"></a> 
###ICameraSceneNode* getCameraNode()
Returns the node as a ICameraSceneNode from Irrlicht.

<a id="getEntity"></a> 
###Entity* getEntity()
Returns the parent as Entity as along as the parent is an actual Entity.