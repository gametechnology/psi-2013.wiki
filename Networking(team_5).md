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


