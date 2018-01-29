This continues from [this page](https://github.com/ThePix/quest/wiki/CombatLib-Part-07:-Basic-Magic), and assumes you have installed the libraries in your game, have some basic equipment, three goblins and some simple spells in your game.

In this part we will create some spells that have a continuing effect.


## Simple Status Effect Spells

When a status effect spell is cast, an attribute called "status" is set on the player. What that means in your game depends on how you set up your game world. As an example, let us set up a _Lore_ spell. When it is active, the player can learn more about an object she looks at.

Creating the spell is trivial. On the _Combat_ tab, set the type to be "Lasting spell", and in the `Status when active` to be "Lore". The hard work is modifying the things in the game world to respond to the spell effect. For example, create a cup, and set the description to be a script. Paste this in:
```
if (player.status = "Lore") {
  msg ("This is a ritualistic cup from the Neo-Lendra era, as used in the cannabalistic ceremonies of the Tebna'hah people to drink blood from.")
}
else {
  msg ("It is a fancy cup.")
}
```
For monsters and merchandise, this is built-in. Select one of your goblins, and go to the _Description_ tab. Paste this into the "Lore Description":

> Goblins were created sixteen centuries ago by the dread wizard Bob, and used in his armies to conquer Jaladat. When Bob was finally defeated, the surviving goblins settled in the Duffel valley.

Do the same for the other goblins. Do it for your weapon too, adding something appropriate to that. Now go into the game, and look at the cup, the goblins and your weapon. Now cast the _Lore_ spell and look again.

Note that monsters with a description text will always use that, even if _Lore_ is active.

You can do "True Sight" just the same to reveal the true nature of something behind an illusion. Again, monsters and merchandise have a text field to set.

Another example of a status effect is "Merchant's Tongue", a spell in Deeper, which is set up just the same. When the player is buying and selling, prices are made better for the player if the spell is active.

## Other On-going Spells

For more complicated situations, we can add two scripts to the spell, the first one triggers when the spell is cast, the second when it finishes, so the latter clearly needs to undo all the changes made in the former.

Note that although these spells will not be using the `status` attribute, it might be worth setting anyway as you might want to tell the player what spell is currently active.

### Immunity to Element

A spell can make a player immune to a certain element. This involves adding the name of the element to a special list on the player object called `immunities`.

The first script is then simply:
```
list add (player.immunities, "fire")
player.status = "Immune to fire"
```
And the cancel script:
```
list remove (player.immunities, "fire")
player.status = null
```

### Bonus To...

Similarly we can create a _Stoneskin_ spell that will increase the player's armour. There are five special attributes designed for handing magical bonuses; changing the `strength` attribute, for example, could get messy if the player goes up a level whilst the spell is active. The attributes are:

> player.attackbonus

> player.defencebonus

> player.damagebonus

> player.armourbonus

> player.magicbonus

For our _Stoneskin_ spell, we want to boost the armour, so the first script is:
```
player.armourbonus = player.armourbonus + 2
player.status = "Stoneskin"
```
And the second script:
```
player.armourbonus = player.armourbonus - 2
player.status = null
```

### Talk to Animals

If you use ConvLib.aslx to handle conversations, you have the infrastructure for a _Talk To Animals_ spell built in to some degree. [Override the `PlayerCannotTalkTo` function](http://docs.textadventures.co.uk/quest/overriding.html), and paste in this code:

```
if (GetBoolean(c, "animal")) {
  if (not player.status = "Talk to animals") {
    msg (CapFirst(GetDisplayName(c)) + " is just a dumb animal.")
    return (true)
  }
}
return (false)
```

All it does is check  a couple of things. If the character, `c`, the player is talking to is an animal, and if the "Talk to animals" spell is not in effect, then it gives a message, and returns `true`, telling the conversation system to give up. Otherwise, `false` is returned and the conversation can go ahead.

Now you need a spell which has "Talk to animals" as the status effect.

Finally, you need to flag all the animals (that are set to "Character" on the _Conversation_ tab) to have "animal" set to true on their _Attributes_ tab.


## Shape-changing

So we created a spell to talk to animals; now a spell to transform the player into an animal!

### Lycanthropy

We will create a _Wolfform_ spell. Create the spell in the normal way, and set its type to "Lasting spell". Set the "Status when active" to "Wolf-form". Now tick the "Cannot hold anything when in effect" box.

Now if you go into the game and cast the spell, everything you were wearing or carrying will be dropped (if you set player.money to something, you will also drop your cash). You should also find you cannot pick it up again.

### Special Attack

Great, but not much use. Also, if you attack anything, you will be fighting with your fist. We can change that. Create a new object and put it in a room the player cannot get to (I keep a room called "nowhere" for this sort of thing). Call it "wolf attack", and on the _Combat_ tab set it to be a "Weapon". Give it some decent stats. Now go back to the "Wolfform" spell, and set the special attack to "wolf attack".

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
The first line stops the player talking (assuming you are using ConvLib; otherwise you will need to do some coding yourself to get this to work). The next two lines do the bonus and penalty, and finally a description of the process.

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
if (player.status = "Mouseform") {
  msg ("You scrurry though he hole in the skirting board.")
  player.parent = this.to
}
else {
  msg ("The hole in the skirting board is way too small to go though.")
}
```

## Next...

In the [next part](https://github.com/ThePix/quest/wiki/CombatLib-Part-09:-Instant-Spells), we will look at specialised instant spells.