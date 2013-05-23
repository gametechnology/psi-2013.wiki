# Components for Health, Power and Shield
Stations or enemies can have components that contain and manage health, power or shild.
* Power (Energy)
* Health 
* Shield

So for instance the following components are added to the every station
```
ship->station->_HealthComponent->health
ship->station->_PowerComponent->power
ship->station->_ShieldComponent->shield
```

All 3 components have easy to use methods for increasing and decreasing its variable.
```
//increase
void HealthComponent::increaseHealth(int health)
{
	(this->health + health) > maxHealth ? this->health = maxHealth : this->health + health;
}

//decrease
void HealthComponent::decreaseHealth(int health)
{
	(this->health - health) < 0 ? this->health = 0 : this->health - health;
}
```