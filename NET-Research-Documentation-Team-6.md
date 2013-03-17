# NET Research

## Architecture

In the research of the basic architecture for the PSI project, the following two models have been evaluated.
* Client - Server 
* Peer-to-peer

### Client - Server 

In a client-server architecture all the players, or clients, are connected to a the server. The server is responsible for the major things, managing state and broadcasting this information to the individual clients. Maintaining a single view of the world, and is therefore able to keep everything consistent.
As a result, the server becomes a key bottleneck for both connection speed and computations. The server handles input from all players and connects to the game code to react to player commands. And also has to send and receive multiple independent streams of data, which means that its network connection is similarly pushed.

![Network Diagram](https://docs.google.com/file/d/0B28TrGD0bOpTVTBQYjNJaC1FcEE/edit?usp=sharing)

**No Physical Server**

For our project there wont be an actual physical server. The server will run on a player's machine as a "local server" or a "listen server". The rules still apply in this case, because the client and server are logically decoupled even if running on the same physical system.

**Client - Server (same instance)**

Another option is to collect the responsibilities of client and server in one instance. In this setup all clients would have the server implementation included and would be able to act as a server for other clients. 
The approach will simplify the implementation of networking into the PSI project, because it becomes easier to access code between the client-server setup. The downside is that it becomes less clear which responsibilities is handled by the server and which is handled by the client. The high coupling makes it harder to extend the functionality to a pure client-server model later on.

### Peer-to-Peer

A peer-to-peer game consists of the individual players' computers, connected by network links. Gameplay is handled by having each user's game client communicate directly with the other users' clients. 
Because the server is either non-existent or at least not directly involved with the game play, one user is designated as the game host. They are responsible for handling logistical details such as bringing new players into an ongoing session.
The main advantage of a peer-to-peer system is that it spreads the computational load out among all the players. If there is 8 players, each with a computer, this model is able to leverage the collective computing power of all the players.
The downside,  is that "computation" means "decision making", which means that each client must broadcasts its “decisions” to all the other clients. This can result in consistency errors since each peer has to make sure that it broadcasts its "decisions" and it must base this on the data provided by the other peers. 

## Protocol

TCP (transmission control protocol) and UDP (user datagram protocol) are both built on top of IP. TCP adds lots of features and complexity while UDP behaves a lot like IP underneath it.

TCP is a reliable connection based protocol. A connection is made between two machines and data is sent between the two computers by writing to and reading from a stream of data (like a file). All the data that is sent is guaranteed to arrive at the other side in the same order that it was written. TCP takes care of splitting up the data into packets and sending those across the network.

UDP sends packets directly to a specified IP address and port. The packet will get passed between computers until it arrives at the destination or is lost along the way. The receiving computer just listens to a specific port. When a packet arrives, we can read the address and port of the computer that sent the packet and the size of the packet. UDP is unreliable, in that there is no guarantee all packets will get through and there is no ordering of packets. Also, if you send a packet it will either get there in whole or not at all; you can't receive just a part of a packet.

The problem with using TCP for multiplayer games is that when it detects a packet was lost, it will stop and wait for that data to be resent, even if more recent data arrives. The new data will just get put in a queue and it cannot be accessed until the lost packet is received. This will cause increased latency.

In our game, for the most part, it doesn't matter what happened a second ago, we only care about the most recent data. Every frame we would send the client's input to the server and each frame the server processes the input, updates the simulation and sends the current position of game objects back to the client. Whenever a packet is lost, everything would have to stop and wait for that packet to be resent. Newer packets are all in the queue waiting for the lost packet to be resent and then all these would have to be processed in one frame.

It is possible to use TCP and UDP at the same time, however since both are built on top of IP, packets sent by each protocol will affect each other. TCP tends to induce packet loss in UDP packets.

## Packages

A package is nothing more then a small piece of data having a fixed size. A packet contains information about the sender and receiver. It also holds information about the id of the package and the used protocol for sending it. All that information is held within the header and is stored in a specific way. The body of the header holds all the data that has to be transferred. 

The image below shows a package that was sniffed using Wireshark when I try to open the website Tweakers.net. 

![Package Example](https://docs.google.com/file/d/0B28TrGD0bOpTR2lsMzVsdU5XR2M/edit?usp=sharing)

A package can be constructed in code by using a small buffer of a couple of bytes. The buffer will then be filled by data. The data can be extracted by extracting the byte data from a string for example. The buffer can then be send using code for sending a packet. Buffers can have any size - I think - but a size of 64/128/256 etcetera are most commonly used.

## Synchronization

PSI is designed as a multiplayer game from the ground up. Multiple players will be working together on multiple ships and flying around through 3D space. This means lag can be an issue and we’ll need to take a close look at synchronisation in order to keep things running smoothly on each game client’s end.

Since we’re using a client-server architecture, that means the server will be mastering the state of the game. Nothing actually happens unless the server says it happens.

In a networked game this can cause severe delays, because clients can’t do anything until they receive a new state from the server. Without client-side prediction this can result in very jerky movement for our spaceships. As such our packages need to contain sufficient game state information for clients to be able to simulate ongoing activities (like movement, physics, and collision detection) locally. The player can continue to move the ship through space on the helm station, and the movement will be refactored in the background based on received states from the server by reiterating through the last several local states based on the new server state..

This should result in little perceptible lag, even with dropped packets and high latencies. That being said, not everything can be predicted client-side, so players will still be dealing with potential visible delays in unusual player activities like weapons fire or other ship station usage.
Unreliable Packets

We’re using unreliable packets over UDP as our networking protocol, which means we can’t rely on every packet to arrive to the client, or even for them to arrive sequentially. As a result our packets will need to contain more than just any updated game state values: they’ll need to contain the entire game state (for as far as the client / server requires it).

As for handling synchronization, that will have to be accounted for in both packet design and synchronization code. Packets will need to contain a sequence number, which can then be utilized in the synchronization code to determine whether the packet actually needs to be used. An example of client-side implementation would be something like this (as in the Quake 3 engine) :

if (newState.sequence < lastState.sequence)
{ // do nothing }
else if (newState.sequence > lastState.sequence)
{ // synchronize states by extrapolating movement and other activities from last state }

The result should be a game that can be played over LAN or online with minimal lag and fully synced player clients.

## Libraries

We have looked into a set of different libraries:

### RakNet (http://www.raknet.net/)

Pros: Fully featured. Already has stuff like a lobby system and object replication. It being used by a lot of professional companies (Sony, Unity, Minecraft). Active community.
Cons: Less learning opportunities. Need more time to learn the library, then to actually learn about network programming.

### HawkNL (http://hawksoft.com/hawknl/)

Pros: Low level API, lots of learning opportunities.
Cons: Is quite outdated (last version from 2004)  and written in C, so no OOP. No forums or community support.

### SFML (http://www.sfml-dev.org/)

Pros: Low level API, lots of learning opportunities. The sf::Packet class, which can be used to easily (de)serialize all the info (vectors, string etc) you want to send.
Cons: No reliable UDP packets. Considered slow and buggy sometimes, although the new version (2.0 RC) seems to have fixed a lot of these things.
Enet (http://enet.bespin.org/)

Pros: Low level API, lots of learning opportunities. Provides reliable UDP packets, as well as unreliable.
Cons: Written in C. No community forums.
Boot.ASIO (http://www.boost.org/doc/libs/1_36_0/doc/html/boost_asio.html)

Pros: Very low level API, lots of learning opportunities. Recommended a lot on the internetz.
Cons: Too low level, need to implement a lot ourself. No build-in reliable UDP packets.

## Recommendations

Our recommendations for the networking part of the PSI project is as follows:

### Network-model 

For the PSI project our recommendation is to move forward with the Client - Server model. Even though a physical won’t be available from the beginning of the project, we will create two instances, a server and a client. This is done to make the setup ready for future development and to keep the responsibilities of instances clear.
For the PSI project a player will have to run the server instance to create a game, only after this, will the client instance be able to connect and play.

### Protocol

UDP is the obvious choice of protocol. TCP has some clear disadvantages for a game like the PSI project and would not be suitable. UDP is a more low level protocol, which makes it possible to better model it to our needs. We will implement the reliability and ordering of TCP ourselves for the parts where we need it.

### Packages / Synchronization

As mentioned packages will be ordered before they are handled. This is done to prevent that the ship actually turns toward an enemy before firing a missile, instead of firing the missile and then turning, because the two packages arrived in the wrong order.
Some packages will be special. It is not important that all packages actually reach the server, like accelerating, because there will be many of these packages coming. Some packages, however, are important, for example a missile. If a missile package doesn’t reach the server, we will need to tell this to the client, so another package can be send, as well as telling the client that it arrived.

### Multithreading

There are multiple threads we need to take into consideration:

First there is main networking thread, which will look like this:
{
Receive_handle_network_request();
update ();
draw();
Send_network_message()
}

The Receive_handle_network_request(); method will read requests from a que of requests. 

The que of request will be populated asyncronious, with a thread for each client.

### Library

We found a lot of people who is using Enet as their primary network library. Enet is fairly low-level and therefore very flexible. Also the SFML library have a very nice class called the sf::Packet class, which is easy to use, but also quite flexible. 
For example, if we need to the encrypt our network traffic, this can easily be done by creating our own class, deriving from sf::Packet and write our own encryption (which can be as simple as we want). 

We recommend to use the Enet library to send our packets, because of the reliability. We can then use the sf::Packet class to serialize and (de)serialize our packets.





