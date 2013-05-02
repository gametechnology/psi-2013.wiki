The InputManager handles keyboard and mouse input. It is implemented into the game engine and you can call it with **game->input** or **getGame()->input**.

Use the functions

- isKeyboardButtonUp(EKEY_CODE key)
- isKeyboardButtonDown(EKEY_CODE key)
- isKeyboardButtonPressed(EKEY_CODE key)
- isKeyboardButtonReleased(EKEY_CODE key)

to get the current status of a keyboard button.
Check [here](http://irrlicht.sourceforge.net/docu/namespaceirr.html#a54da2a0e231901735e3da1b0edf72eb3) for the available keys.

Use the functions

- isMouseButtonUp(MouseButton mouseButton)
- isMouseButtonDown(MouseButton mouseButton)
- isMouseButtonPressed(MouseButton mouseButton)
- isMouseButtonReleased(MouseButton mouseButton)

to get the current status of a mouse button.
The available mouse buttons are LEFT_MB, MIDDLE_MB and RIGHT_MB.

Get the mouse position on the screen with

- getMouseX()
- getMouseY()

and the mouse wheel position with

- getMouseWheel()

**!IMPORTANT!** 
Do not use the **device->setEventReceiver** to set a receiver for GUI elements. Instead, use the **input->setCustomEventReceiver(IEventReceiver* eventReceiver)** function to add your GUI event receiver. Do not forget to call **input->unsetCustomEventReceiver()** when you delete your GUI event receiver.