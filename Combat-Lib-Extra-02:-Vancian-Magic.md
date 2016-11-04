This is a way to implement a type of magic where the wizard learns a limited number of spells, and when he casts a spell, it is forgotten and must be re-learn before it can be cast again. See more [here](http://tvtropes.org/pmwiki/pmwiki.php/Main/VancianMagic).

There are two parts to setting this up. Firstly, all spells must have "Single use" ticked. This will ensure the spell is moved to the "dead" room when used.

The second part is to limit the spells learnt. To do that, we will [override](https://github.com/ThePix/quest/wiki/Overriding-Functions) the `OkayToLearn` function. At the bottom left of the editor, click on "Filter"and select "Show Library Elements". Select `OkayToLearn` (it will be around the bottmof the list of functions). The yellow strip across the top is because it in a library, not your main game, and it tells you which one. To the right of that is a button, "Copy". Click that and a copy of the game will be in your game.

The existing code just return true. Delete that, and instead paste in this:
```
if (ListCount(GetDirectChildren(spells_known)) >= player.intelligence) {
  msg ("You cannot learn another spell, your head is full already.")
  return (false)
}
return (true)
```
All this does is get the number of spells already known, and checks if the player is already at the limit (her intelligence). If so, a message is printed, and false is returned. Otherwise true is returned.

Obviously you can tweak this however you like, perhaps calculating the total level of spells known, and compring that to the limit.