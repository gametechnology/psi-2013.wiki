**Position is not a member of entity**<br />
the location of position has changed. You need to use 
transform->position = **&**irr::core::vector3df(0,0,0);

Game shouldn't be accessed via Game::something, but via this->game->something.

**Error on vector3df**<br />
Access through irr::core::vector3df

**Error on map**<br />
make sure to use the right map include. Irrlicht has a map and std has a map. 
Use irr::core::map for irrlicht map and use std::map if you want to use std map so there is no comfusion for the compiler.

**adding IrrlichtNode**<br />
`IrrlichtNode *model = new IrrlichtNode( irr::io::path("../assets/sydney.md2")); `<br />
`addComponent(model);`