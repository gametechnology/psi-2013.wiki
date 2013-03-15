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
...No...Oh wait...no....no... 0_0