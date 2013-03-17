A CameraMover is an Component that the camera uses to move along with its CameraSceneNode.


##Index
**How To Use This Class**
 1. [Function](#function)
 2. [How to](#howto)
 3. [Risks](#risks)
 4. [Responsibilities](#responsibilities)
 5. [Future plans](#futureplans)

**Variables**
 1. [oldParentPosition](#oldParentPosition)
 2. [oldParentOrientation](#oldParentOrientation)

**Methods**
 1. [update](#update)
 2. [handleMessage](#handlemessage)


##How To Use This Class

<a id="function"></a>
###Function
The Camera needs this component to move along with the node correctly.

<a id="howto"></a>
###How to
The Camera class automatically uses this component on creation.
 
<a id="risks"></a>
###Risks
No risks for the moment.

<a id="responsibilities"></a>
###Responsibilities
Its responsible for the Camera movement along the CameraSceneNode.


<a id="futureplans"></a>
###Future plans
No.

##Variables
### _private_
<a id="oldParentPosition"></a> 
###vector3df oldParentPosition
Stores the camera parent position to be able to follow the camera his parent as well.

<a id="oldParentOrientation"></a> 
###vector3df oldParentOrientation
Stores the camera parent orientation to be able to follow the rotation of the camera his parent as well.

##Methods
#### _public_

<a id="update"></a> 
###virtual void update() 
Updates the Camera position.

<a id="handlemessage"></a> 
###virtual void handleMessage(unsigned int message, void* data) 
Empty function.