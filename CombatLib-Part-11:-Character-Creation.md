This continues from [this page](https://github.com/ThePix/quest/wiki/CombatLib-Part-10:-Magic-Items), and assumes you have installed the libraries in your game, have some basic equipment, three goblins and some simple spells in your game.

In this part we will look at how to handle character creation and levelling.

## Considerations

The basic point of character creation is to assign values to the four primary attributes: stamina; strength; agility; and intelligence. There are various basic ways to do that. These include:

> Generate a random value for each attribute

> Generate random values, but allow the player to assign them to attributes

> Player can assign a specific set of values to attributes

> Player selects from a set of professions

> Player can assign points to the attributes

I prefer the last option. It gives the most flexibility, but is fairest too - there is no point in the player restarting the game twenty times trying to get the best attributes she can.

## Simple

The easiest way to do this is to set the `pointsleft` attribute of the `player` object to be an integer, and give it a value, say 10. The player can then assign a point to an attribute with the INCREASE command.

When the player goes up a level, simply add one (or more) to the attribute.
```
  player.pointsleft = player.pointsleft + 1
```

## Cool

That works fine, but doing it in a interact dialogue would be far cooler. That said, you should still implement the simple method for people using _Text-to-Speech_, as they will be unable to properly use the dialogue box, so the first step is to set `player.pointsleft` to 10.




