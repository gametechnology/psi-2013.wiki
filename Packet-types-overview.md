Every packet you send across the network has a PacketType. This way we know what kind of information we're dealing with and how to setup the packet and how to unpack it. Below is a list of all the PacketTypes in the game. The data field is the most important one. It tells us what to put in the packet and in what order. It is very important to keep to that order. When we receive a NetworkPacket we can ask for it's that and that way we know how to unpack it. 

To see how to create and receive a NetworkPacket, please look at the [network tutorial.](https://github.com/gametechnology/psi-2013/wiki/Tutorial:-how-to-setup-client-networking)

# Client to Server
Packet typez| Info | Data | Team
----|------|----|------|----
CLIENT_JOIN | True| Sent when client tries to join the server. | string - playerName| not determined


# Server to Client

Packet type| Reliable | Info | Data | Team
----|------|----|------|----
SERVER_DISCONNECTED_MEMBER | True| Sent to all clients that a member has disconnected| string - playerName| not determined