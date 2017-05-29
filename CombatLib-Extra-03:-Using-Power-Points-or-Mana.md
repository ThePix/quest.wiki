It is common in table-top RPGs for magic users to be limited to a certain number of power points (or whatever name you want to give to magical energy). How would you implement that?

We will be using three new attribute on the player object, "mana" (the current value), "mana_max" (the maximum value) and "mana_bonus" (bonus from items, etc.). The level of the spell will be the number of magic points required.


### Setting `mana` Function

Create a new function, "RefreshMana", with no return type and no parameters. Paste in this code:

```
game.pov.mana = game.pov.mana_max
```

Now we can call that function whenever the player gets all her magic back.


### Setting `mana_max` Function

We also need to set "mana_max". If you have a character creation process, you will probably want to do this after that completes, so the mana will be determined by the character's intelligence. Otherwise it can go in the start script of the game. It also needs to go anywhere that the player could alter has maximum mana, for example when levelling up.

This is also best done in a function, let us call it "SetMana", again no return or parameters. This code is a bit more complicated.

```
if (not HasInt(game.pov, "mana_bonus")) {
  game.pov.mana_bonus = 0
}
if (not HasInt(game.pov, "mana_max")) {
  game.pov.mana_max = 0
}
old_mana_max = game.pov.mana_max
// Modify this line to suit your game
game.pov.mana_max = 4 + game.pov.intelligence + game.pov.mana_bonus
if (old_mana_max = 0) {
  game.pov.mana = game.pov.mana_max
}
else {
  game.pov.mana = game.pov.mana * game.pov.mana_max / old_mana_max
}
```

The first six lines set default values if none are set yet. The nineth line does the actual calculation, and you should feel free to change to suit your game. Here it is four plus the characters intelligence plus whatever bonus is applicable.

Here is an alternative, that has 10 as the base number, and bonus items give a percentage increase (so a level 50 ring gives 50% extra; see later for how to set up the ring):

```
game.pov.mana_max = (10 + game.pov.intelligence) * (100 + game.pov.mana_bonus) / 100
```

If the `mana_max` has changed, we need to adjust the current `mana` accordingly, which is basically what the rest is doing.


### Setting Attributes

After your character creation process, you now need to add these two lines, the first to set `mana_max`, the second to set `mana` to the full amount.

```
SetMana
RefreshMana
```

If the player can increase her intelligence attribute, for example by levelling, you will need to call `SetMana` there too, and anywhere the `mana_bonus` can change too.

One way would be to add change scripts for `intelligence` and `mana_bonus` (then, once you have done it, you can forget about!). For the player object, create new attributes, "changedintelligence" and "changedmana_bonus". Set both to be scripts, and paste in this code:

```
SetMana
```


### Casting spells

Now [over-ride](Overriding-Functions.html) the `OkayToCast` function, and paste in this code:

```
if (game.pov.mana < spell.level) {
  msg ("You do not have enough mana for that spell.")
  return (false)
}
else {
  game.pov.mana = game.pov.mana - spell.level
  return (true)
}
```

This is going to check if the player has enough mana to cast the spell, and if so it reduces the mana by the appropriate amount.


### Getting More Mana

You need a way for the player to get back mana. How you do that depends on your game, but it could be at a certain time, by drinking a potion or using a scroll, using a magical font. Whichever applies, it has to use the `RefreshMana` function. This is the code:

```
RefreshMana
```


An alternative approach might be for mana to return over time. You could do this in a turn script, adding to the "mana" attribute up to the value of "mana_max". The amount regained might depend on "mana_max" (otherwise a player with 5 mana only has to wait for 5 turns, whilst a powerful mage with 100 mana has to wait a very long time). Bear in mind what this may come down to is how often the player types WAIT before proceeding, and my personal view is that this is a bad idea.


### A Magic Ring

The combat library has built-in support for rings and talismans. It does not include "mana_bonus", but we can still use them anyway.

Create a new object, and on the _Combat_ tab, select "Ring", and set its level (the number of magic points it will give). Pick anything from the "Affects" list (also give it a price). Now go to the _Attributes_ tab, and look for the "affects" attribute. Change it to "mana_bonus".

Now when the ring is put on, the player gets extra magic points, and when it is removed, they are lost. Note that mana could therefore go negative!