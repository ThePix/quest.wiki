This continues from [this page](https://github.com/ThePix/quest/wiki/CombatLib-Part-03:-Basic-Monsters), and assumes you have installed the libraries in your game, and you know how to add basic equipment to the game, and have created a goblin.

In this part we will look at other options for monsters.

## A Goblin


## Descriptions

If you have tried to do LOOK AT for the goblin or other things we have created, you will have got a generic message. However, you will find there is already a script in the description area. The script is there to do the work for us; for a weapon, it will add the weapon's stats to the description, and for a monster it will change the description if the monster is dead.

So how do we set the description? On the new _Description_ tab.

In fact there are several descriptions here, the most important being the first.



### Attack Description

The next field is the attack description. The % will be replaced by the creature's name, and to this, the result will be appended. The default is "% swings at you", and so the player might see this:

> Goblin swings at you and misses.

Undate it as you like or leave the default.





## Element

You can, optionally, associate the creature with a magical element, just as with a sword. For the goblin that is not necessary, but why not rename a fire goblin, and give it _Fire_ as an element. Try setting you sword to be _Frost_ and it will do twice the damage; set it to _Fire_ and it will do half damage.

## Other Options