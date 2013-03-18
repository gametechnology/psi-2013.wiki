This page contains all the research and documentation of the Team 5's work

## Documentation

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