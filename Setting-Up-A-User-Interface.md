# Introduction:
To set up a user interface, the UserInterface example of the Irrlight engine can be used.
In this document will be a description of some of these functions which are needed for such a user interface, and after that examples and possibilities are described for the Power Station user interface.

# Event Listener Base Class:
The most important property of the Power Stations would be the Event Receiver, this handles all keyboard or mouse input and handles accordingly. This event receiver would be best if it is going to be custom build. Also a base class might be the best way for this. This because through the use of a switch case every possible GUI functionality could be implemented. For example: 
The Power Station has a scrollbar, if the scrollbar is altered, this switch case could handle that. Also the Repair Station also has a scrollbar, but this scrollbar has a different ID Number. These ID numbers could be pre-defined, and thus every GUI element in the whole game has its own ID number which can be handled by the switch case in the event listener from the base class.  The setup for the event listener base class will be described in a different document.

# Things needed to set up a user interface:
In all the example programs provided by Irrlight a driver choice is implemented. So for the sake of simplicity this is added in this document. All the steps for setting up the UI are pointed out below:
1.	Let the user choose a driver.
2.	Create a device which contains the chosen driver and default resolution.
3.	Store pointers to the video driver and GUI environment.
4.	Create the event receiver object from custom made class.
5.	Set the event receiver of the device object to our custom event receiver.
6.	Set up game loop.
7.	Call upon the beginScene() method of the driver object.
8.	*If GUI environment objects were added drawAll should be called here*.
9.	Call upon the endScene() method of the driver object.
10.	Finally after the game loop the device should be dropped.
These are the rough points which should be taken into account when developing the user interface with the use of the Irrlight engine, which is highly recommended. On the next page a pseudo code example will be shown of these points.

# Things needed to set up a user interface (code example):
1. Let the user choose a drivertype.
'video::E_DRIVER_TYPE driverType=driverChoiceConsole();
	if (driverType==video::EDT_COUNT)
		return 1; '

2. Create a device
'IrrlichtDevice * device = createDevice(driverType, core::dimension2d<u32>(640, 480));

	if (device == 0)
		return 1; '

3. Store pointers to the driver and GUI environment
'video::IVideoDriver* driver = device->getVideoDriver();
IGUIEnvironment* env = device->getGUIEnvironment(); '

4. Create event receiver object 
'MyEventReceiver receiver(structure); * '

For handling events, you probably need a reference to the device and other stuff.
Structure is added to represent this.

5. SetEventReceiver of the device
'device->setEventReceiver(&receiver); '

6-10. Set up main game loop
' while(device->run() && driver)
	if (device->isWindowActive())
	{
		driver->beginScene(true, true, SColor(0,200,200,200));

		env->drawAll();
	
		driver->endScene();
	}

	// End of program
	device->drop();
'
	return 0;




