HealthBar is a component which draws the value of the paramater passed from the constructor.
The component is wrongly named, because not only health can be used as parameter, but also energy used.

## Using it
```
int a = 100;
healthBar = new HealthBar(this, vector2df(300, 300), &a);
addComponent(healthBar);
```

##How does it work?
Magic. 'nuff said.
No, when you create a HealthBar you give it not only a position, but also a pointer to the int whose value you want to draw.
HealthBar draws the pips in a for loop. 

##Impediments
Right now it's not complete. The constructor could use a lot more arguments such as color, size of pips, and floats, maybe use non absolute values.
Hit me up if you need anything new implemented.  -Silvan