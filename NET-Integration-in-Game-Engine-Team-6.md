# NET Integration in Game Engine 

This document will include our initial research on how to integrate the network solution into the early versions of the Game Engine, as well as a plan on how to proceed with the NET Implementation into the Game Engine.
The goal is to have an overview on how the chosen network solution, architecture, protocol etc. fits into the Game Engine context.

Note: We will use the NET Research Item, together with the first version of the Game Engine, as basics for the document.

## Network and the Game Engine 

The main purpose of the game engine is to handle the space world, where our game takes place. Which means that it will handle a lot of game related calls, such as updating positions, react to user input and rendering the 3D world. 
The game engine will have a close relationship with the server. The server will handle packages from the client by connecting to the game engine. 

Consider the following interaction Diagram for starting a new game.

[Interaction Diagram](https://docs.google.com/file/d/0B28TrGD0bOpTU1B2cHVsOHhFOGs/edit?usp=sharing)

A player starts a game and by doing so, starts the local “Game Engine”
The local “Game Engine” uses the client code to connect to the server
After verifying the connection, the server will set up the engine by calling the Game Engine
The Game Engine starts the game and returns to the server, which will send data to all clients and return the message to en “local” Game Engine to do the rendering
The player will now see the rendering of the screen

The interaction diagram above, gives a simple overview of how the client server architecture is set up using the Game Engine.

### Packages

The interaction diagram above shows how one package (the package “start game”) will be sent from the physical players intput to the server, which will use the Game Engine to handle the package. 

There are many different packages, sent from player to the server, which will be handled in different ways on the server side. Most of these will use the Game Engine in one way or the other. 

The interaction with different packages will introduce changes to the diagram, especially considering reliable and unreliable packages send in between eachother. For more on this see documentation on the network. The interaction does however give a good starting point for implementing the network into the game engine.

## Plan

To implement the our network solution into the Game Engine we will make the following steps:

### 1. Client side/Server side Game Engine 
The first step is very simple. We need the Game Engine to be included both ont the server side and on the client side. 
Definition of done: Making sure the testing scene works in both instances.

### 2. Client side code
The second step is to work with the client side. Using our proof of concept as the starting point we will implement the client side network code, to use the Game Engine. When starting a game instance, the client will attempt to connect to the server.
Definition of done: When a player starts a game, he will receive a success/failed message from the server.

### 3. Server side code
When we have a successful connection with the server, we want the server to react to the connection of a client. 
Definition of done: Return message from the server. 

### 4. Extend client
When we have a successful connection with the server, we want to make the client react by switching to a “receiving instructions” state. We will send packages to the server and make the server send instructions to our client Game Engine.
Definition of done: Based on success/fail message from the server, the client will switch state and be ready to receive instructions. Set up a simple test by making the server send a package to the client after connection is successful. 

### 5. Extend server
Instead of sending a test package back to the client, when a game is started, we want to send meningfull data. When a player starts a game (connects to the server) the server will start the simulation and return this data to the client.
Definition of done: The server will send data to the client on how simulate the test scene.

### 6. Client side code
After receiving data from the server, the client will work with the Game Engine to make game simulation with the data received from the server 
Definition of done: An irrlicht test scene is shown using the data from the server.

### 7. Handle exceptions
If the client disconnects/times out, the simulation will pause/end.
Definition of done: When the server stops the rendering will pause, while trying to reconnect, we need to handle what happens if the reconnection fail after some time.