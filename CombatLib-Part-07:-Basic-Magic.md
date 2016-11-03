This continues from [this page](https://github.com/ThePix/quest/wiki/CombatLib-Part-06:-Further-Options-for-Monsters), and assumes you have installed the libraries in your game, have some basic equipment and three goblins in your game.

In this part we will create some spells.

In CombatLib spells can only be cast by the player - if you want an enemy to cast spells, you should do it as an attack instead, as discussed earlier.

## Spell Level and Single Use

All spells should have a level attribute. To be able to learn or cast the spell, the player needs an intelligence plus magic bonus equal to or greater than twice the level of the spell. Set the level to zero to allow any player to use it.

For our tutorial game, we will therefore go to the player object, and on the _Attributes_ tab, add a new integer attribute called "intelligence" and set it to 10.

For any spell, you can choose to set it to be single use. When the player casts it, the spell is destroyed and cannot be used again.

Spells the player knows are stored in a location called `spells_known`. The player can see a list of those spells by typing SPELLS.

## Attack Spells

Attack spells are easy. We will create a _Fireball_ spell. Create the object as normal, then on the _Combat_ tab select "Attack Spell" from the list. Assign an element and a level. As with swords and monsters, the element list will include every object in the game. For _Fireball_ we obviously need "Fire". Set the level to 5.

Note that attack spells will affect every creature in the current location except the player; doing damage equal to 1.5 times the spell level, so 6 hit points for this spell. Creatures associated with the opposed element will take four times the normal damage, whilst creatures associated with the element will take zero damage.

You can change the way the damage is calculated by setting the `elementaldamage` attribute of the `game` object. This should be set to 100 times the damage multiplier (so the default is 150).

Go into the game, and get the spell, LEARN it, then CAST it in the room with the goblins.

Create a second spell, and this time call it _Firepuff_. Again give it the element "Fire", but set the level to 2. If you go into the game, you will find it does less damage obviously. You should also find that if you learn the spell and then learn the _Fireball_ spell, the _Firepuff_ will be removed from the list. The system will automatically remove lower level versions of the same spell (for attack spells only).


## Banishing Spells

Banishing spell are very powerful, use with caution!

A banishing spell will immediate remove all creatures iof the given type from the game world (including anything they are carrying). Set the type of creature in the _Target_ field. The type can be any one of these: Beast; Human; Goblinoid; Fey; Demon; Undead; Elemental; Created; Corrupted; Plant (capitalisation is important!).

You must also add a description (for most spells this is optional, not here though). Note this should include a %, the % will be replaced by the name of the creature banished. Using the text processor to add variety is a good idea. Create a banishing spell for "Goblinoids", and give it this text. Try it out on your goblins.

> The % is {random:banished to a fiendish realm:dismissed to hell:sent to a dark dimension}.

## Status Effect Spells

### Simple Status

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
```
And the cancel script:
```
list add (player.immunities, "fire")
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
```
And the second script:
```
player.armourbonus = player.armourbonus - 2
```

### Talk to Animals

If you use ConvLib.aslx to handle conversations, you have the infrastructure for a _Talk To Animals_ spell built in. The _Conversation_ tab has a box to tick if a character is an animal. In the scripts of the spell, you just need to set `player.talktoanimals` to `true` in the first, and back to `false` in the second.

### Shape-changing

Nevermind talking to animals, perhaps the spell transforms the player into an animal!

Give the spell a status, perhaps "Wolfform". The people in the world can use `player.status` to decide if they want to talk or not. Perhaps you could check `player.status` to see if the player can get through certain doors.

When the player takes the form of a wolf, all her things will fall to the ground. To make this happen, tick the "Cannot hold anything during attack". You can also create a special weapon to use when the player attacks in this form; like us suppose we call it "wolfbite". This is done such like a sword, but should be placed somewhere the player will never get to. You can then select "wolfbite" from the Special attack list.

You might want to create scripts to describe the transformation process.

## Instant Spells

Instant spells happen instantly, obvious, like the attack spell and banishing spell. This option allows you to configure any such spell.

### Cancel Spell

On-going spells last until another spell is cast, but you can terminate a spell earlier with the _Cancel_ spell. This is the easiest instant spell, as it has no script!

### Unlock

The player can use this to unlock any exit in the room (so use carefully!). Here is the script:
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
### Mark, Teleport and Returning

This is a set of spells to magically move the player. The _Mark_ spell just saves the current room as the destination for a future teleport.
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