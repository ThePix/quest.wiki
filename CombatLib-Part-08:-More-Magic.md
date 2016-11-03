This continues from [this page](https://github.com/ThePix/quest/wiki/CombatLib-Part-07:-Basic-Magic), and assumes you have installed the libraries in your game, have some basic equipment, three goblins and some simple spells in your game.

In this part we will create some more advanced spells.

## Shape-changing

Last time we created a spell to talk to animals; now a spell to transform the player into an animal!

### Lycanthropy

We will create a _Wolfform_ spell. Create the spell in the normal way, and set its type to "Lasting spell". Set the "Status when active" to "Wolf-form". Now tick the "Cannot hold anything when in effect" box.

Now if you go into the game and cast the spell, everything you were wearing or carrying will be dropped (if you set player.money to something, you will also drop your cash). You should also find you cannot pick it up again.

### Special Attack

Great, but not much use. Also, if you attack anything, you will be fighting with your fist. We can change that. Create a new object and put it in a room the player cannot get to (I keep a room called "nowhere" for this sort of thing). Call is "wolf attack", and on the _Combat_ tab set it to be a "Weapon". Give it some decent stats. Now go back to the "Wolfform" spell, and set the special attack to "wolf attack".

Now if you go into the game, when the spell is active your will have a ferocious attack against those goblins.

### More Changes

But we can do more. As a wolf you should be harder to hit, but unable to cast spells. You should not be able to talk, either. Give the spell this "spell effect" script:
```
player.gagstring = "You cannot talk - you are a wolf!"
player.defencebonus = player.defencebonus + 3
player.magicbonus = player.magicbonus - 10
msg ("You feel like your body is being turned inside out...")
```
And for the cancel effect this:
```
player.gagstring = null
player.defencebonus = player.defencebonus - 3
player.magicbonus = player.magicbonus + 10
msg ("You feel like your body is being turned inside out...")
```
The first line stops the player talking - but assumes you are using ConvLib (otherwise you wll need to do some coding yourself to get this to work). The next two lines do he bonus and penalty, and finally a description of the process.

### Time Limited

We have a problem. Chances are that the player will be unable to cast any spells now while in wolf-form, which means she will be unable to terminate this spell. The simple solution, then, is to have it terminate after a number of turns. Set it to stop after 7 turns in the "Lasts for (turns)" box.

### Also...

If you have a door, you could set this script to run, preventing the player getting through in wolf-form:
```
if (player.status = "Wolf-form") {
  msg ("You try to open the door, but your paws cannot hold the handle.")
}
else {
  player.parent = this.to
}
```
Or perhaps an exit the player needs to be in animal form to get through?
```
if (player.status = "Mouse-form") {
  msg ("You scrurry though he hole in the skirting board.")
  player.parent = this.to
}
else {
  msg ("The hole in the skirting board is way too small to go though.")
}
```


***


## Instant Spells

Instant spells happen instantly, obvious, like the attack spell and banishing spell. This option allows you to configure any such spell.

### Cancel Spell

On-going spells last until another spell is cast, but you can terminate a spell earlier with the _Cancel_ spell. This is the easiest instant spell, as it has no script! Just create an object, and set it to be an "Instant spell", ad you are done.

### Unlock

The player can use this to unlock any exit in the room (so use carefully!). Create the object, set it to be an "Instant spell". For the _Spell effect_, click on "Make editable copy", then paste in is the script:
```
flag = False
foreach (ex, ScopeExits ()) {
  if (GetBoolean (ex, "locked") and (Instr(ex.name, "guard") = 0)) {
    ex.locked = False
    flag = True
    msg ("...The door " + ex.alias + " magically unlocks!")
  }
}
if (not flag) {
  msg ("...There were no doors locked")
}
``` 
Actually, it does not unlock all doors. Those that are guarded will still be locked, as the player needs to kill the guards to get through. It will also not affect exits that are not currently visible.


### Mark, Teleport and Returning

This is a set of spells to magically move the player. The are all created as before, but with different scripts pasted in.

The _Mark_ spell just saves the current room as the destination for a future teleport.
```
player.teleportdestination = player.parent
```
The _Teleport_ spell moves the player instantly to he marked location:
```
if (not HasObject(player, "teleportdestination")) {
  msg ("You need to cast <i>Mark</i> to set a destination for <i>Teleport</i>.")
}
else if (player.parent = player.teleportdestination) {
  Print ("You feel as though you are being turned inside out, suddenly you are... in the same place.")
}
else {
  Print ("You feel as though you are being turned inside out, suddenly you are elsewhere...")
  player.parent = player.teleportdestination)
}
```
While _Returning_ takes the player to a specific location.
```
player.parent = temple_courtyard
```

### Others...

You can have instant spells do anything you like, but you may need to think about whether it will break the game. A healing spell, for example, should be single use, otherwise the player can just keep casting it to stay in full health.