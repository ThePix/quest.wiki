NOTE: _This is applicable to the off-line editor only, as it is a custom library._

This library offers a simple way to add the shopping experience to your game.

[ShopLib](https://github.com/ThePix/quest/blob/master/ShopLib.aslx)

## Before you start

You should think about how finely you want to track money. In UK terms, do you want to counts the pennies, or just the pounds? If you want to track pennies, then all your prices should be in pennies; computers are happiest handling whole numbers, so it is best to work in whole numbers of pennies, rather than using decimals and floating point.

You should decide what units you will be using at the start, before putting the numbers into Quest. For the sake of this tutorial, I will be working in pennies.


## A Basic Shop

### Setting up the player

Once you have added the library to your game (see [here](https://github.com/ThePix/quest/wiki/Using-Libraries) for how), the next step is to add an integer attribute to the player object called `money`. Set it to however much money the player should have at the start.

I am going to set the value to 1234, which means the player will start with £12.34 in her pocket.

You might want to add `money` to the status attributes too.


### Setting up a shop

Shops need a second room that the player cannot access, a stockroom. In the stockroom you put all the goods the shop has for sale. Say we have a shop called "Ye Olde Shoppe", and we will need a stock room for it, which I will call "stock room for Ye Olde Shoppe". In the shop itself, add a new object attribute, `shopstock`. Set it to the stock room.

You may want to have the stock room inside the shop; if so set it to be invisible, so it does not appear in the room description.


### Setting up merchandise

So we have a shop, now we need to put stuff in it for sale. Any object in the stockroom that has an integer attribute `price` will be available. Just create the object in the stockroom, give it an integer attribute, `price`, and set the value as appropriate. Let us add a ball at 199, and a hat at 1399.

If you now go into the game, you should be able to buy the ball, but not the hat, because it is more money than you have. It will say you spent 199 credits, but we can sort that later.

Note that if the player just types BUY in the shop, she will see a list of items for sale, with the cost, and select from that menu.


### Setting up treasure

By treasure, I mean items the player can find and sell to make money. Treasure is set up just like goods in the shop; just give it price attribute.


### Conclusion

So now we have a basic shop, where the player can buy and sell goods, without any coding!


## Advanced features

### Clones and junk

In real life shops usually have several of each item. If it sells milk, it will have a lot of bottles. To have an item in the shop's stock get cloned instead of moved to the player's inventory, give it a Boolean attribute, `cloneonpurchase`, and set it to true. Now whe the player purchases the item, a clone will be created, and that will get added to her inventory. The original will remain in stock.

Conversely, when a player sells something to the shop, you might not want it to go into the shops stock. In that case, give it a Boolean attribute, `destroyonsale`, and set it to true. I would advice doing this for anything that has `cloneonpurchase` set.

If the player is in a shop, and types SELL JUNK, any items in get inventory flagged as `destroyonsale` will get sold.


### Shop inventory

You can use the `ShopInventory` function to list what is available in the shop, with prices. Perhaps the room description is a script like this:
```
  msg("You look around the quaint shop. For sale, you see: " + ShopInventory() + ".")
```

### Shops that only sell

In real life, you will not be able to sell anything in most shops. If you want to have a shop that will oly sell to the player, not buy anything, give it a Boolean attribute, `buyonly`, and set it to true.


### Different currency

To have the game display money in the right currency, [override](https://github.com/ThePix/quest/wiki/Overriding-Functions) the DisplayMoney function. This should return a string, and take a single parameter, value, which will be the amount. To get it to show values in gold pieces, all you need is this:
```
  return ("" + value + " gp")
```
If you are using pounds and pennies, to get it nicely formatted, use this (dollars and cents will be the same):
```
  pounds = value / 100
  pennies = value % 100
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
With a little effort, you could even do pounds, shilling and pence!


### Different current for the status attribute

To get the status attribute to display the money in the right format will take a little effort. Firstly, on the player object, create a new string attribute, `moneydisplay`. Add this as a status attribute, with this as the format string (the exclamation mark is a stand-in for the actual value):
```
  Money: !
```
Then select the money attribute, and click the _Add Change Script_ button. Paste in this script:
```
  game.pov.moneydisplay = DisplayMoney(game.pov.money)
```
You also need to add that line to the start script of the game object, so it gets set from the beginning.


### More than one POV?

If your game allows the player to assume control of more than one point-of-view, you should add the `money` to each of these player objects. Each will have his or her own cash to spend.


### Profits for merchants

Your shop keepers will want to make a profit, which means selling at a higher price than they pay for. By default, that is not the case, there is just one flat rate. You can change that by [overriding](https://github.com/ThePix/quest/wiki/Overriding-Functions) the `BuyingPrice` and/or `SellingPrice` functions, both of which must return an integer, and take a single parameter, price. If you want shop keepers to buy goods at only half their value, the code for `SellingPrice` (because it is the player selling) would look like this:
```
  return (price / 2)
```
Not for the faint-hearted, but you can also do this for each item by setting up a delegate function of the item, `sellingprice` or `buyingprice`. The type in this case is `script_returns_price`, and you really need to do this in full code view. In this example (from Deeper), if the player has the status "Merchant's Tongue", she can sell the item for 25% extra.
```
  <sellingprice type="script_returns_price">
    if (game.pov.status = "Merchant's Tongue") {
      rate = 125
    }
    else {
      rate = 100
    }
    return (this.price * (rate - game.pov.parent.markup) / 200)
  </sellingprice>
```

### Inventory limits

The library automatically handles inventory limits, by preventing the player from making a purchase if she is already holding the maximum number of items. However, it does _not_ support the volume limit.


### Customisation

The library uses a number of dynamic templates, and you can [override](https://github.com/ThePix/quest/wiki/Overriding-Functions) them in your game.

Here is a full list of existing templates.
```
  <dynamictemplate name="TakeSuccessful">"You pick " + object.article + " up."</dynamictemplate>
  <dynamictemplate name="NotForSale">"Sorry " + GetDisplayName(object) + " is not for sale."</dynamictemplate>
  <dynamictemplate name="CannotAfford">"You look longingly at " + GetDisplayName(object) + ", but you cannot afford it."</dynamictemplate>
  <dynamictemplate name="BuySuccessful">"You buy " + GetDisplayName(object) + " for " + DisplayMoney(_GetBuyingPrice(object)) + "."</dynamictemplate>
  <dynamictemplate name="SellSuccessful">"You sell " + GetDisplayName(object) + " for " + DisplayMoney(_GetSellingPrice(object)) + "."</dynamictemplate>
  <dynamictemplate name="NotAShop">"Where do you think you are, a shop or something?"</dynamictemplate>
  <dynamictemplate name="BuyOnly">"You cannot sell things here - only buy."</dynamictemplate>
  <dynamictemplate name="NoPrice">"No one wants to buy " + GetDisplayName (object) + "."</dynamictemplate>
  <dynamictemplate name="DoNotHaveToSell">"You do not have " + GetDisplayName (object) + "."</dynamictemplate>
  <dynamictemplate name="NotBuyHere">"You can't buy " + game.buycommandtext + " here."</dynamictemplate>
  <dynamictemplate name="ShopMenuHeader">"Item to purchase (have " + DisplayMoney(game.pov.money) + ")"</dynamictemplate>
```