The network interface will be placed in a singleton and can be accessed from everywhere. This allows every class to send and receive messages to/from the server.

## Creating a packet
To send a message/packet across the network, we first need to know which packet type we want to send. For a full overview of all the packet types, take a look at the [Network Protocol page](https://github.com/gametechnology/psi-2013/wiki/Network-Protocol).

To build our packet, we need to create a `NetworkPacket`, specifying the packet type and its content. To enable us to simple create packets we use the `sf::Packet` class from the SFML library. This class enables us to simply put all standard datatypes into our `sf::Packet`. Then we create a object of `NetworkPacket`, put in our packet type and our sf::Packet.

For example, if we are the Engine station and we change the engine power, we want to let the server know about this. We can do this with the `CLIENT_ENGINE_CHANGE` packet type. From the network protocol we can see that this packet requires four uint8's.

```
uint8 helmPower = 15;
uint8 weaponPower = 2;
uint8 defensePower = 145;
uint8 navigationPower = 47;

sf::Packet packet;
packet << helmPower << weaponPower << defensePower << navigationPower;
NetworkPacket networkPacket(CLIENT_ENGINE_CHANGE, packet);
```

It is important that the order you put the data into the `sf::Packet` is exactly the same as specified in the [Network Protocol page](https://github.com/gametechnology/psi-2013/wiki/Network-Protocol).

## Sending messages to the server

To send our previous created packet to the server, we simply send our `NetworkPacket` to the network interface.

```
Network::GetInstance()->SendPacket(networkPacket, false);
```

Because we use UDP, there is a chance our packet will not reach the server. Therefor we can say to our network interface we want it to be a reliable packet. This way we will be sure the packet will be received by the server. For our `CLIENT_JOIN` packet we want to use a reliable packet, because we only send this packet one time. But for example game updates, which are send multiple times per second, we don’t need reliable packets. Else this would cause lag.

To send an reliable packet, we set the last parameter of our send packet to false:
```
Network::GetInstance()->SendPacket(networkPacket, true);
```

## Receive messages to the server
As a client, to receive messages from the server we use the listener pattern (also called the observer pattern, as explained here: http://en.wikipedia.org/wiki/Observer_pattern). If, for example, you want your station to listen to messages from the server, you have to implement the `INetworkListener` interface into your class. This interface forces you to implement the `HandleNetworkMessage(NetworkPacket packet)` method. Then you need to say to the network interface you’re class wants to listen to network messages. An example:

```
public DefenseStation : public INetworkListener
{
	public:
	DefenseStation();
	~DefenseStation();
	void HandleNetworkMessage(NetworkPacket packet); // implement the interface method
}
```

```
DefenseStation::DefenseStation()
{ 	// add our class as a listener of the network interface
	Network::GetInstance()->AddListener(this);
}
```

Now if our client receives a message from the server, it will send that message to all its listeners. Therefor, in your `DefenseStation`, when you receive that message (in the `HandleNetworkMessage()` method), you check the packet type of the message and do something with its content.

```
DefenseStation::HandleNetworkMessage(NetworkPacket packet)
{
	switch(packet.type)
	{
		case SERVER_GAMESTATE:
			// do things with it
	}
}
```