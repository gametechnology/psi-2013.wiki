# Assets The models of the project can be found in the folder psi-2013/assets/Models.

# Implementing models into the project:

We need three things when we are going to add models to the project: a device, a video driver and a scene manager.

These can be retrieved using the Irrlicht engine:

`IrrlichtDevice *device =
		createDevice( video::EDT_SOFTWARE, dimension2d<u32>(640, 480), 16,
			false, false, false, 0);`

`IVideoDriver* driver = device->getVideoDriver();`

`ISceneManager* smgr = device->getSceneManager();`

There are two ways of implementing a model: animated or static. Respectively, they are used like so:

`IAnimatedMesh* mesh = smgr->getMesh("media/sydney.md2");`

`IMesh *meshStatic = smgr -> getMesh( "media/sydney.md2" );`

The mesh then needs a node added to the scene manager. This is done with the following line of code (respectively):

`IAnimatedMeshSceneNode* node = smgr->addAnimatedMeshSceneNode( mesh );`

`IMeshSceneNode* nodeStatic = smgr -> addMeshSceneNode( meshStatic );`

To set the shader, the animation and the texture, do the following (respectively for the different functionality). In this example, no shader is used. 

`node->setMaterialFlag(EMF_LIGHTING, false);`

`node->setMD2Animation(scene::EMAT_STAND);`

`node->setMaterialTexture( 0, driver->getTexture("media/sydney.bmp") );`

In the main rendering loop, don't forget to call the render code of the engine. We must start using the beginScene method and end using the endScene method. In between there, we can draw our sceneManager.

`driver->beginScene(true, true, SColor(255,100,101,140));`

`smgr->drawAll();`

`driver->endScene();`

After the rendering is completed (after we don't use the app anymore, the device should be dropped (to the floor)):

`device->drop();`