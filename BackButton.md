The BackButton is the button that the user can click to go back to the 2D Shipmap when he/she is using one of the stations.
##How does it work?

```
BackButton(irr::core::rect< s32 > position, IGUIEnvironment* env);
```
Here is the constructor. The position is where and the size of the button. The env is a pointer to the game IGUIEnvironment.
Also there is a method whose verifies if the button was clicked or the Escape key was pressed
```
bool isButtonPressed(); 
```


## Using it
```
backButton = new BackButton(rect<s32>(10,240,110,240 + 32), guiEnviroment);

```
To use this button to go back to the stations is necessary that the method isButtonPressed() be used in the loop, in some update function for instance.


##TODO
The clicking verification is being made by the irrlicht insted of use the inputManager, is necessary fix some code.


- Diego