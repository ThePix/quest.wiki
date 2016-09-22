_NOTE: If working on-line, you will be unable to use this, as custom libraries cannot be used._

Using this library you can easily implement one or more lifts in your game. Each lift can stop at any number of floors. Of course, you could apply this to any transport system that involves stepping into a location, and pressing a button, then stepping out at the destination.


## Instructions

### Rooms and objects

To implement, create a room that will be the lift, and in it put a number of objects that will be buttons. You will obviously need one button per floor. For each floor, create an exit that goes to the lift room (but not the other way), also create a single exit for the lift room (does not matter where to).

### Exits

For each exit going to the lift, on its attributes tab, add "liftentrance" as a new type (do not do this for the exit in the lift room).

### Buttons

For each button, on the Lift tab, set it to be "Lift Button", assign a floor number and a destination for each (i.e., where the lift will exit to when this button is pressed). There are text fields you can fill in, but they are optional.

### Lift

For the lift room itself, on the Lift tab, set it to be a "Lift". Again, the textfields are optional. You can use ### in these strings and this will be replaced by the destination floor.


## Limitations:

Note that as implemented the player does not have to press a button to call the lift - the lift is automatically at whatever floor the player wants to get on at. You might want to have the lift entrances locked, and require the player to press a button to call the lift, which then unlocks the exit. Have the exit lock when the player goes that way.

Floors must be numbers (so no "ground" and "basement" I am afraid), as the system compares the current floor to the destination floor to decide if it is going up or down. However, you can give floors names as well.

Do not start the player in the lift!
