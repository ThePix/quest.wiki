Note: _This is a work in progress, and some tidying up is required!_

## Session has ended

When playing games on the TextAdventures web site, you may see a message that your session has ended. This happens if the server has not heard from you for a while. It is a necessary function of the server, as people on the web site do not tell us when they are leaving the site, they just go! If sessions did not time out, the server would be remembering millions of sessions.

So this is a necessary evil, and the best you can do is warn players, and advise them to either log in so they can save their progress or to download your game and use the off-line version.


## Hosting games

It is possible to host Quest games yourself, but not easy, to say the least (and I do not know the details). You will need to download the web player from Github, and upload it to your own site (and servers will almost certainly charge you for the privilege).

An alternative is to link to TextAdventures from your web page. You can either link to the web page on TextAdventurers, which would allow users to comment, review and reload saved game; or you can link to the game itself, which would appear to be running on your web site.

If you just want to host the game file, to be downloaded and played off-line, this is simply a case of uploading the .quest file to your site, and providing a link to it.




## Multiplayer

It is possible to create multiplayer games. You will need to find your own server to run `Node.js`, and some experience of networking is required.
http://textadventures.co.uk/forum/samples/topic/4013/online-multiplayer-w-node-js

Note that this is not well supported, and I am not aware of anyone actually using it. You are pretty much on your own here!


## Making money from your game

Firstly, do not expect to get rich, whatever you do.

I have no experience of this, but a starting point is [this thread](http://textadventures.co.uk/forum/quest/topic/0pxjjixixkkta8hlbh4c2a/can-i-make-money-for-my-work).




## Trouble-shooting common problems

### Room description appears twice

This can happen if you move the player in script on the room. Say you want to turn a player back from an exit. You might think it is a good to set up the script that runs on the destination room so it moves the player back to the original room. What happens is that the player is moved twice, and so Quest thinks it has to show the room description twice - and to add to the confusion, it does it for the current room, which will be where the player ends up.

The solution is to avoid moving the player on any of the built-in room scripts. In the example above, the script should be on the exit that goes to the destination, without moving the player at all.

### Error when player moves

Occasionally you may see this error:

> Error running script: Error evaluating expression '(not GetBoolean(game.pov.parent, "visited")) and HasScript(game.pov.parent, "beforefirstenter")': GetBoolean function expected object parameter but was passed 'null'

This happens when the player's "parent" attribute is set to null, and can happen if you try to move the player to a variable that has not been set (and Quest will think an object name you have mis-spelled to be a variable).


## Reserved words

### Items/Rooms called K1, K2, etc.

Quest automatically assigns name anything you do not name yourself (for example, most of the exits in your game will have no name). It will name the first one K1, the second K2, and so on. What this means is that if you name anyhing in your game 'K' following by a number you are in danger of having a name collision!

### 'e' and 'pi'

You will probably never need them in a text adventure, but `e` and `pi` are both mathematical constants. Quest will happily let you assign a value to them, but will ignore the assignment.

```
e = GetExitByLink (room, room2)
msg (e)
-> 2.71828182845905
```

### `object`, `game`, `turnscript`, `command`, `exit`

Trying to use any of these as the name of an attribute or anything else will confuse the editor. You will not get an error, but bad things will happen!