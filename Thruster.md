# Thruster

The thruster is an [[entity]] that adds forces to the ship object. Depending on the thruster's position relative to the ship and the direction the ship is pointing in, the ship's angular and linear acceleration will be increased or decreased. The thrusters are added to an array in the ship class, and a reference to an array of the thrusters is passed on to the ShipMover.

## Adding a thruster
This is how you add a thruster.
```
thrusters[0] = new Thruster(vector3df(0,0, -4), vector3df(0,0, -4), &inertiaMatrix);
```
The first argument is the position relative to the ship, the second is the direction of the force.

# ShipMover
The shipmover is the [[component]] that moves the ship according to the forces gained from the thrusters. This  component also handles the input for the thrusters.

##Activating a thruster
```update
if(eventReceiver.IsKeyDown(KEY_KEY_W)){
	ShipMover::linearAcceleration += thrusters[0]->linearForce;
	ShipMover::angularAcceleration += (thrusters[0]->angularAccelaration * 0.0001);
}
if(eventReceiver.IsKeyDown(KEY_KEY_A)){
	ShipMover::linearAcceleration += thrusters[1]->linearForce;
	ShipMover::angularAcceleration += (thrusters[1]->angularAccelaration * 0.0001);
}
if(eventReceiver.IsKeyDown(KEY_KEY_D)){
	ShipMover::linearAcceleration += thrusters[2]->linearForce;
	ShipMover::angularAcceleration += (thrusters[2]->angularAccelaration * 0.0001);
}
```
##How does it work?
The ShipMover is well documented, you can always check the class for reference. 
It gets the input, checks what (local)forces needs to be added (through the thrusters), and transforms the local forces to world forces by using the ships own rotation.
##Future
The ShipMover doesn't work yet. The input forces can't get added from the thrusters, and I'm not sure the rotation function works.