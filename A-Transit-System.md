Some years ago I release a library for a simple transit system. Due to changes in Quest, the library no longer works and I never got around to updating it. So instead, here it is as a tutorial.

In this systyem, the player can go to any one of a set of locations, and at that location type in a certain command. She will then be presented with a list of destinations, and if she selects one, she will go directly there. Effectively, she enters a teleportation booth, picks a destination, and instantly goes there. However, you could use this for a bus system or trams or anything.

The [LiftLib](https://github.com/ThePix/quest/wiki/Lift-Library) offers an alternative system if you are working off-line.


## On the Buses

I am going to build a bus system in this example, so there will be certain locations that are bus stops. Each of them will have a Boolean attribute, "busstop", set to true. If you are working on line, you will need to do that in the start script of the game object.

We also need an object dictionary to store the destinations. You might want to limit this at first, and add further destinations as the game progresses. Here is an example (in off-line, you might find it more conventient to do the first five lines via the attributes tab of the relevant object instead - or even the whole lot). First four locations are set to be busstops, and then the first two are added to our object dictionary.

Note that when adding entries to the dictions, the first is the dictionary, `game.destinations`, the second is a string, the name that will shown in the list of destinations. The third is an object, the destination itself.
```
  Bus stop near your house.transit_stop = true
  Bus stop near mall.transit_stop = true
  Bus stop near Fenton Industries.transit_stop = true
  Bus stop near docks.transit_stop = true
  game.destinations = NewObjectDictionary()
  dictionary add(game.destinations, "Your house", Bus stop near your house)
  dictionary add(game.destinations, "The Mall", Bus stop near mall)
```
Then we need a new command. What this is will depend on the type of transport. I will be doing CATCH BUS, so create a new command and put in "catch bus" as the pattern.
```
if (not GetBoolean(player.parent, "transit_stop")) {
  msg ("No buses stop here.")
}
else {
  sl = NewStringList()
  foreach (key, game.destinations) {
    if (not ObjectDictionaryItem(game.destinations, key) = player.parent) {
      list add (sl, key)
    }
  }
  ShowMenu ("Where do you want to go?", sl, true) {
    dest = ObjectDictionaryItem(game.destinations, result)
    msg ("You take the bus to " + result)
    player.parent = dest
  }
}
```
Quick explanation: The first three lines are checking the player is at a bus stop. Then the command creates a new string list, and puts in it all the destination names, except the current location. The `ShowMenu` function displays the menu, with that string list as the options displayed. The selection goes into a variable called `result`, and this is used to get the destination from the dictionary. A message is displayed, and the player moved.


## Adding Destinations

As the player progresses through the game, you can give her access to new areas by adding new destinations. Exactly where you do that will depend on your game, and what it was that opened up the new area, but the code to make it happen is very simple.
```
dictionary add (game.destinations, "Downtown", Bus stop for downtown)
```

## Paying a fare

If money is important in your game, you might want to charge the player for travelling (but consider if the player can get in an unwinnable situation by wasting all her money).

This needs to be updated in three places to charge the player a flat rate for each journey. First you need to give the player an integer attribute, called "money". If on-line, you will have to do that in the start script of the game object again, by adding this line (set the amount to whatever):
```
  player.money = 17
```
In the command we need to check the player has enough money, and if he does use the system, we need to deduct that from his money. The command will need to be updated to this (the fare is 5; you will need to modify it in two places if you want to change the fare):
```
if (not GetBoolean(player.parent, "transit_stop")) {
  msg ("No buses stop here.")
}
else if (player.money < 5) {
  msg ("You don't have enough cash for a bus.")
}
else {
  sl = NewStringList()
  foreach (key, game.destinations) {
    if (not ObjectDictionaryItem(game.destinations, key) = player.parent) {
      list add (sl, key)
    }
  }
  ShowMenu ("Where do you want to go?", sl, true) {
    dest = ObjectDictionaryItem(game.destinations, result)
    player.money = player.money - 5
    msg ("You take the bus to " + result)
    player.parent = dest
  }
}
```
