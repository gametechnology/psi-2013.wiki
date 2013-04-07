An entity is an object in the game world that has the base functionalities for movement and rotation.


##Index
**How To Use This Class**
 1. [Function](#function)
 2. [How to](#howto)
 3. [Risks](#risks)
 4. [Responsibilities](#responsibilities)
 5. [Future plans](#futureplans)


**Variables**
 1. [node](#node)
 2. [mass](#mass)
 3. [force](#force)
 4. [position](#position)
 5. [velocity](#velocity)
 6. [accelaration](#accelaration)
 7. [orientation](#orientation)
 8. [angularVelocity](#angularvelocity)
 9. [angularAccelaration](#angularaccelaration)
 10. [anchorPoint](#anchorpoint)
 10. [visible](#visible)


**Methods**
 1. [init](#init)
 2. [update](#update)

**Examples**
 1. [player](#player.h)



##How To Use This Class

<a id="function"></a>
###Function
An entity is an object in the game world that has the base functionalities for movement and rotation.
The position and orientation are automatically integrated based on the acceleration and velocity
It is automatically drawn to the screen when visible.


<a id="howto"></a>
###How to
When you want to add something to your scene, you need to create an Entity. The irrlicht engine works with so called 'nodes'. Nodes are stored in entities and can have differenct functionality. In the example below we create a model Node.
```
// Create model entity
Entity* testModel = new Entity(this);
testModel->createNode("sydney.md2");
```
 
<a id="risks"></a>
###Risks
Forgetting to pass a parent to the Component. 

<a id="responsibilities"></a>
###Responsibilities
Component is one of the core features of the engine. Parenting and inheriting have to be set up properly for it to function.

<a id="futureplans"></a>
###Future plans
The entity class will be extended with usefull functions. At the moment you can create an Entity and specify a path for a model. What we (Team2) want to add is a cleaner API to create specific nodes.

##Variables
### _public_
<a id="node"></a> 
###ISceneNode* node
Stores an Irrlicht Node. This can be a camera, model, light, terrain etc. For more information on types of nodes: [Irrlicht nodes](http://irrlicht.sourceforge.net/docu/classirr_1_1scene_1_1_i_scene_manager.html#details)

<a id="mass"></a> 
###float* mass
Sets an entities mass.

<a id="force"></a> 
###Vector3D* \<float\> force
Sets an entities force. // Constant force?

<a id="position"></a> 
###Vector3D* \<float\> position
Sets an entities position.

<a id="velocity"></a> 
###Vector3D* \<float\> velocity
Sets an entities velocity.

<a id="accelaration"></a> 
###Vector3D* \<float\> accelaration
Sets an entities accelaration. In Euler angles.

<a id="orientation"></a> 
###Vector3D* \<float\> orientation
Sets an entities orientation.

<a id="angularVelocity"></a> 
###Vector3D* \<float\> angularVelocity
Sets an entities angular velocity.


<a id="angularAccelaration"></a> 
###Vector3D* \<float\> angularAccelaration
Sets an entities angular accelaration.

<a id="anchorpoint"></a> 
###Vector3D* \<float\> anchorPoint
Sets an entities angular anchor point. An anchor point is used to create a rotation point for an object. When an entity starts rotating, it will be around this point.

<a id="visible"></a> 
###bool* visible
When set to false, an entity is no longer drawn. The entity is still updated.

##Methods
#### _public_
<a id="update"></a> 
###virtual void update() 
Updates the Component.

<a id="draw"></a> 
###virtual void draw() 
Draws the Entity.
