NOTE: _This page is currently a work in progress!_

NOTE: _This is not applicable to the on-line editor, which does not support custom libraries._

NOTE: _This version is for Quest 5.7, which is currently in beta-testing._

There are several approaches to conversations in interactive fiction, and Quest can handle most without a problem.

This page is about one specific approach, using dynamic menus. I wrote a library for this some years ago, and it has proved to be one of the most popular. You can download the latest version here (see [here](https://github.com/ThePix/quest/wiki/Using-Libraries) for how to add a library to your game):

[ConvLib](https://github.com/ThePix/quest/blob/master/ConvLib.aslx)


## An Example

Let us suppose we have a character called Mary, and we want the player to talk to her about a recent murder, and as the conversation progresses, the choice of topics will change. If the player accuses Mary of the murder, Mary will refuse to say any more, but if asked about what she was doing, she might reveal some vital clue.


## Getting Started

Once you have included the library in your game, the first thing we  need is someone to talk to, so create an object, call it Mary, and set it to be a "Female character (named)". Then go to the Conversation tab, and set her to be "Character". We will ignore everything else on that tab for now.

We will start by giving Mary two topics. The player can ask what she was doing the previous evening, and how well she knew Dr Black. Each topic is an object, and needs to be inside Mary. Right click Mary, and select "Add object". Give the object a suitable name (I like to start with the character name, so perhaps "mary alibi"), then select Mary from the dropdown box, and click Okay.

On the _Setup_ tab, type in the Alias box type in what the player will see as a menu choice, perhaps: "Where were you last night?". Quest prior to version 5.7 cannot cope with apostrophes or quotes in menu choices, so make sure what you type here does not include either!

Now go to the _Conversation_ tab, set it to be a "Starting Conversation Topic", and type stuff in the conversation box. Let us say, for example, that Mary says that she was playing pool with Clive.

Do the same to create a topic allowing the player to ask how well she knows the doctor.

Then go into the game, and see what happens. You should find that when you talk to Mary you are presented with a menu, and can make a selection. If you talk a second time, the one you have already used has gone from the menu.


## Follow-on Topics

Often a subject will open up new topics. For example, if Mary's alibi was that she was playing pool with Clive, the player may want to ask more about that.

Create a new topic as you did before, say "mary playing pool", but this time set it to be a "Conversation Topic" instead of a "Starting Conversation Topic". Put in some suitable dialogue.

Now go back to the "mary alibi" topic, and in the section above the conversation, click the Add button. Now type in the name of the topic you just created (you need to get this exactly right).

Go in game, and you can see a dynamic conversation, with topics getting added to and removed from the list.

The player might want to find Clive and ask him about the alibi too. It works just the same. You will need to create a new character, Clive, and give him a topic, let us say "clive playing pool". Now go back to Mary, and add a new follow-on topic there, called "clive playing pool"; it should appear in the list under "mary playing pool". When the player sees the alibi topic, both these new topics will become available, one for Mary and one for Clive.


## Introductions

Before you start interrogating Mary, perhaps you should introduce yourself? Go to Mary's Conversation tab, and type an introduction in the greeting box. This will appear before the rest of the text the first time the player talks to her.


## Room Specific Topics

You can create a conversation topic in a room. If it starts with the character's name, then it will get added to menu of topic choices. The usual rules about starting topics apply.

Topics are flagged as not visible, so will not appear in room descriptions.

This does mean that in theory you could put all your topics in rooms rather than in the appropriate character, and that would work, as long as they never move around. Personally, I think it is better to keep them connected to the character as much as possible.


## Adding more topics

Often you will want new topics for a character to became available as a result of the player seeing or doing something. Use the `ShowTopic` function to do this.

The corresponding `HideTopic` function can be used to hide a topic that is no longer available.


## Repeating topics

By default, topics are hidden after they are seen, but you can stop that for a specific topic by unticking the "Automatically hide" checkbox.

Sometimes you might want a topic to keep appearing in the list. Perhaps the character has asked for some item, and the player can use this topic to give it to her. The player can keep picking the topic, but it only disappears once the item is handed over.


## Animals and gags

If either the player or the character cannot speak for some reason, you can add a string to the relevant one called "gagstring". If the player attempts to talk, this message will be displayed instead.
```
  player.gagstring = "You can't talk now; your mouth is full of gob-stoppers!"
```
Set the attribute to null to allow conversation again.
```
  player.gagstring = null
```
In previous versions you could flag a character as an animal. The current version has a function called PlayerCannotTalkTo, which can be used to stop the player talking in some situations, and we will set it up to do the same. The function takes a single parameter, an object called "char", and returns a Boolean.

Click [here](Overriding-Functions) for how to over-ride a function.

Paste in this code:


    if (GetBoolean(char, "animal") and not GetBoolean(game.pov, "talktoanimals")) {
      msg ("You spend a few minutes talking to " + GetDisplayName(object) + ", but something seems to be missing from the conversation... like any indication the creature understands a word you say.")
      return (true)
    }
    return (false)

If you are writing your own custom function, it will need to test for any situation where the player cannot speak, and it that is the case, it must give a message saying why, and then return `true`. Otherwise, it should just return `false`.

To get the code above to work, you should flag every animal by giving it an "animal" attribute set to `true`. If the player has some special effect that allows her to talk to animals, set "talktoanimals" on the player to true.


## Active Conversations

There is an "active conversation" option for characters. If selected, the conversation automatically continues, if there are still options available (rather than the player typing TALK TO... again). There is also a "force conversation" option; if selected the player will _have_ to select a conversation option before moving on (by default the player can choose to ignore the list of options and do something else). Note that if both options are selected, and you have topics that do not disappear after they are used, the player could get stuck in a loop, so be careful!


## Scripts

Your conversations can run scripts too. When a topic is select, the text is displayed first, and the script is then run, if there is one. This is useful when you want the topic to trigger something, perhaps to have a character start (or stop) following the player.


## Consultables

A new feature is the "consultable" type. Use this for encyclopedias and computers that the player can use to look stuff up on.

Topics are set up exactly as with conversations. In this case you probably want to untick the "Automatically hide" checkbox for each one.

At its simplest, that is all there is to it, however, you might want to change the "consult" script to fit your system, for example to check if the computer is turned on and connected to the internet. 

Go to the object's Attributes tab, and find _consult_ (it will be in grey). Click on _Make editable copy_, and then you can modify it as you wish.

The important bit is this line, which will handle the topics:
```
  Converse(this, "Consult ")
```
However, you may want to test first that the computer is switched on for example (the keyword _this_ refers to the object the script is attached to, by the way).
```
  if (not this.switchedon) {
    msg("You wonder if you should turn on the computer to use it.")
  }
  else {
    Converse(this, "Consult ")
  }
```

## Display and Hidden

Behind the scenes, each topic has two flags controlling whether it will appear in the menu list or not, display and hidden. The topic will only get show if display is true and hidden is false. Any other combination and it will not appear.

What this means is that if you set a topic to be hidden, and later set it to be displayed, the hidden will take priority, and it will stay hidden.

To get a topic to display, use the `ShowTopic` function. To hide it, use `HideTopic`.
```
  ShowTopic(topic)

  HideTopic(topic) 
```
Hiding topics is useful when a player's actions stops that being an option. For example, if the player has to choose between two option, each option should hide the other one in the script section.


## Tracking status

Setting something to be a _Character_ will automatically give it an integer attribute called _state_, set to zero. This is not used by the conversation system, but can be useful for you when you are tracking the state of a character.

Every topic has an integer attribute called _count_, set to zero. This will be increased by one each time the topic is seen, so gives a quick way to check if the player has seen it yet.


## Testing

There is a function called TopicTest that will do some basic testing. You can add it to game.start to check your game; it will flag any obvious issues.

* Topics without aliases

* Topics that try to display new topics that do not exist

Delete it from game.start before publishing!


## Alternative Topic Placement

Rather than having the topics inside the character, you can create a new room, and put them all in there. The new room must be named exactly the same, but with "_topics" appended. You may find this more convenient, especially if the character is carrying several items anyway.

Note that you cannot have some topics in the character and some in the topics object. However, you can use one for one character and the other for another.


## Topics That Expire

There is a time and place for everything, and what may be a witty retort on moment is a sad and bitter comment ten minutes later. To have topics expire, you must set up a turn script, and have it call `IncConvTime` (no parameters).

For topics, tick the checkbox to have it expire, and then put the number of turns it will be until it disappears.


## More customisation

Various functions and templates can be [overriden](https://github.com/ThePix/quest/wiki/Overriding-Functions) (i.e., you create your own version of them in your game), to further customise the library.

These are the dynamic templates it uses:
```
	<dynamictemplate name="NoSpeakTopics">"You wonder what you can talk to " + GetDisplayName(object) + " about..."</dynamictemplate>
	<dynamictemplate name="NoConsultTopics">"You wonder what you can look up with " + GetDisplayName(object) + "."</dynamictemplate>
```

**AddExtraTopics** You can use this as a way to add extra topics, for example if you want all your characters to have some standard topics, add them this way.
```
  <function name="AddExtraTopics" parameters="c, topics">
  </function>
```
  
**AfterTopicEvent** Override this to have something happen after each exchange.
```
  <function name="AfterTopicEvent">
  </function>
```

**P** Generally I recommend meaningful names for functions; in this instance I am copying the name of a print function in Ruby.

This gets called only when the action is successful; for text that is part of the narrative. You can override this in your own code to flag that a command was successful or to display narrative text differently to meta text.
```
  <function name="P" parameters="s">
    msg(s)
  </function>
```

## Reactions

You can bring characters to life more by having them react to what the player is doing. A character's reactions are like a mini-script, and have to be formatted exactly to work. It is not trivial, and for this reason must first be activated. Go to the _Attributes_ tab of the game object, create a new Boolean attribute called "showreactions" and set it to true.

You should now find that characters have a _Reactions_ tab, with a big text area.

Each character can have a set of reactions. Each reaction will fire only once in a game, and will fire the first time the reaction's condition is true AND the character is in the same room as the player. A character will only ever have one reaction in any turn.

Each reaction is described by four or more lines, composed thus:

1. The first line must be a @ on a line on its own; this indicates the start of the reaction.

2. The second line is the name of the reaction. You can give a set of reactions the same name; only one will ever be used.

3. Third is the condition. The condition should be standard Quest code that will evaluate to true or false (you can use "this" as normal to refer to the character).

4. The four and all subsequent lines are "what will happen". You can use these to change the game world (to a limited extent) and to display text. These  lines can be of various types, depending on the first character, however, most text (anything beginning with a letter or number) will be printed directly to screen.

If the line starts ~ then the rest of the line should be the name of another reaction for this character; that reaction will be removed along with this one.

If the line starts with &, then a script is run. The line should be in the format:

> & mary excitedscript

You can use "this" to stand in for the character the reaction is attached to.

> & this excitedscript

If the line starts with =, + or - then the given attribute is set to, incremented or decremented by the given amount. As before, "this" is supported. You can use strings with =, but + and - are restricted to ints.

Here is an example, with five reactions. The first will fire immediately, and is just text. The second will fire when the player is wearing a plain hat, and the third when wearing a fancy hat. However, the third will delete the second, so if the plain puts on the fancy hat first, the second reaction will never be seen. The last two have the same name, so only one will ever fire.

```
@
greeting
true
'Hi!' says Mary

@
plain hat
# ghhjhj
plain_hat.worn
'Oh, you are wearing a hat,' says Mary.
& this testscript

@
fancy hat
fancy_hat.worn
'Wow, what a fancy hat,' says Mary.
~ plain hat

@
trophy
player.won_competition and trophy.parent = player
'Cool trophy,' says Mary.

@
trophy
player.won_competition
'Hey I heard you won the completion,' says Mary.
= this alias "Happy Mary"
+ Mary happiness 5
```

