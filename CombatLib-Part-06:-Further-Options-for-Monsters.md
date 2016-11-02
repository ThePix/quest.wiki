This continues from [this page](https://github.com/ThePix/quest/wiki/CombatLib-Part-05:-Multi-Attack-Monsters), and assumes you have installed the libraries in your game, and you know how to add basic equipment to the game, and have created three goblins, one a shaman with multiple attacks.

In this part we will look at further options for monsters. There are five scripts you can add to a monster (or monster attack), allowing it to react to something.

## 'onanyattack`

We used `onanyattack` for the shaman's stomp attack. This script fires evety time the monster makes an attack.

## 'onsuccessfulattack`

This is similar, but only fires if the attack was successful. Certain undead in Deeper can drain the player's intelligence, and this is tracked with a special attribute called player.magiccurse. The player can hope to find some magic that will remove the curse at a later point.

The script looks like this:
```
msg ("The % has drained your mind!")
player.magiccurse = player.magiccurse + 2
player.magicbonus = player.magicbonus - 2
```

## 'onfailedattack`

In contrast, the 'onfailedattack` will trigger if the monster's attack fails. I have yet to find a use for it, but the opportunity is there!

## 'onweaponhit`

The 'onweaponhit` script fires when the monster is hit by a weapon (or fist). This is used in Deeper by the rust monster, which has this script:
```
  if (player.equipped.canberusted) {
    msg ("Your " + player.equipped.alias + " has been rusted by its contact with the creature.")
    player.equipped.canberusted = false
    player.equipped.rusted = true
    player.equipped.attackbonus = player.equipped.attackbonus - 2
    player.equipped.damagebonus = player.equipped.damagebonus - 2
    player.equipped.damagedicesides = player.equipped.damagedicesides - 2
    player.equipped.alias = player.equipped.alias + " (rusted)"
  }
```
The adhere also has it:
```
  if (not player.equipped = fists) {
    msg ("Your " + player.equipped.alias + " has stuck fast to the creature!")
    player.equipped.parent = this
    player.equipped.inventoryverbs = Split ("Look at;Drop;Equip;Sell", ";")
     player.equipped = fists
     this.alias = "Adherer"
   }
```

## 'ondeath`

The 'ondeath` script fires when the monster dies. This is used by the amoprphous blob to spawn three smaller blobs on death: 
```
  msg ("The blob slumps to the ground, split in to three by your attack, dead at last...")
  msg ("Wait... The bits are starting to twitch. As you watch, each of the three parts rises up...")
  for (i, 1, 3) {
    o = CloneObjectAndMove(amorphous_blob_2, this.parent)
    do (o, "settoattack")
  }
```
And the mushroomman exploding:
```
  if (DoesInherit(player.currectattack, "spell") or DoesInherit(player.currectattack, "scroll")) {
    msg ("The mushroom man's corpse explodes in a haze of spores.")
    msg ("Just as well you were not right next to it.")
  }
  else if (GetBoolean(player.currectattack, "longreach")) {
    msg ("The mushroomman's corpse explodes in a haze of spores.")
    msg (" Just as well you finished it off with a weapon with long reach.")
  }
  else {
    msg ("The mushroomman's corpse explodes in a haze of spores, leaving you coughing and spluttering.")
    game.pov.hitpoints = game.pov.hitpoints - 6
  }
```
The dire hag also has one to revert the room to normal after her death.

## Next...

That is it for monsters. In the [next part](https://github.com/ThePix/quest/wiki/CombatLib-Part-07:-Basic-Magic), we will start to look at magic.