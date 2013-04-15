# Server or client
During startup of the game we have to say whether we are the server or a client.
...... needs more info......

# Sending packages
A class that needs to send information to the server, requires the following header:
```
#include "../NetworkInterface.h"
```

Extend the class with INetworkListener. For example:
```
class MovementComponent : public Entity, public INetworkListener
```

Your class needs a network packet that stores all the information about that class. This packet is then send to the server. 
```
//In header
NetworkPacket myPacket;
```

The following function can be used in your class to send a packet to the server.
```
void Network::GetInstance()->SendPacket(NetworkPacket packet, const bool reliable)
```

This function allows you to send a network packet to the server. When the packet needs to arrive with outmost precision, you want to reliable to true.


Let’s say you are in the cpp of your class. Any information that the class needs to send to the server has to be added to this packet.
```
//inside the init
int gear		= 5;
float acceleration	= 3.6;
Vec3 shipPosition 	= Vec3(3.2, 4.5, 5.8);

//Inside the update
myPacket << gear <<  accelaration; // float and integers can be added right after each other.
myPacket << shipPosition; 	   //Vector 3 has to be added in one single line.

//Send packet to server
SendPacket(myPacket, false);
```

# Listener
The last thing we have to do is tell the server that we are listening to messages of a certain type. 

```
//Init in CPP
network::GetInstance()->AddListener(PacketType::packetType, this)

//For example in the init of your component
network::GetInstance()->AddListener(PacketType::CLIENT_SHIP_MOVEMENT, this)
```

## Packet types
PacketTypes can be created by everyone but have to be strictly documented here. 
https://github.com/gametechnology/psi-2013/wiki/Packet-types-overview
 

# Incomming messages

Add the following function to the class. This function is called when packets are send from the server to the client.

```
//Header
void HandleNetworkMessage(NetworkPacket packet);

//CPP - example
HandleNetworkMessage(NetworkPacket packet)
{
 .......... Need more information
}
```