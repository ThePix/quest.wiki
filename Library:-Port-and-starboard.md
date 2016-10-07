NOTE: _It is not possible to use alternative direction names in the on-line editor._

This is a simple library that will change all the directions from the compass directions to shipwise directions; port, starboard, forward and aft. Not that diagonal directions are not covered. As far as I know, there is no way to do this during a game; either your game uses compass directions or it uses ship directions, you cannot mix the two in one game.

[ShipwideLib.aslx](https://github.com/ThePix/quest/blob/master/ShipwiseLib.aslx)

One you have [added the library](https://github.com/ThePix/quest/wiki/Using-Libraries) to your game, you will need to do a couple of things. Compass directions use templates, and templates have to be loaded before the core library. However, we also need to change the GO command, and that has to happen after the core library is loaded.

## Library Order

Do _Tools - Code view_ to see the game code. The top will lok like this:
```
<!--Saved by Quest 5.6.6108.15891-->
<asl version="550">
  <include ref="English.aslx" />
  <include ref="Core.aslx" />
  <include ref="ShipwiseLib.aslx" />
```
If you have other libraries, these may appear before ShipwiseLib; that is fine. You need to cut the ShipwiseLib line out, and then paste in on the fourth line, before Core.aslx. it should look like this:
```
<!--Saved by Quest 5.6.6108.15891-->
<asl version="550">
  <include ref="English.aslx" />
  <include ref="ShipwiseLib.aslx" />
  <include ref="Core.aslx" />
```

## Modifying GO

At the bottom left of the editor, do _Filter - Show Library Elements_. Suddenly the list on the left will be full of grey things. Find GO in the commands section. Click on it, then click the _Copy_ button, top right. Into the pattern field, delete the existing pattern, and paste this in instead:
```
^go to (?<exit>.*)$|^go (?<exit>.*)$|^(?<exit>forward|port|starboard|aft|f|p|a|s|in|out|up|down|o|u|d)$
```

## Updating Exits

If you already have some exits set up in your game, you will need to go through them all and set the alias to the correct direction (match it to the type above). Any new exits you create should be set automatically.