The network interface will be placed in a singleton and can be accessed from everywhere. This allows every class to send and receive messages to/from the server.

## Sending messages to the server
To send messages to the server, you need to create a `NetworkPacket`, specifying the packet type and its content. To enable us to simple create packets we use the `sf::Packet` class from the SFML library. This class enables us to simply put all standard datatypes into our `sf::Packet`. Then we create a object of `NetworkPacket`, put in our packet type and our sf::Packet, and send it through our network interface to the server. For a full overview of all packet types: https://github.com/gametechnology/psi-2013/wiki/Network-Protocol.

For example, if we want to let the server know we want to join the server, we send the following packet.

```c
string playerName = “bas”;
sf::Packet packet;
packet << playerName;
NetworkPacket networkPacket(CLIENT_JOIN, packet);
Network::GetInstance()->SendPacket(networkPacket);
```

Because we use UDP, there is a chance our packet will not reach the server. Therefor we can say to our network interface we want it to be a reliable packet. This way we will be sure the packet will be received by the server. For our `CLIENT_JOIN` packet we want to use a reliable packet, because we only send this packet one time. But for example game updates, which are send multiple times per second, we don’t need reliable packets. Else this would cause lag.

## Receive messages to the server
As a client, to receive messages from the server we use the listener pattern (also called the observer pattern, as explained here: http://en.wikipedia.org/wiki/Observer_pattern). If, for example, you want your station to listen to messages from the server, you have to implement the `INetworkListener` interface into your class. This interface forces you to implement the `HandleMessage(NetworkPacket packet)` method. Then you need to say to the network interface you’re class wants to listen to network messages. An example:

```
public DefenseStation : public INetworkListener
{
	public:
	DefenseStation();
	~DefenseStation();
	void HandleMessage(NetworkPacket packet); // implement the interface method
}
```

```
DefenseStation::DefenseStation()
{ 	// add our class as a listener of the network interface
	Network::GetInstance()->AddListener(this);
}
```

Now if our client receives a message from the server, it will send that message to all its listeners. Therefor, in your `DefenseStation`, when you receive that message (in the `HandleMessage()` method), you check the packet type of the message and do something with its content.

```
DefenseStation::HandleMessage(NetworkPacket packet)
{
	switch(packet.type)
	{
		case SERVER_GAMESTATE:
			// do things with it
	}
}
```