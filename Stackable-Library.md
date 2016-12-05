This library was written Sora574, and is available on this forum thread:
http://textadventures.co.uk/forum/samples/topic/3515/stackable-library

I am posting it here to hopefully make it easier to find, and to give a quick guide about how to use it.

The point of the library is to keep the player's inventory manageable; all items of a certain type are lumped together as a single item, with a number to indicate how many the player has.

## Basic Set-up

Download the library from the first post in the thread linked above, and then [add it](https://github.com/ThePix/quest/wiki/Using-Libraries) to your game.

In the `start` script of the game object, add this line:
```
enable_stacking
```


## Set up a stack

There are two parts to a stack; a main object, which does all the work, and all the other objects that just reference the main object. We will set up a stack of books. It does not matter which is the main object; the player does not have to pick it up first or indeed ever have to see it.

### Set up the main object

For the main object, go to the _Stackable_ tab, and set it to be "Main object of a stack". Give a _Name of stack_, in this case "Books". For the questions, we can put in "Which book?" in both cases, and for the verbs, delete "Use" and add "Read".

### Set up member objects

For each of the other objects in this stack, , go to the _Stackable_ tab, and set it to be "Member of a stack". For the _Main stack object_ select the object we set up as the main object.

## Try it out

That is all there is to it. Go in to the game, and try it out.