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


### Peer to peer connection vs. Client-server connection
Pros / cons peer to peer
Pros:
- As a peer joins the network, it adds resources to the existing network, adding more 
members to the system, increases the capacity or resources of the system itself. The 
throughput of the network increases. Such networks also scale better, as increase in 
members increases efficiency
- Very robust as there is no single point of failure. If one peer fails, just that connection 
is lost, the network will go on functioning
- Since the machines are independent of each other, operation and set up is easier and 
cheaper than client-server model machines
- Fast server not needed
- Low bandwidth usage
- Usually no external software needed
Cons: 
- Limited maximum of players
- No central point of connection (no set way to connect to a game)
- Session can dissolve
- No backup of data
- Hard to locate specific files due to no central spot for recources
- Network might be password-dependent
- P2P networks have high bandwidth consumption rates, due to multiple request and 
responses taking place at the same time from different peers
- Lack of security, no checking of authentication takes place. So anyone can send and 
receive data from anybody
Pros / cons serverbased networks
Pros:
- Increased Performance
- Pretty easy to maintain
- Not dependant on passwords / only one
- central control of the network
- recourses and files are easy to back up
- fast access to files
- easy to expand
Cons:
- Costs more than the P2P network
- Needs an administrator

Sources
 
http://books.google.nl/books?id=A9Z69ql3HrsC&pg=PA83&lpg=PA83&dq=pros+cons+%22peer+to+peer%22&source=bl&ots=lcja_iSL6S&sig=ShNxPkRwfIlYxhSBjSomP2o4iXo&hl=nl&sa=X&ei=QdQxUeTPN8TF0QW22YBA&ved=0CHQQ6AEwCA#v=onepage&q=pros%20cons%20%22peer%20to%20peer%22&f=false

http://www.buzzle.com/articles/peer-to-peer-vs-client-server-networks.html

! http://books.google.nl/books?id=piVKVIXcjUC&pg=PA25&lpg=PA25&dq=pros+cons+%22peer+to+peer%22+networking&source=bl&ots=fDwM8VwoF&sig=vkJhaXb9s9lY1aCasUV9zS3uYf0&hl=nl&sa=X&ei=GNUxUdyEEOzZ0QXG1oCADg&ved=0CFMQ6AEwBA#v=onepage&q=pros%20cons%20%22peer%20to%20peer%22%20networking&f=false

http://www.exforsys.com/tutorials/programming-concepts/pros-and-cons-of-client-servercomputing.html

http://www.ehow.com/list_6468992_client-server-architecture-advantages-disadvantages.html

http://www.ianswer4u.com/2011/05/client-server-network-advantages-and.html#axzz2MNVu20YT

http://www.sensible-computer-help.com/computer-network.html

http://viola.usc.edu/Research/alex_SPIEitcom03.pdfhttp://trac.bookofhook.com/bookofhook/trac.cgi/wiki/IntroductionToMultiplayerGameProgramming

http://www.zurich.ibm.com/pdf/sys/adv_messaging/game_MTAP.pdf

http://gafferongames.com/networking-for-game-programmers/what-every-programmer-needs-toknow-about-game-networking/

! http://projekter.aau.dk/projekter/files/32179639/Report.pdf

http://svn.tribler.org/abc/branches/leo/dataset/preferences/johan/johan-01.pdf

! http://ntnu.diva-portal.org/smash/get/diva2:347749/FULLTEXT01


### Gaming Networking Protocols

OpenTTD
All main communication goes via TCP. Everything you build in OpenTTD, or change, is handled internally via a so called DoCommand. Instead of sending diffs of the memory every 10 ms or something to make clients and servers sync, they make use of this DoCommand.
This protocol can also do LAN – Detection, OpenTTD has a function, which can detect LAN-servers. This is done via UDP. At the moment that you select LAN-mode on the server, the server also starts an UDP-listener.
Joining
When a client joins, it first fetches some data from the server (game-info). Then it verifies itself, gives his name and, if needed, passwords. Then it asks for a copy of the current map.
This protocol is very well described in its wikipage, the packet lists are well structured. Nevertheless I belive that for our approach this protocol does not fit well, however we can reuse some ideas, as well as, the joining.

Quake 3 network protocol 
This protocol uses a simple way to query a server. It sends a connectionless (UDP) packet with 4 OOB header bytes (0xff) and the text string getstatus.
All game packets are connectionless (UDP), but there is still a handshaking process which must occur before you are allowed to join the server.

The client sends a challenge request (sometimes you need to send multiple requests before the server will respond).

+------------+----------------+

| Header     | Content        |

+------------+----------------+

| 0xffffffff | getchallenge   |

+------------+----------------+

If the server is able to accept more connections it will reply with.

+------------+------------------------+

| Header     | Content                |

+------------+------------------------+

| 0xffffffff | challengeResponse <ID> |

+------------+------------------------+

Once the client has the <ID> it can send a connect request. However, the CS is huffman compressed in protocol 68 and is NOT clear text as indicated below. Protocol 43 uses the plain text version.

+------------+----------------+

| Header     | Content        |

+------------+----------------+

| 0xffffffff | connect "<CS>" |

+------------+----------------+


<CS> represents a connection string containing the player details, e.g.
\cg_predictItems\1\sex\male\handicap\100\color\3\snaps\40\rate\10000\model\doom/red\name\UnnamaedPlayer\protocol\68\qport\<PORT>\challenge\<ID>
<PORT> represents the local port used to send this packet.

This protocol seems very reliable, considering that it is from a well-known game. It is well structured, using the Huffman compression method to compress the player details.

RakNet
RakNet is a cross-platform C++ and C# game networking engine. It is designed to be a high performance, easy to integrate, and complete solution for games and other applications.
I belive that we could reuse some code of this framework or even learn how they do some procedures, such as the Remote Procedure Calls.
http://www.jenkinssoftware.com/features.html

OGP (OpenGameProtocol)
The Open Game Protocol (OGP) was developed and designed to provide specific real-time information about games running at any given server.
Most effort was made to meet all the needs of a flexible game protocol which is supposed to support every kind of game. Basically this could be achieved because for an analyzer of the obtained information it is not necessarry to have knowledge about a single game.

OGP is characterized by a simple and therefore high reliable design requiring only a minimum of ressources. To meet also economical objectives OGP uses individual constructed queries in binary format to obtain only the desired information. In this way it is possible to request all information provided by a server (e.g. player information, server details) with just one packet.
Especially in the always growing online-game market traffic and performance more and more becomes a serious problem. Higher speed is another positive side effect of small dynamic requests and answers.
To provide the highest possible flexibility the design of OGP allows quickly updates/adaptions towards new conditions while providing full backwards compatibility.

For many administrators distributed denial of service (DDoS) attacks belongs to one of the most dangerous troubles in the current online businesses. Of course this is also handled by OGP to avoid additional exploits in the server environment.
OGP is a datagram based protocol and can be used e.g. over IPv4/UDP or IPv6/UDP. That’s why I think that this protocol can be reused by us, we can download the SDK from the site http://www.open-game-protocol.org/download.php

## Documentation

### The game threads
While playing the game, there are several network threads working in the background. These thread are responsible for communicating the ‘frame’ to ‘frame’ updates. The quotes are there because unlike a frame, which is a new one 60 times a second, these network updates are sent 30 times a second maximum. To achieve oversight, we decided to have three separate threads running at the same time, all having a different purpose.


![Protocol Diagram](https://www.dropbox.com/s/1ikyifb6kj6cx8l/Network%20Design%20Document_html_m3f20f081.jpg)

There’s the main update thread, Thread A. Thread A constantly sends updates to the server containing variables such as positions, directions, power at the stations, and other variables that need to be updated every often. The server receives the packages, reads them, and sends them out to all other clients. When a package arrives out of order or doesn’t arrive at all, it will be ignored in favor of the latest one. The server sends every latest update package it gets to all clients. We considered having the server collect all the latest updates and send out the collections to all clients. That would reduce the amount of packages sent. However, that would force the server to wait until all packages are collected before he sends out an update to the clients.
The secondary thread, Thread B, handles events such as start game, end game, shooting objects. The secondary thread’s packages will all be checked for arrival, by putting all sent packages in an array, and removing them when it’s confirmed the package has arrived. After a while the client resends an array containing the package ID’s of the sent but not confirmed packages. The server checks that array versus an array of received packages.

![protocol 2](https://www.dropbox.com/s/ut7z1hi0rqkep5t/Network%20Design%20Document_html_m124a1209.jpg)


The remaining packages which are confirmed to have never arrived at the client will be resent again.
The initial Thread B packages contain not only ID numbers, but also timestamps. These timestamps are used to measure the latency (lag).


Class Diagram: ![classDiagram](https://www.dropbox.com/s/ntbhtn755fbq405/Class%20Diagram.png)