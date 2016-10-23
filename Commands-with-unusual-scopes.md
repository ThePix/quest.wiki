This is for occasions when you want a command to access a different scope. A couple of examples I have come across:

_A shop inventory_ I want the player to be able to type BUY BREAD, and Quest will look though the shop inventory object for the bread object.

_A spell book_ I want the player to be able to type CAST UNLOCK, and Quest will look though the spell book object for the unlock object.


## The problem

Say we want to set up a shop, and allow the player to buy items from its stock. If each item is unique, that is easy enough, but most shops have several of each item. Say the player buys a hat, it would be expected that the shop still has hats, and the player could buy a second and a third. That means you need to clone the original, and that means that if the player does WEAR HAT whilst in the shop, the player will be asked which one? The one he is carrying, or the one in the shop?

One solution is to not have the hat in the shop in the first place. The problem with that is that Quest will try to match the text in the command with an object that is present, and not in the shop's stock.


## A new function

To get this to work, we are going to create a new function. The function is general, you just need one, and all your commands of unusual scope can use it. To create a new function, click _Functions_ in the pane on the left, then click _Add_ above the list of functions on the right.

Give it the name `ProcessScopeCommand`. Set the return type to `Boolean`, and give it three parameters: func, scope, text.

Click on _Code view_ for the function, and paste this in (most of which is taken from the regular Quest command handling code):
```
value = Trim (LCase (text))
fullmatches = NewObjectList()
partialmatches = NewObjectList()
foreach (obj, scope) {
  name = LCase(GetDisplayAlias(obj))
  CompareNames (name, value, obj, fullmatches, partialmatches)
  if (obj.alt <> null) {
    foreach (altname, obj.alt) {
      CompareNames (LCase(altname), value, obj, fullmatches, partialmatches)
    }
  }
}
if (game.lastobjects <> null) {
  foreach (obj, game.lastobjects) {
    CompareNames (LCase(obj.article), value, obj, fullmatches, partialmatches)
    CompareNames (LCase(obj.gender), value, obj, fullmatches, partialmatches)
  }
}
if (ListCount(fullmatches) = 1) {
  game.scopecommandpending = ListItem(fullmatches, 0)
}
else if (ListCount(fullmatches) = 0 and ListCount(partialmatches) = 1) {
  game.scopecommandpending = ListItem(partialmatches, 0)
}
else if (ListCount(fullmatches) + ListCount(partialmatches) = 0) {
  return (false)
}
else {
  menu = NewStringDictionary()
  GenerateMenuChoices (menu, fullmatches)
  GenerateMenuChoices (menu, partialmatches)
  show menu (DynamicTemplate("DisambiguateMenu", value), menu, true) {
    if (result <> null) {
      game.scopecommandpending = GetObject(result)
    }
    else {
      return (false)
    }
  }
}
on ready {
  if (game.scopecommandpending = null) {
    return (false)
  }
  else {
    return (eval (func + "(" + game.scopecommandpending.name + ")"))
  }
}
```
I am not even going to try to explain that! Just go back to GUI view, and check there is no red, to ensure you copied it right.


## About the function

So here are the parameters again:

**func**: A string that gives the name of the custom function to call for your command

**scope**: An object list from which to get objects

**text**: The text variable from command


## How is it used?

So we have two rooms; the shop, and the shop's stock (the latter inaccessible to the player). Everything for sale goes in the stock room.

Now create the command. The pattern to match will be this (we cannot use #object#; that system will not check the stock room):
```
  buy #text#
```
Here is the script for the command. We want to check the player is in a shop, and if the text is not matched, the function will return false, so we need to handle that too.
```
if (not player.parent = Hat Shop) {
  msg ("You are not in a shop!")
}
else {
  f = ProcessScopeCommand ("BuyFunction", GetDirectChildren (Shop Stockroom), text)
  if (not f) {
    msg ("You can't buy " + text + " here.")
  }
}
```
The important part of the script is this:
```
  ProcessScopeCommand ("BuyFunction", GetDirectChildren (Shop Stockroom), text)
```
We are telling `ProcessScopeCommand` that (if it matches an object), it should call a function called `BuyFunction` (we will have to create that later). The `GetDirectChildren` function returns the contents of a room, so this is the scope that the command will use; an onbject list of the shop's stock. The `text` variable is what the player typed.


## A custom buy function

Finally, we need a function that does the buying, the BuyFunction. This is specific to your game, so this is just an example. You can call it whatever you like, but obviously it has to match the name you use in the command. You must set the return type to Boolean, and it must have exactly one parameter; the item the player wants to buy.

The function will only be called if the object is in the scope list, in this case in the shop's stock, so no need to check that.

Let us suppose the player has an attribute `money` and the items in the shop all have an attribute, `cost`. The scipt in the function might look like this:
```
if (object.price > player.money) {
  msg("You can't afford that.")
}
else {
  msg ("You buy " + GetDisplayName(object) + ".")
  player.money = player.money - object.price
  CloneObjectAndMove(object, player)
}
return (true)
```
Note that the function should return true if it has handled the situation, whether successfully or not, as in this case. It should return false if it does not handle the situation.