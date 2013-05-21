The new game engine works as follows:

At the beginning of the program, an Entity is created. Here the most important Managers are added, thing about the InputManager and the SceneManager. This Entity will update those Managers, and function as the root of the entire game. The current Scene will be added to this Entity as well.

After this Entity is created, all the components (the managers) are added, and those components will call their onAdd function. This should be the function where new objects and components should be added. This is because after it completed the onAdd of every component and entity in the tree, the Engine calls Initialize for the Root Entity, ensuring that every object is added and created before Initialize is called.

The rest of the program is practically the same.

The update loop will call the update of everything, there is one extra thing: the lateUpdate. This update is called after the real update is called, ensuring that every movement and collision is handled before you arrive here and nothing will move from this point on in this tick.