This continues from [this page](https://github.com/ThePix/quest/wiki/CombatLib-Part-04:-More-Options-For-Monsters), and assumes you have installed the libraries in your game, and you know how to add basic equipment to the game, and have created two goblins.

In this part we will look at creating monsters with multiple attacks. That could be something like a wolf that can attack with its claws or with it mouth, or it could be a wizard with a number of spells to choose from. In this tutorial, we will create a goblin shaman.

## Goblin Shaman

To start with, make sure all the behaviours are unticked in your existing goblins, then copy-and-paste to create a third, and call it "goblin shaman". On the _Combat_ tab, set him to be "Multi-attack monster" at the top. You will find all his attack stats disappear.

### New Attacks

Each attack for a multi-attack monster is an object that belongs to the monster. We will start by creating a _Frosty Blast_ spell for him. If you right click on him in the left pane, you can select "Add object" from the menu. Give it a name, and in the drop-down box, select the shaman. The new attack should appear under the shaman (if not, drag it onto him in the left pane).

On the _Combat_ tab, set this to be a "Monster attack". All the usual attack stats will appear, and you can fill them in as you see fit. The Element should be set to "Frost" of course, and tick the "Non-weapon attack" box.

We also need to tell the player what the shaman is doing, so go to the _Description_ tab, and in the "Description when attacking box", put in this: "The % casts a <i>Frost Blast</i> at you". Note that this will get more appended to it, so should not end with a full stop (period). The % will get replaced by the creature's name; if we use that, we can easily copy this attack to another creature later.

If you go into the game, this should now work.