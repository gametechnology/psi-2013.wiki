# Ship
Ship has a _shipHealth int
 
Is returned with getShipHealth()
Is set with updateShipHealth(). This counts every stations health. (Called in init() and update())
 
Can probably be removed if it is just the combined health of the stations.

## Station
Station has a _health int and a _totalHealth int
 
Has a getHealth() function but returns always 10.
_health is set in both constructors.
_health is also set in increaseHealth(int health) which increases health but makes sure it doesn’t become higher than _totalHealth
_health is also set in decreaseHealth(int health) which decreases the health but when 0 or lower it calls repairStation with ½ of _totalHealth
These two are randomly called by updateHealth() which is called every update.
_health is also set in repairStation(int health).
 
_totalHealth is set in one of the constructors (to 50).
A pointer to _totalHealth is given to a hud composite in onAdd() and init()

_totalHealth seems to be Max health.

```

void Station::updateHealth()
{
	if(!this->getStationDestroyed())
	{
		this->_tempTimer++;
		if(this->_tempTimer >= 300)
		{
			if(rand()%10 > 5)	increaseHealth(10);
			else		decreaseHealth(10);
			
			this->_tempTimer=0;
		}
	}
}

```

## Inherit Stations
All the station inherit from station, they have a reference of the ship and they can acces to the method getHealth for all the other stations.

## DefenceStation
DefenceStation has a struct DefenceStats which has its own health and armor floats.
It keeps a DefenceStats for every station that subscribes to it.
DefenceStation has a Damage() and a getDamage() but they do not do anything with the health.
Enemy
Enemy has a _health int and a _maxHealth unsigned int
With getters and setters and a receiveDamage() which should work.

## HealthBar
This class just draws “pips” for the int where it points at. So it doesn’t need to be a health bar.