For historical reasons, adventure games are nearly always written in the second person, present tense:

> You are in a large cave. You can see a lake.

The very first one was done like that, and pretty much everyone since that has copied that. Meanwhile, in linear fiction, virtually all books are written in the past tense, and the majority in the third person, with the first person a rather distance second.

> Mary was in a large cave. She could see a lake.

This library files allows you to change Quest so it uses the third person, past tense.

[Third Person, Past Tense](https://github.com/ThePix/quest/blob/master/third_past.aslx)


Setting up the library
----------

After you have added the library file to your game, you need to go into full code view (from the _Tools_ menu), and move the library up one line. The top of the file will look a bit like this:

```
<!--Saved by Quest 5.8.6737.23645-->
<asl version="580">
  <include ref="English.aslx" />
  <include ref="Core.aslx" />
  <include ref="third_past.aslx" />
```

You need to cut the line with the library out, and insert it one line higher:

```
<!--Saved by Quest 5.8.6737.23645-->
<asl version="580">
  <include ref="English.aslx" />
  <include ref="third_past.aslx" />
  <include ref="Core.aslx" />
```

This is because templates need to be loaded before they are used, and Quest applies templates when a file is loaded  (as opposed to dynamic templates that are used when the game is run), so you need the templates in the Third Person, Past Tense library to get loaded before Quest loads every in Core.aslx (and any other libraries you have).

Save your game, then close it and re-open it, to get the templates properly working.


Setting up the player
---------------------

You also need to set up the player object. Go to the _Player_ tab, and add entries for "Alias", "Gender", "Article" and "Possessive" (note that these all appear on the _Setup_ tab too - changing them there will have no effect).

If you have more than one player object, you need to do this for each. 


Custom Libraries
---------------

If you use other custom libraries you may need to take some action to convert them. This is just like converting to another language, and how easy that is will depend on the library. For the ones I have created, this page gives some help:

[Language support for libraries](https://github.com/ThePix/quest/wiki/Language-support-for-libraries)