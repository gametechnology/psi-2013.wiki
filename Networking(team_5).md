This page contains all the research and documentation of the Team 5's work

## Research

### UDP reliability
Reliability here refers to the ability of packages to arrive, and to arrive in the right order. Packages don’t always take the same route from router to router. That’s why some packages get out of order or even lost. If you look at TCP, it’s very reliable because all the packages arrive, and in the right order because:

* TCP ensures all packages arriving by send and ‘ack’ (short for acknowledgement) whenever a package arrives. When a package doesn’t arrive, the sender knows he has to resend it because of the lack of ack. 
* TCP ensures the packages arrive in right order by adding a sequence integer to the package. This integer tells the receiver the order the packages were sent int. The TCP buffers the packages that arrive before the earlier sent package.
* TCP has flow control, which ensures the packages will not flood the connection. If the connection is flooded it will result in a high latency.
These are the main features that make TCP so reliable. But for computer games these are also the bottle necks. 

To make a UDP that’s somewhat reliable, imitating these methods will be necessary. 
To ensure the right order several methods can be used. 

* You can add a timestamp from sender, comparing the timestamp will also tell you about the latency.
* You can add a sequence integer to the package. A sequence integer is smaller than a timestamp, and there are other methods you can use to measure latency.

### What library should we use and why
There are a lot of C++ library out there that give you network support. There are low level libraries and high level libraries. I think we should go for a low level library that is easy to use. Why a low level library? When we use a low level library we have a lot more control about what is going on and we can learn more about network programming when we use a low level library and latter is very important for us students. There are couple of low level libraries I have taken a look:

1. Boost.Asio
Boost.asio is rated as one of the best C++ libraries but the code is really hard to read and it will take us a lot of time to fully understand this library.
2. ACE
I couldn’t find any good tutorials on ACE and most pages where urging me to buy a book about ace. I read mixed reviews about ACE being good or not.
3. SFML
When searching on google for networking libraries C++ this sfml won’t pop up. But I think it is one of the best libraries for networking because it is fairly low level, the code is easy to read, there are good tutorials about sfml and there is good support for sfml. I also read a lot of positive reviews about sfml.

### How much time will it take to also support internet as well as local connection
LAN P2P
On a local area network the game will not run on a dedicated server, but will run on one computer, the host. One player can create a LAN game and other players can find this game and join it. This is an easy way to create an multiplayer game that can be played over a network. There is no dedicated server needed and there is no matchmaking server needed. 

* When someone creates a LAN game, he will become the host and the game should become visible to other players
* Other players can see the LAN games and join them

Gameplay is handled by having each user's game client communicate directly with the other users' clients. For instance, when one user moves, the game client must send three update messages, one to each of the other users' computers.

What is needed: A game that can communicate with other game clients.

INTERNET P2P
When going from LAN to internet, the above solution does not work anymore. It’s not possible to scan the whole internet to search for available games. So what is needed is at least a matchmaking server. When someone creates a game, info should be send to the matchmaking server, telling it that there is a game available. Other players can then see available games on the matchmaking server and join the games. In this situation the creator of the game still serves as a host and the gameplay is handled the same way as in the above solution (LAN P2P). Extra time will be needed to setup a matchmaking server and additional time to make it work with the game clients.
What is needed: A game that can communicate with other game clients and matchmaking server. The matchmaking server shows which games are available and connects game clients to each other to create a peer-to-peer network.

Estimated extra time: 1.5 times longer than LAN P2P 


INTERNET CLIENT/SERVER
The client/server model needs the same things as the above INTERNET P2P solution, except that it also needs a game server. The game server will host the game instead of the player’s computer. It acts as a messaging hub, this means that each computer will send messages only to the server, instead of all the other player computers. It can also do game logistics so that the server processes and maintains the game. The individual game clients receive the information from the server. The game server can run on the same server as the matchmaking server.
This way requires extra time to setup a matchmaking server, game server and additional time to make it work with the game clients.
What is needed: A game that can communicate with the game server and matchmaking server. The game server hosts the games and handles some game logistics and maintains the game. The matchmaking server shows which games are available and connects game clients to the game on the game server.
Estimated extra time: 2 times longer than LAN P2P 

Sources:
http://msdn.microsoft.com/en-us/library/windows/desktop/bb153250%28v=vs.85%29.aspx
http://msdn.microsoft.com/en-us/library/windows/desktop/bb153244%28v=vs.85%29.aspx
http://gafferongames.com/networking-for-game-programmers/what-every-programmer-needs-to-know-about-game-networking/