This continues from [this page](https://github.com/ThePix/quest/wiki/CombatLib-Part-11:-Character-Creation), and assumes you have installed the libraries in your game, have some basic equipment, three goblins and some simple spells in your game.

In this part we will look at further options for weapons.

## Blade Venom

### Basics

Let us create some blade venom. Create an object as normal, and give it a name. On the _Combat_ tab, select "Blade venom", and then give it a potency, which is the number of hits it will do, say 10. Set the number of doses to 2. You might want to give your goblin shaman some extra hits so you can see this in operation, perhaps 50.

Go in game, and try to use the venom on the shaman. You will need to APPLY or USE it whilst you have a weapon equipped. If you look at the weapon, you should see if it has venom on it, and the venom should last until you hit something with the blade or you put the blade away.

### Recipes

What we created was actually a recipe for a blade venom; the recipe still appears in the player's inventory when she has used all the doses. We can add a BREW verb to allow the player to make more. The exact details should depend on your game, but here is an example.

Let us suppose you have a `black fungus` object in your game. For your venom, go to the _Verbs_ tab, and add a new verb, "brew". Set it to be a script, and paste this in:



You can control what weapons can take venom on the _Combat_ tab. If `canbevenomed` is false, the weapon cannot take venom, and the player will be told why, using the `novenommsg` string attribute, if set.

If `player.haspoisonglands` is true, the player can use the VENOM command to spit on a suitable weapon, and envenom it.



## Ranged Weapons

CombatLib does not handle ranged weapons any differently to melee weapons, and the reason for this is that I cannot think of a good way to handle them. The issue is that position is far more important for ranged weapons, when shooting across a huge field should be more difficult than shooting someone in a broom cupboard with you, where the player and her foes should have the option of taking cover, if cover is available, where you should be able to shoot from one location to another. The only support CombatLib does offer is with ammo.

### Ammo

If you set an integer attribute on a weapon called "ammo", the player will be unable to use the weapon when its value is zero or less.


