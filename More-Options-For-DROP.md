## Why?

The Quest “drop” command readily handles unusual objects (drop that vase and it will break), but cannot handle unusual places (drop something when up a tree, and there it is lying on the floor of the top of the tree).


## Two Approaches

Some years ago I wrote an approach to this problem that overrides the existing DROP system. However, it had a number of issues. One is that users of the on-line editor cannot override functions, so it was not usable by them. Another is that it only covered items dropped normally; if an item had a script to run when it was dropped, that system would miss it.

So here is an alternative approach.


## A Turn Script

What we will do is set up a turn script. We only want the turn script active when the player is in this special room, and Quest has the facilities to do that built-in, though it may not be obvious. Just move the turn script into the room (off-line you can drag it, on-line click the _Move_ button, towards he top right). a turn script in a room will only run when the player is in that room.

What we need the turn script to do is to go through each item in the room and move it somewhere else. Tick the "Enabled when the game begins" box, and then paste in this code:
```
  foreach (o, GetDirectChildren(this.parent)) {
    if (not o = player) {
      o.parent = dump
      msg ("You see the " + GetDisplayAlias(o) + " fall through to the ground below.")
    }
  }
```
Turn scripts (and commands) are objects of a sort, so have attributes. The script is an attribute of the turn script, called "script". The word `this` refers to the turn script itself - the thing the script belongs to. `this.parent` is then the room the turn script is in.

So what this does is iterate through all the objects in the room. It checks the object is not the player - we do not want to move that - and if not, it moves the object to a new location, in this case a room called "dump", giving a message. You will, of course, want to modify the destination and text for your on game.