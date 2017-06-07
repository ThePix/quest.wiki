NOTE: _This is applicable to the off-line editor only, as it is a custom library._

NOTE: _This was inspired by Sora's stackable library, though the coding is pretty different, and it is used a little differently. You can find Sora's library [here](http://textadventures.co.uk/forum/samples/topic/3515/stackable-library)._

This library offers a way to have items stack in the player inventory. If the player picks up 15 potions, you can have it so these are a single entry in the inventory pane; the player clicks on that and then gets to choose which one she wants.

[StackLib](https://github.com/ThePix/quest/blob/master/StackLibrary.aslx)


### Library

See [here](https://github.com/ThePix/quest/wiki/Using-Libraries) for how to add a library to your game.

### Stack Objects

The way the system works is to have objects that represent the stack, as well as the objects that are the members of the stack. The player should have no direct access to the stack objects, so it is best to create a new room with no exits to or from it, and to put the stack objects there.

If we want to have a stack of potions, create an object in the room, "potion stack". Give it an alias; this will be how the stack appears in the inventory pane, with a number appended. In this case "Potions" is good. Now on the _Stackable_ tab, set this to be "The stack itself".

### Other Objects

For each object that can go into that stack, you need to again go to the _Stackable_ tab, and this time set it to be "Member of a stack". You then need to set the stack object for the item (in this case "potion stack").

### Verbs

By default, the stack will display "Look at", "Use" and "Drop", and will handle each of them - as long as the members of the stack can handle "use". To change the displayed verbs, go to the _Object_ tab of the stack object, and add or remove inventory verbs as desired. That is the easy bit.

To get the stack to handle the verb, go to the _Verbs_ tab, and add the verb there. Now you need a script... For our potions, we might want to add a "drink", so we can use that as an example. The library has a function built-in that does most of the work, `DoStackVerb`, and is used like this:

```
DoStackVerb (this, "drink")
```

It takes two parameters. The first in the stack object, and as this script is an attribute of that, we can just use "this" to stand for it. The second parameter is the verb.

When the player selects "drink" for the potion stack, this function will ask which one, then will then run a command for that object, just as if the player had typed DRINK POTION. If the object has a "drink" verb, that will be run, and if you have set it up as a command, it will do that instead, .

### Notes

Cloning stackable objects should produce a clone that also stacks.