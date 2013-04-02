_Information about the location of the models, how to use them and what is supported._

# Where are the models?

Assets The models of the project can be found in the folder psi-2013/assets/Models.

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

# Supported file formats

##Currently supported textures file formats:

    JPEG File Interchange Format (.jpg, r/w)

    Portable Network Graphics (.png, r/w)

    Truevision Targa (.tga, r/w)

    Windows Bitmap (.bmp, r/w)

    Zsoft Paintbrush (.pcx, r/w)

    Portable Pixmaps (.ppm, r/w)

    Adobe Photoshop (.psd, r)

    Quake 2 textures (.wal, r)

    SGI truecolor textures (.rgb, r)

##Currently supported mesh file formats:

__Animated objects:__

    B3D files (.b3d, r, skeleton)

    Microsoft DirectX (.x, r) (binary & text, skeleton)

    Milkshape (.ms3d, r, skeleton)

    Quake 3 models (.md3, r, morph)

    Quake 2 models (.md2, r, morph)

__Static objects:__

    Irrlicht scenes (.irr, r/w)

    Irrlicht static meshes (.irrmesh, r/w)

    3D Studio meshes (.3ds, r)

    Alias Wavefront Maya (.obj, r/w)

    Lightwave Objects (.lwo, r)

    COLLADA 1.4 (.xml, .dae, r/w)

    OGRE meshes (.mesh, r)

    My3DTools 3 (.my3D, r)

    Pulsar LMTools (.lmts, r)

    Quake 3 levels (.bsp, r)

    DeleD (.dmf, r)

    FSRad oct (.oct, r)

    Cartography shop 4 (.csm, r)

    STL 3D files (.stl, r/w)

    PLY 3D files (.ply, r/w)
