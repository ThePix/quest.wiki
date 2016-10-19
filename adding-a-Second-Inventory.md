Let us suppose you want to give the player a spell book, and this will appear on the right hand side as a second inventory panel, listing the spells known. How would you go about that?

The library code was originally written by Jay Nabonne on a 
[forum post](http://textadventures.co.uk/forum/samples/topic/3789/adding-a-second-inventory-object-pane). I have updated it slightly and this tutorial is for that updated file. I am awaiting permission from Jay to upload it; he only visits the forum occasionally. This document refers to the unavailable library file, so is not much help as yet!


## Basic Set-up

We need somewhere to store the spells, so create a new room, called "Spell book". Add a couple of objects to it; these will be the spells. This is just about making them appear in the second inventory, so we will do nothing more with them.

Now go to the _Scripts_ tab of the game object, and to the start script, add these lines:
```
  InitInv2 ("Spells")
  SetInv2(Spell book)
```
The first lines sets up the inventory, giving it the name "Spells". The second line takes the objects from the room, Spell book, and puts them into the list. Go in game, and you should see it there.


## Handling Save Games (Optional)

Handling what happens to the user interface when the player loads a saved game can be tricky, and always needs careful testing. This section describes the issues; the next section has the solution and if that is all you are interested in, feel free to skip this bit.

Code in the `game.start` script will only run at the start of the game, not when it is loaded, so anything setting up the user interface should go into a function called `InitUserInterface`. This is an empty built-in function that we can [override](https://github.com/ThePix/quest/wiki/Overriding-Functions).

However... The HTML code that sets up the second inventory will be part of the save-game data. When a game is saved, all the output text gets saved with it, and the second inventory is part of that. So in theory, we should not need to call 'InitInv2', just `SetInv2`. However, `InitUserInterface` runs before `game.start`, so now when the game starts (as opposed tyo loading a saved game), it will try to put start in the second invetory first, and then create the place to put it.

Putting 'InitInv2' `InitUserInterface` into would mean that when loading a save game, there would be two second inventories... So what 'InitInv2' does is first delete any existing second inventory, so it can safely go into `InitUserInterface`.

However... A further complication is that the save-game loading process seems to be slower. The `InitInv2` function starts a JavaScript process, but it takes a while for that to finish building the inventory pane, and before it completes, Quest has already started a second JavaScript process in the `SetInv2` function, and that will try to add the contents to an inventory display that does not yet exist. The solution is to put in a second `SetInv2` that triggers after a short delay; hopefully at least one will work.

The solution then:


## Handling Save Games (Required)

To ensure the second inventory in your game still works after loading a save game, remove the two lines of code from the "start" acript of the 'game' object. [Override](https://github.com/ThePix/quest/wiki/Overriding-Functions) the `InitUserInterface` function, and paste in this code:
```
  InitInv2 ("Spells")
  SetInv2 (Spell book)
  SetTimeout (2) {
    SetInv2 (Spell book)
  }
```

## Updating

Unlike the real inventory, this one will not update automatically as items go in and out of it. Instead, you will have to tell it to update. For the spells, that would mean adding this line whenever a spell is learnt:
```
  UpdateInv2
```

## "I can't see that."

There is an issue here that if the player tries to use an object in the second inventory, she will get this message. Quest tries to match object names against objects in the current room or the player's real inventory. To learn how to get around that, see the [Commands with Unusual Scope](https://github.com/ThePix/quest/wiki/Commands-with-unusual-scopes) page.


## About `SetInv2`

The `SetInv2` function will take a single object or a list of objects. Above we gave it a single object, and the inventory pane was populated with all the objects inside that object. The system remembered what that object was, and so we could later use `UpdateInv2`, and the second inventory pane was then re-populated with whatever was now in that object.

If you send an object list to `SetInv2` then that list is what appears in the pane. You will have to send a new list to `SetInv2` every time the pane needs to be updated. However this technique may be required if you want to filter the list, perhaps pulling only spells from a room.