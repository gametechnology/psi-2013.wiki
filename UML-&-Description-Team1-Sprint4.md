_The classes made by team 1 during the first three sprints are collected in the following UML diagram._
![UML Diagram Image](http://i260.photobucket.com/albums/ii1/shadowgandor/stations_uml_version2_zpsf1895a6f.png)

#Classes

__Station__

The _Station_ class is the base class for all of the game's stations; the unique stations extend this class for their specific implementations. This class also has the enumeration _StationType_. If one wishes to add a new unique station it should thus be extended from this class. [[Further Reading | Station Description]]

__StationType__

This enumeration is used to identify the stations. It is also used in maps to store specific station information.

__HelmStation__

The _HelmStation_ class extends _Station_. It is currently unimplemented in this diagram.

__NavigationStation__

The _NavigationStation_ class extends _Station_. It is currently unimplemented in this diagram.

__WeaponStation__

The _WeaponStation_ class extends _Station_. It is currently unimplemented in this diagram.

__DefenceStation__

The _DefenceStation_ class extends _Station_. It holds a map which stores _DefenceStats_ based on _StationType_ and has a _SubcribeStation_ function to add stations to this map. It is currently not further implemented in this UML diagram.

__PowerStation__

The _PowerStation_ class extends _Station_. It holds a map which stores _PowerStats_ based on _StationType_, has an user interface and various functions for drawing the UI and handling the power allocation algorithms.

__PowerStationData__

The _PowerStationData_ class accompanies the _PowerStation_ class and stores the data that other stations should be able to retrieve. It also holds the struct _PowerUsage_.

__PowerUsage__

This struct is used to store the current power of a station; it is stored in a map for each _StationType_ in the _PowerStationData_ class.

__Ship__

The _Ship_ class extends _Entity_. The _Ship_ holds all the stations and handles initialisation and update loops. It is also the object of the team that is hurled through the cold vacuum of space.

#Further reading

[[Project UML]]

[[Team 2 UML Classes diagram | UML-&-Description-Team2-Sprint4]]

[[Team 3 UML Classes diagram | UML-&-Description-Team3-Sprint4]]

[[Team 4 UML Classes diagram | UML-&-Description-Team4-Sprint4]]

[[Team 5 UML Classes diagram | UML-&-Description-Team5-Sprint4]]

[[Team 6 UML Classes diagram | UML-&-Description-Team6-Sprint4]]

[[New Station | How to create a new station]]