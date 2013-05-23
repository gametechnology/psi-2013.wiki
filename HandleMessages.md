When components have to send information to each other locally, then we use the message system for this.
Every component has the handleMessage implemented

```
//Header
void handleMessage(unsigned int message, void* data);

//CPP
void Station::handleMessage(unsigned int message, void* data)
{
    switch(message == Message::Health)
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
