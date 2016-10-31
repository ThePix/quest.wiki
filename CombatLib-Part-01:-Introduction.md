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

You need to add the three libraries to your game, ensuring that CombatLib is _after_ the other two.

If you reload your game, you show now see for your item that there are three new tabs, _Wearable_, _Descriptions_ and _Combat_. The _Wearables_ tab is from ClothingLib, and is discussed [elsewhere](https://github.com/ThePix/quest/wiki/Clothing-Library). We will look at the _Descriptions_ later. For now, take a look at the _Combat_ tab.

## Merchandise

Let us start with merchandise, because it is the easiest. Merchandise is anything in the game world that can be bought and sold, but has no use in the game. Stuff the player can pick up and sell, but do nothing else with.

Create a new object, give it a suitable name, then go to the _Combat_ tab. Click on the Type drop-down list and you will see a host of options that you can now create for your game.  Select "Merchandise" and the option for merchandise will appear - you can set the cost.

This attribute will also appear for many of the other options.