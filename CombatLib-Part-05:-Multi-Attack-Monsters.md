This continues from [this page](https://github.com/ThePix/quest/wiki/CombatLib-Part-04:-More-Options-For-Monsters), and assumes you have installed the libraries in your game, and you know how to add basic equipment to the game, and have created two goblins.

In this part we will look at creating monsters with multiple attacks. That could be something like a wolf that can attack with its claws or with it mouth, or it could be a wizard with a number of spells to choose from. In this tutorial, we will create a goblin shaman.

## Goblin Shaman

To start with, make sure all the behaviours are unticked in your existing goblins, then copy-and-paste to create a third, and call it "goblin shaman". On the _Combat_ tab, set him to be "Multi-attack monster" at the top. You will find all his attack stats disappear.

### Simple Attacks

Each attack for a multi-attack monster is an object that belongs to the monster. We will start by creating a _Frosty Blast_ spell for him. If you right click on him in the left pane, you can select "Add object" from the menu. Give it a name, and in the drop-down box, select the shaman. The new attack should appear under the shaman (if not, drag it onto him in the left pane).

On the _Combat_ tab, set this to be a "Monster attack". All the usual attack stats will appear, and you can fill them in as you see fit. The Element should be set to "Frost" of course, and tick the "Non-weapon attack" box.

We also need to tell the player what the shaman is doing, so go to the _Description_ tab, and in the "Description when attacking box", put in this: "The % casts a <i>Frost Blast</i> at you". Note that this will get more appended to it, so should not end with a full stop (period). The % will get replaced by the creature's name; if we use that, we can easily copy this attack to another creature later.

If you go into the game, this should now work. He will only be doing one attack, but you can add others just the same way. Add a dagger attack, and see what happens.

### Reducing Attributes

This is going to get more complicated, but there is scope to do a lot of different things here. We will start with a _Weaken_ spell. Create the new attack just as before. For the attack description, do this: "The % casts <i>Deathly weakness</i> at you; you will do 5  less damage.with every weapon attack."

To get this to work, we need to change the way the attack works. Go to the _Attributes_ tab, and in the lower box look for "attackplayer" (it will be in grey). Click "Make editable copy", and then replace the code with this:
```
msg ("The shaman casts <i>Weaken</i> at you; you will do 5  less damage with every weapon attack.")
player.damagebonus = player.damagebonus - 5
this.parent.resetattribute = "damagebonus"
this.parent.resetbonus = 5
destroy(this.name)
```
What this does is to reduce the player's damage bonus by 5, which is easy enough. The next two lines set attributes on the shaman (who is the parent of the attack). When the shaman dies, the system will check for these attributes, and use them to reset the value of the given player attribute. The upshot is that when the spell is cast, the player loses 5 from his `damagebonus`, but when the shaman is killed, she will get that back again.

Note that you can only do this once for any monster; do it twice and the reset values will get overwritten, and the player will only get back the effect of the second spell when the monster dies.

The last line of the script, then, destroys the attack itself, to ensure it only gets used once.

If you want to test this, when in game click on the "Debugger" button, and check the value of the `player.damagebonus` attribute before you meet the shaman, after he casts the spell, and after he is dead (you will need to click on another object and come back to the player to get values to update).


