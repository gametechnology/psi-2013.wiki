**Position is not a member of entity**<br />
the location of position has changed. You need to use 
transform->position = **&**irr::core::vector3df(0,0,0);

Game shouldn't be accessed via Game::something, but via this->game->something.

**Error on vector3df**<br />
Access through irr::core::vector3df