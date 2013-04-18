# Server or client
During startup of the game we have to say whether we are the server or a client.

Include the network interface header.
```
#include "NetworkInterface.h"
```

Before the game engine is running, we specify if we are the server or the client. 

If you are the client:
```
Network::GetInstance()->InitializeClient("192.168.128.12"); // replace with servers IP address
```

If you are the Server:
```
Network::GetInstance()->InitializeServer(16); //max players
```


# Sending packages
A class that needs to send information to the server, requires the following header:
```
#include "NetworkInterface.h"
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
Network::GetInstance()->SendPacket(myPacket, false);
```

## Packet types
PacketTypes can be created by everyone but have to be strictly documented here. 
https://github.com/gametechnology/psi-2013/wiki/Packet-types-overview
 

# Incoming messages

We can receive messages in every class by listening to the Network interface. Therefor we have to implement the INetworkListener interface.

Extend the class with INetworkListener. For example:
```
class ConnectionMenu : public INetworkListener
```

Adding this interface forces us to add the following function to our class. This function is called when packets are received through the network.

```
void HandleNetworkMessage(NetworkPacket packet);
```

We will not automatically receive all network messages. We have to tell the Network interface to which [PacketTypes](https://github.com/gametechnology/psi-2013/wiki/Packet-types-overview) we want to receive.

```
Network::GetInstance()->AddListener(PacketType::CLIENT_JOIN, this);
```

We now receive CLIENT_JOIN packets. Now, in our `HandleNetworkMessage` we can unpack the packet and use it in our class.

```
void ConnectionMenu::HandleNetworkMessage(NetworkPacket packet)
{
    if(packet.GetType() == PacketType::CLIENT_JOIN)
    {
         string playerName;
         packet >> playerName;
    }
}
```