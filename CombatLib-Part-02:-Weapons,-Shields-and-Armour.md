This continues from [this page](https://github.com/ThePix/quest/wiki/CombatLib-Part-01:-Introduction), and assumes you have installed the libraries in your game.

In this part we will equip the player.


## Merchandise

Let us start with merchandise, because it is the easiest. Merchandise is anything in the game world that can be bought and sold, but has no use in the game. Stuff the player can pick up and sell, but do nothing else with.

So let us create a silver goblet. Create a new object, give it a suitable name, then go to the _Combat_ tab. Click on the `Type` drop-down list and you will see a host of options that you can now create for your game.  Select "Merchandise" right at the bottom and the option for merchandise will appear. Set the cost of the goblet.

This attribute will also appear for many of the other options, by the way.

Go into the game, and you should see the goblet there, and be able to pick it up. Okay, not too impressive yet, but it is a start...


## Shield

Shields are easy. Create a new object and go to the _Combat_ tab.  Select "Shield" and the options for shield will appear. Besides cost, there is just "Protection", which is the bonus to the player's defence when the shield is equipped. I suggest 1 for a small shield, up to 3 for a large shield.


## Weapon

Weapons are a bit more tricky, in that there are a lot of attributes.


### Basic Attributes

The first is the **attack bonus**. This value is added to the player's score when determining if the attack is successful, and should probably be zero in most cases, perhaps 1 for particularly fine weapons, even as high as 2 for magical weapons.

The next three define the weapon's damage characteristic. In table-top RPGs like D&D, this might be described as 3d6+2 for a big sword. This means that on a successful hit, three six-sided dice are rolled, and 2 is added to that total to give the damage. CombatLib does just the same, and so we have three attributes: **damage dice number**; **damage dice sides**; and **damage bonus**.

Note that armour reduces the damage for _each_ damage dice (unlike D&D). If the target has an armour of 3, and is attached with a sword that does 3d6+2 damage, the armour will reduce the damage by 9 (but to a minimum of 1), as three dice are rolled. This means that a sword doing d12 damage will be better against armour type 3 than a sword doing 3d6 damage, but the latter will be better against unarmoured foes. This allows you to tune weapon damage to a weapon type, and lets the player make tactical choices about the weapon she uses.


### Elements

You can, optionally, set the weapon to have a magical element associated with it. This turns it into a magical sword! Due to limitations in the GUI, you will be presented with a full list of every object in the game, so you will need to be careful to pick out the magical elements. These are:

> Fire and frost

> Law and chaos

> Divine and necrotic

> Rainbow and shadow

Elements are paired with their opposite. A fire sword will do double damage against a creature of frost, but only half damage against a creature of fire. All magical weapons can damage insubstantial foes (normal weapons have no effect).


### Other options

The rest of the options are to cover more unusual weapon, and can be left to the defaults for most weapons. Hopefully they are self-explanatory.


## Armour

Armour is a bit odd as it needs to be set up on the _Wearables_ tab. That said, you should set it to be Merchandise on the _Combat_ tab, and give it a price.

First, go to the _Features_ tab of the `game` object, and tick the box for "Show advanced options for wearables". Then back to your object, and on the _Wearables_ tab, set it so it can be worn. The two bits you need to fill in are the "Wear Slots" and the "Protection".

The protection is just a number, from 0 for no protection, ordinary clothing, to 5 for full plate or perhaps even higher for magical armour.

For the wear slots, you need to add each location that the armour protects. These must be from this list below, and must be typed in exactly, all in lower case. A piece of armour can cover more than one location (and you can add other locations, they just will not count towards the protection).

> head, torso, shoulders, arms, hands, legs, feet

Armour worn on the head gives double benefit, armour worn on the torso give triple benefit. To test whether the armour is working, click on "Debugger" when playing, and look at the "armour10" attribute of the player object (this is 10 times the protection, and better shows ).

If you want to change how armour is done, perhaps for a different set of locations, you need to override the `GetArmour` function in CoreWearlables.aslx.


## Testing

If you go in to the game, you should be able to use the STATUS command to see your current status, and the figures should changed when you wear armour, and equip a sword and shield.

## Ranged Weapons

CombatLib does not handle ranged weapons any differently to melee weapons, and the reason for this is that I cannot think of a good way to handle them. The issue is that position is far more important for ranged weapons, when shooting across a huge field should be more difficult than shooting someone in a broom cupboard with you, where the player and her foes should have the option of taking cover, if cover is available, where you should be able to shoot from one location to another. The only support CombatLib does offer is with ammo.

### Ammo

If you set an integer attribute on a weapon called "ammo", the player will be unable to use the weapon when its value is zero or less.


## Next...

In the [next part](https://github.com/ThePix/quest/wiki/CombatLib-Part-03:-Basic-Monsters) we will add a simple monster, and you will actually see some combat!