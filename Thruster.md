# Thruster

The thruster is an [[entity]] that adds forces to the ship object. Depending on the thruster's position relative to the ship and the direction the ship is pointing in, the ship's angular and linear acceleration will be increased or decreased. The thrusters are added to an array in the ship class, and a reference to an array of the thrusters is passed on to the ShipMover.

## Adding a thruster
This is how you add a thruster.
```
thrusters[0] = new Thruster(this, vector3df(0,0, -4), vector3df(0,0, -4), &inertiaMatrix);
```
The first argument is the parent. The second is the position relative to the ship, the second is the direction of the force, and the last is the inertia matrix. 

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

##Future
The ShipMover still needs it's own axis, because the linear and angular forces calculated by the Thruster are local. And the ship properties are as far as I know local.