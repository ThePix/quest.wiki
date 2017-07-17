This site comprises tutorials and libraries written by me for Quest 5. Since I starting this site, I have become responsible for the updating of Quest and the official Quest documentation, so there is some stuff repeated, and some material from here will probably disappear and reappear over there. Ultimately this will site will have libraries and guides for using them, plus the more advanced guides.

This site is, as of 17/Jul/17, orientated to Quest 5.7, which is the latest version, and more-or-less the web version of Quest (there are some bugs being worked out). Much will also apply to earlier versions, but no guarantee. Many of the changes in 5.7 were to make things easier, and I intend to exploit that whereever I can!

## Quest

Quest is software designed for creating and playing text adventures, and its main site is here:

http://textadventures.co.uk/

If you are just starting with Quest, you are best starting with the official tutorial, which is here:

http://docs.textadventures.co.uk/quest/tutorial/

## Contents

[Some foundations](#foundations)

[General tutorials](#general)

[Commands (And Verbs)](#commands)

[Specific tutorials](#specific)

[Libraries](#libraries)

[User Interface](#ui)

[Images](#images)


## <a name="foundations"></a>Some Foundations

[On-line vs Off-line editor](https://github.com/ThePix/quest/wiki/On-line-vs-Off-line-Editor): There are limitations to using the on-line editor; this explains them.

[Using Libraries](https://github.com/ThePix/quest/wiki/Using-Libraries): Adding custom libraries to your game is a simple way to quickly add new features. Sadly, not possible in using the on-line editor.

[How to copy-and-paste code](https://github.com/ThePix/quest/wiki/How-to-Copy-and-Paste-Code): If you want to use Quest properly, you need to know how to copy-and-paste code, even if the code itself means absolutely nothing to you.

[Overriding Functions](https://github.com/ThePix/quest/wiki/Overriding-Functions): Overriding functions is a technique you need to properly use several libraries (not applicable to the on-line editor).

[Publishing your game](https://github.com/ThePix/quest/wiki/Publishing-Quest-games-(inc.-size-limitations)): How to make your game available to the public.

## <a name="general"></a>General Tutorials

How to do things like names and functions that apply to systems across most game.

[Names and Aliases and ...](https://github.com/ThePix/quest/wiki/Names-and-aliases-and-...): The differences between the different types of names for objects and when to use them.

[Using Functions](https://github.com/ThePix/quest/wiki/Using-and-Creating-Functions): Describes how to both use functions and how to create your own.

[Writing Code](https://github.com/ThePix/quest/wiki/Writing-Code): A brief introduction to some of the concepts.

[Change Scripts](https://github.com/ThePix/quest/wiki/Using-Change-Scripts): Change scripts fire when the attribute they are tracking changes.

[Object Types](https://github.com/ThePix/quest/wiki/Using-Object-Types): Types are a good way to give the same properties to a set of similar objects.

[Types and Tabs](https://github.com/ThePix/quest/wiki/Using-Tabs-and-Types): Setting up tabs in a library can make it easier to add custom attributes to a set of similar objects.


## <a name="commands"></a>Commands (And Verbs)

[Using Verbs](https://github.com/ThePix/quest/wiki/Using-Verbs): Verbs are kind of an alternative to commands, and are easier to use if the command refers to a specific object or set of objects.

[Display and Inventory Verbs](https://github.com/ThePix/quest/wiki/Using-Display-and-Inventory-Verbs-Successfully): These are the commands displayed with you click on an object in the right pane or on its hyperlink. A good game should show only those that are applicable.

[Complex Commands](https://github.com/ThePix/quest/wiki/Using-Complex-Commands): How to create a command that uses two (or more?) objects.

[Commands with Unusual Scope](https://github.com/ThePix/quest/wiki/Commands-with-unusual-scopes): Quest looks for objects in the current room and player inventory, but occasionally you want a command to refer to an object in another location.

[Pattern Matching](https://github.com/ThePix/quest/wiki/Pattern-Matching-with-Regular-Expressions): How does Quest match commands and how can you use regular expressions?


## <a name="specific"></a>Specific Tutorials

How to set up specific systems for your game.

[Dynamic Descriptions](https://github.com/ThePix/quest/wiki/Handling-Dynamic-Descriptions): How to create room descriptions that change to reflect how the game has progressed

[Keys and Locks](https://github.com/ThePix/quest/wiki/Keys-and-Locks): How to lock chests and doors.

[Light and Dark](https://github.com/ThePix/quest/wiki/Handling-Light-and-Dark): How to use the built-in light and darkness system in Quest.

[Water](https://github.com/ThePix/quest/wiki/Handling-Water): How to handle water.

[Keeping Score](https://github.com/ThePix/quest/wiki/Keeping-Score): How to keep score (and learn about status attributes too).

[ASK ... ABOUT ...](https://github.com/ThePix/quest/wiki/ASK-...-ABOUT-...): Using and enhancing the built-in ASK command.

[Transit System](https://github.com/ThePix/quest/wiki/Transit-System): A simple way to move the player to different zones.

[Keeping a Journal](https://github.com/ThePix/quest/wiki/Keeping-a-Journal): How to give the player a journal that both she and the game can write in.

[Followers](https://github.com/ThePix/quest/wiki/Followers): How to have one or more characters follow the player.

[Ask a Question](https://github.com/ThePix/quest/wiki/Ask-a-Question): How to the player an open-ended question, such a riddle.

[More Options for DROP](https://github.com/ThePix/quest/wiki/More-Options-For-DROP): Dropping items in some locations could result in them ending up elsewhere.

[Enhanced Wait](https://github.com/ThePix/quest/wiki/Enhanced-Waiting): Allow the player to wait an arbitrary number of turns, but interrupt the waiting if necessary.

[Computer system](https://github.com/ThePix/quest/wiki/Modelling-a-computer-system): Modelling a computer interface that is navigated by selecting from a menu.

[Cheating](https://github.com/ThePix/quest/wiki/Cheating): Creating a CHEAT command to make debugging easier.

[Getting Input from the Player inside a Loop](https://github.com/ThePix/quest/wiki/Getting-Input-from-the-Player-inside-a-Loop): Asking the player a series of questions inside a `for`, `foreach` or `while` loop is not as straightforward as you might think.


## <a name="libraries"></a>Libraries

For more complicated systems, no need to re-invent the wheel, just use a library. Each of these is a tutorial, which will explain what you can do and how to do it, with a link to the library itself.

NOTE: _If using the on-line editor you will be unable to add custom libraries._

NOTE: _Some of these are now part of Quest 5.7, which is currently in beta-testing._

[Annotation Library](https://github.com/ThePix/quest/wiki/Annotation-Library): Adds a _Notes_ tab to room where you can store comments that the player will not see. This is included in Quest 5.7.

[Clock Library](https://github.com/ThePix/quest/wiki/Clock-Library): This allows you to track and display time in your game. Time advances with each turn, rather than in real time. For advanced users, you can also schedule events.

[Clothing Library](https://github.com/ThePix/quest/wiki/Clothing-Library): An updated version of the wearables library that should handler all your clothing needs. This is included in Quest 5.7.

[CombatLib](https://github.com/ThePix/quest/wiki/CombatLib): A comprehensive library for magic and melee in a fantasy RPG. A series of tutorials will take you through how to create your own monsters, spells and equipment.

[Conversation Library](https://github.com/ThePix/quest/wiki/Conversations:-Library): Build dynamic conversations for your NPCs. Now you can also add consultables (computers, encyclopedeas, etc.) to your game.

[Lift Library](https://github.com/ThePix/quest/wiki/Lift-Library): A system where the player enters a room and presses a button to move the room to a new location.

[Liquid Library](https://github.com/ThePix/quest/wiki/Liquid-Library): Allows you to handle liquids in your game, with the capability for them to be mixed to produce new liquids.

[Quest Library](https://github.com/ThePix/quest/wiki/Quest-Library): A way to track quests in Quest.

[Save and Load](https://github.com/ThePix/quest/wiki/Save-and-Load-Library): An alternative save/load system.

[Second Inventory Pane](https://github.com/ThePix/quest/wiki/Second-Inventory-Library): Add a second inventory pane to your game (for spells, for example).

[Shipwide Library](https://github.com/ThePix/quest/wiki/Library:-Port-and-starboard): Changes all the compass directions, to ship-style directions, port, starboard, forward and aft.

[Shop Library](https://github.com/ThePix/quest/wiki/Shop-Library): Allow the player to buy and sell goods.

[Stack Library](https://github.com/ThePix/quest/wiki/StackLib): Have items stack in the player's inventory pane.

[TextProcessorPlus](https://github.com/ThePix/quest/wiki/Library:-Text-Processor-Plus): Added functionality for the built-in text processor, including colour, popups and support for clothing. This is included in Quest 5.7.



## <a name="ui"></a>The User Interface (UI)

Quest allows you to make all sorts of changes to the user interface. Some changes can be made on the _Display_ and _Interface_ tabs of the game object, but there is a huge amount you can do besides that, using code.

NOTE: _You can experiment with this on-line, but as the_ InitUserInterface _function cannot be overridden in the on-line editor, most changes to the interface will disappear when the player loads a saved game._

[UI Part 01: Basics](https://github.com/ThePix/quest/wiki/UI-Part-01:-Basics): The basics of using code to change the interface.

[UI Part 02: HTML elements and CSS attributes](https://github.com/ThePix/quest/wiki/UI-Part-02:-HTML-elements-and-CSS-attributes): A selection CSS attributes and the values they take.

[UI Part 03: Fonts](https://github.com/ThePix/quest/wiki/UI-Part-03:-Fonts): Special considerations if using multiple fonts.

[UI Part 04: Various Tricks](https://github.com/ThePix/quest/wiki/UI-Part-04:-Various-Tricks): How to move the panes around, change some of the more obstinate elements, and other tricks.

[UI Part 05: Where and When To Do Stuff](https://github.com/ThePix/quest/wiki/UI-Part-05:-Where-and-When-To-Do-Stuff): A note about when the code needs to go to ensure your game looks the same when a saved game is loaded.

[Advanced UI Part 01: Concepts](https://github.com/ThePix/quest/wiki/Advanced-UI-Part-01:-Concepts): Understanding how Quest handles the display.

[Advanced UI Part 02: New Status Pane](https://github.com/ThePix/quest/wiki/Advanced-UI-Part-02:-New-Status-Pane): Adding a new feature that can be updated from your game, including an indicator.

[Advanced UI Part 03: New Button Pane](https://github.com/ThePix/quest/wiki/Advanced-UI-Part-03:-New-Button-Pane): Adding a feature the player can click to make something happen in the game world.

[Advanced UI Part 04: Dialogue Panels](https://github.com/ThePix/quest/wiki/Advanced-UI-Part-04:-Dialogue-Panels): Adding a dialogue panel suitable for character creation to your game.

[Advanced UI Part 05: Enhanced Compass Pane](https://github.com/ThePix/quest/wiki/Advanced-UI-Part-05:-Enhanced-Compass-Pane): Instead of putting buttons in a new pane, add them to the compass pane!

## <a name="images"></a>Images

[Images Part 01: Basic techniques](https://github.com/ThePix/quest/wiki/Images-Part-01:-Basic-techniques): Aligning images, transparency, overlapping...

[Images Part 02: Creating images on the fly](https://github.com/ThePix/quest/wiki/Images-Part-02:-Creating-images-on-the-fly): Use SVG to generate images in Quest code.