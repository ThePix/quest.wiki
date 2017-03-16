Note: _This is a work in progress, and some tidying up is required!_

## Session has ended

When playing games on the TextAdventures web site, you may see a message that your session has ended. This happens if the server has not heard from you for a while. It is a necessary function of the server, as people on the web site do not tell us when they are leaving the site, they just go! If sessions did not time out, the server would be remembering millions of sessions.

So this is a necessary evil, and the best you can do is warn players, and advise them to either log in so they can save their progress or to download your game and use the off-line version.


## Hosting games

It is possible to host Quest games yourself, but not easy, to say the least (and I do not know the details). You will need to download the web player from Github, and upload it to your own site (and servers will almost certainly charge you for the privilege).

An alternative is to link to TextAdventures from your web page. You can either link to the web page on TextAdventurers, which would allow users to comment, review and reload saved game; or you can link to the game itself, which would appear to be running on your web site.

If you just want to host the game file, to be downloaded and played off-line, this is simply a case of uploading the .quest file to your site, and providing a link to it.


## Copyright

If you publish your game on the TextAdventures web site, you will be asked to confirm that you are not breaching copyright laws.

Copyright automatically covers any creative work. This means you already own the copyright to your game. However, if you got an image (whether artwork or photograph) from another website, someone else probably owns the copyright, and it is likely you will not have permission to use it.

That said, a good source of copyright-free images is Wikipedia:
https://commons.wikimedia.org/wiki/Main_Page

And from that, artists by genre:
https://commons.wikimedia.org/wiki/Category:Artists_by_genre

For both music and images, Eric Matyas has kindly offered a library of over 900 works (just be sure to credit him):
http://soundimage.org/

### Fanfiction

So what about fanfiction? This is rather a grey area. Technically, the creator of a book or movie owns the copyright, and no one is allowed to publish fanfiction. In practice, many authors turn a blind eye, perhaps happy for the attention and publicity, or just to thank their fans. Some authors, for example JK Rowling, have gone one step further, and given a blanket permission for fanfiction, as long as you are not making money from it.

### Credit

If you do use someone else's work, whether text, image or sound, and whether it is copyright or not, give credit to him or her (as well as anyone else who has helped of course).

### See also

The IfComp rule with regards to copyright:
https://ifcomp.org/about/copyright

Notes on "transformative work"
http://www.transformativeworks.org/10-fair-use-misconceptions/


## Multiplayer

It is possible to create multiplayer games. You will need to find your own server to run `Node.js`, and some experience of networking is required.
http://textadventures.co.uk/forum/samples/topic/4013/online-multiplayer-w-node-js

Note that this is not well supported, and I am not aware of anyone actually using it. You are pretty much on your own here!


## Making money from your game

Firstly, do not expect to get rich, whatever you do.

I have no experience of this, but a starting point is [this thread](http://textadventures.co.uk/forum/quest/topic/0pxjjixixkkta8hlbh4c2a/can-i-make-money-for-my-work).


## Get an error opening any game in Quest
```
Sorry an error has occurred in quest:

System.InvalidOperationException: An error occurred while creating the form. For more information, see Exception.InnerException. 
...
```

Follow these steps:

1. Run "regedit" (e.g. press the Windows key and then hit "R" and then type "regedit" in the box that pops up.) If it asks to be able to make changes to the system, say "yes".

1. Under Computer in the tree on the left, look for HKEY_CURRENT_USER and open that folder.

1. Look for SOFTWARE under that and open the folder.

1. Search down for Quest under that and open the folder.

1. As this is the PlayBrowser, the key you care about is the one named "Recent". (If it were the EditBrowser one in the callback, you would have to focus on the EditorRecent key.)

1. Simply delete the Recent key (right-click on the word "Recent" and then choose "Delete" from the popup menu. Choose yes to confirm).

Note that when you open Quest, the "recent" list on the Play tab will be empty until you begin playing games anew. 

## Trouble-shooting common problems

### Room description appears twice

This can happen if you move the player in script on the room. Say you want to turn a player back from an exit. You might think it is a good to set up the script that runs on the destination room so it moves the player back to the original room. What happens is that the player is moved twice, and so Quest thinks it has to show the room description twice - and to add to the confusion, it does it for the current room, which will be where the player ends up.

The solution is to avoid moving the player on any of the built-in room scripts. In the example above, the script should be on the exit that goes to the destination, without moving the player at all.