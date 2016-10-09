A very simple library that adds a new tab, _Notes_, to your rooms, with a single text area.

[AnnotationLib](https://github.com/ThePix/quest/blob/master/AnnotationLib.aslx)

What is the point? To store comments about the game. This has no effect on the player's experience whatsoever, but it does mean you can write down what is supposed to happen, or what you plan to have happen, right in the editor, where you can find it in three months when you are trying to remember what it was you were doing.

Why annotate rooms but not objects? Mainly because objects have enough going on, and have seven tabs by default, up to twelve with the built-in features and even more from custom libraries. Also, there wll probably be rather fewer rooms in your game and you will find it easier to find comments if you know they are restricted to rooms. Objects all belong to rooms, so notes about objects can go into the room they belong to.

What you put in the notes is, of course, up to you, but I suggest any `object.attribute` that has significance across the game should be noted.

Also, anything outstanding. If you flag all your outstanding actions wityh "TODO", before publishing you could do a search of the fill code and see if any "TODO"s are still there.