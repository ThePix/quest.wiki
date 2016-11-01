On [this page](https://github.com/ThePix/quest/wiki/RPG-Part-02:-Game-Design) I discussed some of the design considerations for making an RPG-style game. On this page I will look at how I addressed them in CombatLib, and the basics of using CombatLib in your own game.

NOTE: _This is a work in progress, and while I write the tutorials, CombatLib may be subject to change._

CombatLib can be downloaded here:

You will also need these libraries:
[ShopLib.aslx](https://github.com/ThePix/quest/blob/master/ShopLib.aslx)
[ClothingLib](https://github.com/ThePix/quest/blob/master/ClothingLib.aslx)

You can see it in action in my game, [Deeper](http://textadventures.co.uk/games/view/em15b32xd0o-y-ysvgrtcg/deeper):

CombatLib gives the player four attributes that define her:

_Intelligence:_ Used for learning and casting spells

_Stamina:_ Determines the players hit points

_Strength:_ Determines what armour the player can wear and partly her skill at melee

_Agility:_ Determines her defence and partly her skill at melee

Combat is resolved by turns, with each combatant taking their action is a sequence that repeats until resolution. Combat is rersolved by rolling d20, adding the attacker's skill and deducting the tartgets defence. On a successful attack, a damage roll is made, the nature of which depends on the weapon. A shield gives a bonus to defence, but armour serves to reduce the damage rolls. Armour covers specific locations; head, torso, shoulders, arms, hands, legs and feet 9the head location counts double and the torso triple).

Magic does not require spell points or mana, and once a spell has been learnt it is known for ever. However, only one spell can be active at a time.

There is no consideration of position or orientation. Damage is recorded only in the number of hit points lost. There is no deterioration of armour or weapons. The player can sneak, and if not detected can _backstab_ a foe.

CombatLib is designed for a fantasy world. Combat is melee-based and there is scope for a wide variety of spells. It may not be so suitable for combat involving ranged weapons.

## Basic Usage

Before adding CombatLib to your game, you need to first add both [ShopLib.aslx](https://github.com/ThePix/quest/blob/master/ShopLib.aslx) and [ClothingLib](https://github.com/ThePix/quest/blob/master/ClothingLib.aslx).

Once they are installed, download CombatLib. Because it is so big, CombatLib is actually a number of files, packaged in a .zip file. To add to your game, you will need to extract all those files into your game folder (your game folder is probably in a folder called "Quest" in your personal documents folder, and will have the same name as your game). You should find eight .xml files plus CombatLib.aslx itself (if you open CombatLib.aslx in a text editor, it will explain what each file does). Once all the files are there, you can then add CombatLib.aslx to your game as normal. This will then include all the other files for you.

If you reload your game, you show now see for an item that there are three new tabs, _Wearable_, _Descriptions_ and _Combat_.

It is also necessary to initialise the combat system when the game starts. In the `game.start` script, just add this line:
```
CombatInitialise
```

## Merchandise

Let us start with merchandise, because it is the easiest. Merchandise is anything in the game world that can be bought and sold, but has no use in the game. Stuff the player can pick up and sell, but do nothing else with.

So let us create a silver goblet. Create a new object, give it a suitable name, then go to the _Combat_ tab. Click on the `Type` drop-down list and you will see a host of options that you can now create for your game.  Select "Merchandise" right at the bottom and the option for merchandise will appear. Set the cost of the goblet.

This attribute will also appear for many of the other options, by the way.

Go into the game, and you should see the goblet there, and be able to pick it up. Okay, not too impressive yet, but it is a start...

## Next...

In [part 2](https://github.com/ThePix/quest/wiki/CombatLib-Part-02:-Weapons,-Shields-and-Armour) we will add some equipment for the player.