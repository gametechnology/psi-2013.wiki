HealthBar is a component which draws the value of the paramater passed from the constructor.
The component is wrongly named, because not only health can be used as parameter, but also energy used.
##How does it work?
Magic. 'nuff said.
```
HealthBar(Composite* parent, vector2df position, int* stat, vector2df size, int barHeight);
```
Here are the constructors. The position is where the bar is drawn (top left corner). The stat is a pointer to the variable you want to display. Such as health or energy. The size sets the size of the pips. The barheight sets how many pips there are in each column. There's an smaller constructor for the lazy.
HealthBar draws the pips in a for loop.
## Using it
```
int a = 100;
healthBar = new HealthBar(this, vector2df(300, 300), &a);
addComponent(healthBar);
```



##TODO
The constructor could use a lot more arguments such as color, size of pips, and floats, maybe use non absolute values (aka percentages). Having vertical and horizontal pips available might also be implemented because I might feel like it.
Hit me up if you need anything new implemented.  -Silvan