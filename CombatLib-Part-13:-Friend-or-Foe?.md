This continues from [this page](https://github.com/ThePix/quest/wiki/CombatLib-Part-12:-Crafting-Blade-Venoms-and-Potions), and assumes you have installed the libraries in your game, have some basic equipment, three goblins and some simple spells in your game.

## Foes

In part 4 we looked at giving the monster various behaviours that control when they will attack the player, but sometimes you might want to control that yourself. For example, stealing the gem causes the statues to attack.

The list of attackers is maintained in a list on the game object called "attackers", however, the safest way to get a monster to attack is to call its `settoattack` script:
```
  do(statue, "settoattack")
```
If you want all the monsters in the room to start attacking, using this script:
```
foreach (obj, ScopeVisibleNotHeld ()) {
  if (DoesInherit(obj, "monster")) {
    if (not obj.dead) {
      do(obj, "settoattack")
    }
  }
}
```

## Friends

Similarly, you can have a monster fight along side the player. A list called `game.friends` stores the current friends (and includes the player). As with attackers, it is safest to use a script (among other things, using the scripts ensures a monster is never in both lists):
```
  do(statue, "settodefend")
```
You could use this to create a _Charm_ spell, for instance:
```
l = NewObjectList()
foreach (obj, ScopeVisibleNotHeld ()) {
  if (DoesInherit(obj, "monster")) {
    if (DoesInherit(obj, "multi_monster")) {
      if (not obj.dead) {
        list add (l, obj)
      }
    }
  }
}
if (ListCount(l) = 0) {
  msg ("No suitable monsters present")
}
else {
  o = PickOneObj(l)
  msg ("You have charmed " + GetDisplayAlias(o) + ".")
  do (o, "settodefend")
}
```
This will select a monster at random - but not a multi-attack monster - and set it to be a friend. Note that other events could flip it back to attacking the player (for example if the player attacks it, or if the player steals that gem).

I excluded multi-attack monster because of their special attacks. If you charm the goblin shaman, you will find that it occasionally casts _Weaken_ at the player. We could re-write the code for that attack to target the shaman's foe, but this was easier.