This continues from [this page](https://github.com/ThePix/quest/wiki/CombatLib-Part-03:-Basic-Monsters), and assumes you have installed the libraries in your game, and you know how to add basic equipment to the game, and have created a goblin.

In this part we will look at other options for monsters.


## Descriptions

If you have tried to do LOOK AT for the goblin or other things we have created, you will have got a generic message. However, you will find there is already a script in the description area. The script is there to do the work for us; for a weapon, it will add the weapon's stats to the description, and for a monster it will change the description if the monster is dead.

So how do we set the description? On the new _Description_ tab.

In fact there are several descriptions here, the most important being the first, which is used when the player looks at the monster. Perhaps we could add "A green humanoid." for now. The next two, "Revealed" and "Lore" relate to magic, so we will skip them for now, but the former is what the player sees when a _True Sight_ spell is active, and the latter when a _Lore_ spell is active. The next box is the description when it is dead, perhaps "The mangled corpse of a green humanoid." would be suitable (if you leave it blank, " Oh, and it is dead." gets appended to the description.

You can alternatively have it run a script when the creature is looked at, and this will fire instead of displaying the description. If the creature has a `Look (when dead)` string, then this will be used instead of the script when it dies, otherwise the script will be used.


### Attack Descriptions

The next field is the attack description. The % will be replaced by the creature's name, and to this, the result will be appended. The default is "% swings at you", and so the player might see this:

> Goblin swings at you and misses.

Update it as you like or leave the default.

The rest of the fields are descriptions for when the player attacks the monster, and the only important one is the text when it dies. For the goblin, the default is perfectly suitable.


## Element

Back to the _Combat_ tab...

You can, optionally, associate the creature with a magical element, just as with a sword. For the goblin that is not necessary, but why not rename a fire goblin, and give it _Fire_ as an element. Try setting you sword to be _Frost_ and it will do twice the damage; set it to _Fire_ and it will do half damage.


## Behaviour

We are going to jump down to the bottom of the _Combat_ tab, and look at the options for behaviour for monsters.

The first option here is "Attack on sight". Our test goblin so far has stood patiently wating for you to make the first more. Tick this box, and he will attack as soon as you enter the room.

If you create a second goblin (use the _Copy_ and _Paste_ options on the _Edit_ menu), untick "Attack on sight" for both, and tick "Attack as group". If you go into the game, both will wait until you attack, but if you attack one, then his friend will join the combat too.

You can tick "Does not attack even when player attacks it" to stop it attacking at all.

### Guarding an Exit

You can set a monster (or group of them) to guard an exit. The exit must be locked, and must have the word "guard" in its name.

Let us suppose our two goblins are guarding the door to their lair. We will give the exit the name "guarded_exit_to_lair", and tick the "Locked" box. Change the message to "That way is blocked by goblins!"

For the two goblins, make sure the only ticked option is "guarding". Now go into the game. You will find you can only get to the lair once both goblins are dead.

You might also want to tick the "Attack as group" option.

### When the Player Moves...

The last behaviour controls what happens if the player moves to another room. If the monster is "Constrained", then it will stay in its original room, however, if it was in combat, then when the player returns, it will remember that, and will attack on sight. Set it to "Forgetful" to have it stay in the room, and to reset to its original state.

Alternatively, you can set it to "Free", and it will attempt to follow the player, as long as there is an exit from its current room to the player's room.

## Other Options

The other options are, for the most part, self-explanatory. Use "Non-corporean" for monsters like ghosts that are insubstantial. Similarly, for "No corpse on death", but this could also be used for monsters whose bodies dissolve away. This would be best used with the "Description on death" on the previous tab, so the player knows why there is no body.

## Search the Body

By default, anything the monster is carrying will be discovered when the player searches the body, together with some money (randomly determined, but about three times its level).

If you prefer, you can give the monster your own "searchbody" script; this will run the first time the player searches the body, but never again for that monster. You will need to add this yourself via the _Attributes_ tab.

## Next...

In the [next part](https://github.com/ThePix/quest/wiki/CombatLib-Part-05:-Multi-Attack-Monsters) we will look at creating monsters with multiple attacks, and create a goblin shaman.