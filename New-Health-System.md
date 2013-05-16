# StationStats Component
The StationStats class contains important information belonging to a station.
* Power (Energy)
* Health 
* Shield

The StationStats class is a component. We add the StationStats component to the Station class. That means that every station type has the stationcomponent. To access information from a station, do the following:
```
ship->station->_stationStats->health
ship->station->_stationStats->power
ship->station->_stationStats->shield
```