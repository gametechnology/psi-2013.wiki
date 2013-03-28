_See [[Station Description]] for more information on how the stations work._

# The Header file
In order to create a new station you should add a header file to the stations directory of the source as [Station name]Station.h. The header file should extent the station class and include Station.h and Ship.h.

`#include "Station.h"`

`#include "..\Ship.h"`

`class NewStation.h : public Station`

It should contain the following public functions:

`HelmStation(Ship* ship)`

`~HelmStation()`

`void DoCameraShake()`

# The cpp file
The cpp file should include the above headers as well as the header to your station. The stationType also needs to be defined in either the constructor or the init.

For the above example this would be:
`this->_stationType = stationType :: New;`

# Defence and Power station
As a last remark you should keep in mind to update the defence and power station for each station added. Both stations hold a dictionary in which they connect their values to the stations and the new stations need to be added to the user interface as well.