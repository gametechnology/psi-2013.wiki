## Design choice
We have choosen for simple messages instead of using the Observer pattern. This is because the messages are only used 2 times in the game.

## Mesaage handling
When components have to send information to each other locally, then we use the message system for this.
Every component has the handleMessage implemented

```
//Header
void handleMessage(unsigned int message, void* data);

//CPP
void Station::handleMessage(unsigned int message, void* data)
{
	if(message == Messages::HEALTH) //requires #include "Messages.h"
		health += *((int*)(data)); 
}
```

In the messages.h you can specify the message types. If you need a new message, add it to the messages enumerations.
```
enum Messages {
	DAMAGE = 0,
	OUT_OF_BOUNDS,
	NEXT_SECTOR,
	HEALTH,
	POWER,
	SHIELD
};
```

If you want to send a message to a entity, composite or component, then you simply call the handleMessage method:
```
    int powerIncrease = 10;
    //Remember to cast to void pointer
    _powerComponent->handleMessage(Messages::POWER, (void*)(&powerIncrease)); 
```