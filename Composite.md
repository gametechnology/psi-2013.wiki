A composite contains a list of components.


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
A composite contains a list of components.

<a id="howto"></a>
###How to
A Composite is an interface. It will be used as an extension to another class. For instance the Entity class.
```
//Extend Entity with composite
class Entity: public Composite
```
 
<a id="risks"></a>
###Risks
Forgetting to pass a parent to the Composite or adding components to its list. 

<a id="responsibilities"></a>
###Responsibilities
Composite is one of the core features of the engine. Parenting and inheriting have to be set up properly for it to function.

<a id="futureplans"></a>
###Future plans
...No...Oh wait...no....no... 0_0

##Variables
### _protected_
<a id="components"></a> 
###list\<Component*\> components
Stores the composite components. 


##Methods
#### _public_
<a id="update"></a> 
###virtual void update() 
Updates the Component.

<a id="handlemessage"></a> 
###virtual void handleMessage(unsigned int message, void* data) 
Handles all messages. An integer can be used to specify the message. The data is used is often an entity.

<a id="addcomponent"></a> 
###virtual void addComponent() 
Adds a component to the components list.

<a id="removecomponent"></a> 
###virtual void removeComponent() 
Removes a component to the components list.
