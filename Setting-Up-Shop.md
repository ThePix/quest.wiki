I have a library to handle shop, but this page describes how to do it yourself, which may be useful if you are using the web version.

_NOTE:_ This will only work with Quest 5.7, and currently that is not generally available. I am writing this in preparation for 5.7 being released.

The general approach here is to have sepate rooms that the player cannot get to to hold the stock. When goods are purchased from stock, a clone is made for the player. When the player sells an item, if it is something that was purchased, it will get destroyed, otherwise it will get added to stock (and it bought back will not be cloned).

Clearly everything will need a price, so it can be bought and sold. Go to the _Features_ tab of the `game` object, and tick "Display prices". Now on the _Object_ tab of each object, yo u can set the price. Note that this is a whole number, so decide if you want it to be in pennies or pounds (or cents or dollars), if applicable. You should also set the starting money for the player on the _Player_ tab.

### Functions...

There are several functions we need to create.

The `SetUpShop` function has no return type, and two parameters, "shop" and "stock". It will be called at the start to set up each shop. Paste in this code:

```
shop.stock = stock
foreach (o, GetDirectChildren(stock)) {
  SetUpMerchandise (o)
}
```

The `BuyingPrice` function has "integer" as the return type, and one parameter, "obj". This will calculate the price merchants sell at (i.e., the player is buying), based on the object's price, and in the example below, it is just double. Paste in this code:

```
return (obj.price * 2)
```

You might want to modify this to reflect the player's skill at haggling, and perhaps any spell effect.

The `SellingPrice` function has "integer" as the return type, and one parameter, "obj". This will calculate the price merchants buy at, based on the object's price, and in the example below, it is not modified. Paste in this code:

```
return (obj.price)
```

You might want to modify this as before.


The `DisplayMoney` function has a "String" return type, and one parameter, "n". It will determine how money is shown on the screen. Here are three different options to paste in:

```
return (n + " gp")
```

```
return ("$" + n)
```

```
  pounds = n / 100
  pennies = n % 100
  if (pennies = 0) {
    return ("£" + pounds + ".00")
  }
  else if (pennies < 10) {
    return ("£" + pounds + ".0" + pennies)
  }
  else {
    return ("£" + pounds + "." + pennies)
  }
```

The `StealObject` function has no return type, and one parameter, "obj". It will be called if the player tries to take something from the shop without paying. Paste in this code:

```
msg ("You can't just steal stuff!")
```

You might want to modify that to allow shop-lifting, but I am not going to condone that sort of thing!


The `SetUpMerchandise` function has no return type, and one parameter, "o". It will be called at the start for each object in the shop, but also when an object is sold. Paste in this code:

```
if (not HasString(o, "alias")) {
  o.alias = o.name
}
o.listalias = o.alias + " (" + DisplayMoney(BuyingPrice(o)) + ")"
o.cloneme = true
o.take => {
  StealObject (this)
}
o.buy => {
  BuyObject (this)
}
```

So this is a bit more complicated. First, it gives the object an alias in one is not set, so we can use it in the next step. Then it sets the "listalias" attribute. This is what will appear in the right pane, and it will show the alias, followed by the price in brackets.

Then it sets "cloneme" to true. This will diffentiate items that start in stock with items the player has sold to the shop. The former get cloned when bought, and destroyed when sold.

Then we set the "take" and "buy" attributes to scripts that call the functions we created above, so now those functions will be called when the player tries to TAKE or BUY the item.


The `BuyObject` function has no return type, and one parameter, "o". It will be called if the player tries to buy something from the shop. Paste in this code:

```
if (o.price > game.pov.money) {
  msg ("You can't afford that!")
}
else {
  if (GetBoolean(o, "cloneme")) {
    o = CloneObject(o)
  }
  o.take = true
  o.parent = game.pov
  o.buy = null
  o.listalias = this.alias
  list remove (o.generatedverbslist, "Buy")
  list remove (o.displayverbs, "Buy")
  list remove (o.inventoryverbs, "Buy")
  player.money = game.pov.money - BuyingPrice(o)
  msg ("You buy it.")
}
```

Another complicated one. The first three lines handle the player not having enough money. If so, then the "cloneme" attribute is checked, and if true, the object is cloned, and we then work with the clone. We set the "take" attribute to true so the object can be picked up like a normal object from now on, we move it to the player, we remove the "buy" script so it cannot be bought again, we reset the "listalias" attribute so it does not show the price. The next three lines remove "Buy" from the verb lists. Then we take the money off the player, and finally say we did it.


### One Command

The system uses verbs to handle purchasing, but it is easier to use a command for selling, as the player might try to sell anything. So create a new command, and put this as the pattern:

> sell #object#

For the unresolved text:

> You want to sell what exactly?

And paste inthe script:

```
if (not HasAttribute(game.pov.parent, "stock")) {
  msg ("You can't sell stuff here.")
}
else if (not object.parent = game.pov) {
  msg ("You're not carrying " + object.article + ".")
}
else {
  game.pov.money = game.pov.money + SellingPrice(object)
  if (GetBoolean(object, "cloneme")) {
    RemoveObject (object)
  }
  else {
    object.parent = game.pov.parent.stock
    SetUpMerchandise (object)
  }
}
```

This checks if the rooom is a shop, then checks if the object is being carried.If so, the player's money is adjusted. If the object has "cloneme" set to true, then it is a clone, and it is destroyed. Otherwise,it is moved to the shop's stock and set up as merchandise.





### Game Scripts

We need to do two scripts on the game object. On the _Features_ tab, tick to display "Advanced scripts",then on the _Advanced scripts_ tab, paste this in at the bottom ("backdrop scope script..."):

```
if (HasAttribute(game.pov.parent, "stock")) {
  foreach (o, GetDirectChildren(game.pov.parent.stock)) {
    list add (items, o)
  }
}
```

This will add the contents of the shop's stock room to the scope, so the player will see the items there and can interact with them.

Finally, you need to initialise each shop. Go to the _Scripts_ tab, and add a line for each shop in your game to the start script at the top. The code will look like this:

```
SetUpShop (shop, stock)
```

You will need to replace "shop" with the name of the shop object in your game, and "stock" with the name of it's stock room.




