This continues from [this page](https://github.com/ThePix/quest/wiki/CombatLib-Part-11:-Character-Creation), and assumes you have installed the libraries in your game, have some basic equipment, three goblins and some simple spells in your game.

In this part we will look at crafting blade venom and potions.

## Blade Venom

Let us create some blade venom. Create an object as normal, and give it a name. On the _Combat_ tab, select "Blade venom", and then give it a potency, which is the number of hits it will do, say 10. Set the number of doses to 2. You might want to give your goblin shaman some extra hits so you can see this in operation, perhaps 50.

Go in game, and try to use the venom on the shaman. You will need to APPLY or USE it whilst you have a weapon equipped. If you look at the weapon, you should see if it has venom on it, and the venom should last until you hit something with the blade or you put the blade away.

## Recipes

What we created was actually a recipe for a blade venom; the recipe still appears in the player's inventory when she has used all the doses. We can add a BREW verb to allow the player to make more. The exact details should depend on your game, but here is an example.

Let us suppose you have a `black fungus` object in your game. For your venom, go to the _Verbs_ tab, and add a new verb, "brew". Set it to be a script, and paste this in:
```
if (not black fungus.parent = player) {
  msg ("You do not have the ingredients to make venom.")
}
else {
  msg ("You use the black fungus to make 4 doses of venom.")
  this.count = this.count + 4
  destroy ("black fungus")
}
```
The basic approach is to check the player has enough of each ingredient in turn (and also that there is a work bench present if you want). If all is good, then print a message, increase the count (in this case we are making 4 doses) and destroy the ingredients.

## Other Effects

You can have the blade venom do other things, by changing the `effect` script. Go to its _Attributes_ tab, and select "effect" from the bottom box (it will be grey); click "Make editable copy".

You can put in any script you like here. Here is an example that will reduce the target's defence by 2.
```
  game.pov.target.defence = game.pov.target.defence - 2
  msg ("The venom on your blade reduces the " + target.alias + "'s speed, lowering its defence by 2.")
```

## Other Options

You can control what weapons can take venom on the _Combat_ tab. If `canbevenomed` is false, the weapon cannot take venom, and the player will be told why, using the `novenommsg` string attribute, if set.

If `player.haspoisonglands` is true, the player can use the VENOM command to spit on a suitable weapon, and envenom it.

## Potions

You can allow the player to craft potions similarly. We will create a recipe for healing potions. Create an object in the normal way, and give it a name. Nothing to do on the _Combat_ tab this time, go straight to the _Verbs_ tab. Add a new verb, "brew", and paste in this script:
```
if (not black fungus.parent = player) {
  msg ("You do not have the ingredients to make a healing potion.")
}
else {
  msg ("You use the black fungus to make a healing potion.")
  CloneObjectAndMove(healing potion, player)
  destroy ("black fungus")
}
```
You will notice this is almost the same as the `brew` script for the venom, except this one clones a healing potion. In a real game you should give it a unique set of ingredients. You will also need to create a healing potion somewhere that the player cannot get to so that there is a prototype that can be cloned; it must be called "healing potion" (create a healing potion by selecting "Healing potion" on the _Combat_ tab).

Obviously you can do this for any potion; just create a prototype, and reference that in the script.

## Next

In the [next part](https://github.com/ThePix/quest/wiki/CombatLib-Part-13:-Friend-or-Foe%3F) we will look at friends and foes...