To use the mapGenerator you create a new MapGenerator instance

```
MapGenerator mapGen;
```

After this you need to initialize the generator with the appropriate variables e.g.

```
mapGen.init(<Amount of sectors>, <Minimum amount of connections>, <Maximum amount of connections>);
```

Now you have correctly created the generator which in turn can now create a new [GalaxyMap](https://github.com/gametechnology/psi-2013/wiki/GalaxyMap).

```
GalaxyMap* map = mapGen.createNewMap(<Width of the map in px>, <Height of the map in px>, 
<The radius of each sector as drawn on the map>);
```

You can now add the GalaxyMap to the screen by doing this:

```
Game::getCurrentScene()->addComponent(map);
```

## Balancing

To make the map more balanced you can call the following function and give a std::vector&lt;float&gt; of 4 long to balance the MapSectors

```
std::vector<float> chances;
chances.push_back(25);
chances.push_back(25);
chances.push_back(25);
chances.push_back(25);
```

```
mapGen.setBalanceChances(chances);
```

## Static Map

To be able to test all the functionalities you can start a game with a map that is always the same in every game. The map looks like this:

```
HomeBlue <--> Empty Sector <--> HomeRed
```

You can start the game in the menu by pressing the button 'Start Test Game'.