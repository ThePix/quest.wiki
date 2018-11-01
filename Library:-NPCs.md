If you want to create interesting and believable NPCs for your game, there are broadly three things you need to consider:

* Allow the player to converse with them
* Allow the player to get them to do things
* Have them act independently

There are various ways to handle conversations, one being [ConvLib](https://github.com/ThePix/quest/wiki/Library:-Conversations). For the other two, you can use NpcLib, which, as of version 2.0, will allow the player to give NPCs instructions.

The library can be downloaded from here:

[Library](https://raw.githubusercontent.com/ThePix/quest/master/NpcLib.aslx)

Once you have added the library to your game, you will see new tabs will appear for objects. Details on how to make NPCs act independently are on [this page](https://github.com/ThePix/quest/wiki/Library:-Independent-NPCs).


NpcType, MaleNpc and FemaleNpc
---------------------------

Go to the _NPC_ tab of your NPC object. You will see various options for the type. "Group" is for independent NPCs, so discussed on the other page.

MaleNpc and FemaleNpc set up the NPC as a closed, transparent container. That may seem bizarre, but it means that the player gets told what the NPC is carrying, but cannot just take her belongings. It also sets the NPC to be a named male or female.

For example, suppose we want to create an NPC called Mary. Create a new object, and call it "Mary". Go to the _NPC_ tab, and set it to be "Female NPC". Go to the _Object_ tab, and delete "Open" and "Close" from the list of "Display verbs" (two of each!). Now if you go in game, you can tell Mary to pick something up, and when you look at her, you will see she is holding it.

You may not want NPCs to be containers or you might have an NPC that is not named. In that case use the basic "NpcType".

For example, suppose we want to create an NPC called Mysterious Guy. Create a new object, and call it "mysterious guy". On the _Setup_ tab, set him to be "Male character".  Go to the _NPC_ tab, and set it to be "Generic Npc". Now if you go in game, you can tell the mysterious guy to pick something up. You will not see he is holding it, but you can ask him to give it to you to check.

The rest of this tutorial applies to both types of NPCs


Giving Commands
---------------

You now have an NPC that will do what the player asks. The NPC should respond to commands like:

> mary, get ring
>
> tell mary to give the ring to the mysterious guy
>
> tell guy to follow me
>
> tell guy to wait
>
> guy, go north
>
> mary, sit on couch
>
> tell mary to stand up


Okay!
-----

By default, the NPCs will all say "Okay!" when you ask them to do something. We will look at getting them to refuse later, but first we will varying what they say when they agree. Go to the _NPC_ tab, and modify the agreement message. Note that this will go inside quotes when displayed, but should end with either a comma or exclamation mark. You can use the text processor to mix it up a bit, for example:

> {random:Sure!:No problem,:Okay,}


No way!
-------

Sometimes you will want your NPC to say no. To do that, you need to edit the "Check agrreement script" on the _NPC_ tab (and to edit it, you will need to click the first icon above it to create a local copy).

The default is this:

```
this.complies = true
```

That will have the NPC do whatever is asked. To have her refuse every time, you can do this:

```
msg("'No way!' says Mary, turning up her nose.")
this.complies = false
```

Here we set complies to false so Quest knows not to do it, but we also need to provide a message to the player.

The script can access two local variables, "command" and "object", so we can have the NPC do something but not others. This will need to be done as a long `if/else if/else` cascade, and the way to approach it is to add the more specific conditions first, getting more general down the list. You also need to decide what the default will be for the last step.

For example:

```
if (command = "take" and (object = "cake" or object = "gold ring")) {
  this.complies = true
}
else if ((command = "drop" or command = "give") and object = "gold ring") {
  msg("'My precious...' says Mary, holding the tight tightly to her chest.")
  this.complies = false
}
else if (command = "drop") {
  this.complies = true
}
else {
  msg("'No way!' says Mary, turning up her nose.")
  this.complies = false
}
```

So we have four sections. The first is for when Mary is asked to TAKE either the cake or the gold ring, and will make her agree to both. The second is for when Mary is asked to DROP or GIVE the gold ring - she will refuse. However the third says that any other time she is asked to drop, she will comply. Finally, for any other command she will refuse.

You can also make this dependent of the game state. Perhaps Mary will give the gold ring if the curse is lifted, and will do anything if she is friendly.

```
if (command = "take" and (object = "cake" or object = "gold ring")) {
  this.complies = true
}
else if ((command = "drop" or command = "give") and object = "gold ring" and not GetBoolean(Mary, "cursed lifted")) {
  msg("'My precious...' says Mary, holding the tight tightly to her chest.")
  this.complies = false
}
else if (command = "drop") {
  this.complies = true
}
else if (GetBoolean(Mary, "friendly")) {
  this.complies = truee
}
else {
  msg("'No way!' says Mary, turning up her nose.")
  this.complies = false
}
```

This can be used to finely tune an NPC's behavior, but does have the potential to get complicated. Do test thoroughly.

The full list of commands: take, drop, give, go, follow, wait, standup, siton, standon, reclineon

Furniture
---------
The player can ask an NPC to sit, stand or recline on a piece of furniture (and as a bonus, the player can do so too). To get this to work, you will need to flag an object as furniture.

Let us suppose we have an object "settee". On the _Items for NPCs_ tab, set its type to "Furniture". You can now tick boxes to indicate if the player and NPCs can sit on it, lie on it or stand on it. There are also default messages for the player that you can edit.


