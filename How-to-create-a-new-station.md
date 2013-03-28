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
The cpp file should include the above headers as well as the header to your station. The stationType also needs to be defined in the class constructor.

For the above example this would be:
`this->_stationType = stationType :: New;`

# The Ship files
Lastly, the station has to be added to Ship.h and Ship.cpp by adding the following lines to the header:

`#include "Stations\NewStation.h`

`class NewStation;`

`NewStation *_newStation;`

And the following lines to the cpp:

`this -> _newStation = new NewStation(this);` to the constructor

And in GetStation():

`case STATION_TYPE :: New;`

`return this -> _newStation;`

`break;`

# Example
<pre> Communication.h
#ifndef COMMUNICATION_STATION
#define COMMUNICATION_STATION

#include "Station.h"
#include "..\Ship.h"

class CommunicationStation : public station
{
public:
    CommunicationStation(Ship* ship);
    ~CommunicationStation( );
    void DoCameraShake( );
};

#endif

 CommunicationStation.cpp
#include "Station.h"
#include "CommunicationStation.h"
#include "..\Ship.h"

CommunicationStation :: CommunicationStation(Ship *ship) : Station( ship )
{
    this->_stationType = StationType::Communication;
}

CommunicationStation :: ~CommunicationStation( )
{

{

void CommunicationStation :: DoCameraShake( )
{

}
</pre>
