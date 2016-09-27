NOTE: _This page is currently a work in progress!_

NOTE: _This is not applicable to the on-line editor, which does not support custom libraries._

There are several approaches to conversations in interactive fiction, and Quest can handle most without a problem.

This page is about one specific approach, using dynamic menus. I wrote a library for this some years ago, and it has proved to be one of the most popular. You can download the latest version here (see [here](https://github.com/ThePix/quest/wiki/Using-Libraries) for how to add a library to your game):

[ConvLib](https://github.com/ThePix/quest/blob/master/ConvLib.aslx)


## An Example

Let us suppose we have a character called Mary, and we want the player to talk to her about a recent murder, and as the conversation progresses, the choice of topics will change. If the player accuses Mary of the murder, Mary will refuse to say any more, but if asked about what she was doing, she might reveal some vital clue.


## Getting Started

Once you have included the library in your game, the first thing we  need is someone to talk to, so create an object, call it Mary, and set it to be a "Female character (named)". Then go to the Conversation tab, and set her to be "Character". We will ignore everything else on that tab for now.

We will start by giving Mary two topics. The player can ask what she was doing the previous evening, and how well she knew Dr Black. Each topic is an object, and needs to be inside Mary. Right click Mary, and select "Add object". Give the object a suitable name (I like to start with the character name, so perhaps "mary alibi"), then select Mary from the dropdown box, and click Okay.

On the Setup tab, type in the Alias box type in what the player will see as a menu choice, perhaps: "Where were you last night?". Quest cannot cope with apostrophes or quotes in menu choices, so make sure what you type here does not include either!

Now go to the Conversation tab, set it to be a "Starting Conversation Topic", and type stuff in the conversation box. Let us say, for example, that Mary says that she was playing pool with Clive.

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


## Repeating topics

By default, topics are hidden after they are seen, but you can stop that for a specific topic by unticking the "Automatically hide" checkbox.

Sometimes you might want a topic to keep appearing in the list. Perhaps the character has asked for some item, and the player can use this topic to give it to her. The player can keep picking the topic, but it only disappears once the item is handed over.


## Animals and gags

You can flag a character as an animal, by ticking "Can only talk with this character if player.talktoanimals is true". As the text says, the player will only be able to converse if the flag player.talktoanimals is true.

If either the player or the character cannot speak for some reason, you can add a string to the relevant one called "gagstring". If the player attempts to talk, this message will be displayed instead.
```
  player.gagstring = "You can't talk now; your mouth is full of gob-stoppers!"
```

## Active Conversations

There is an "active conversation" option for characters. If selected, the conversation automatically continues, if there are still options available (rather than the player typing TALK TO... again). There is also a "force conversation" option; if selected the player will _have_ to select a conversation option before moving on (by default the player can choose to ignore the list of options and do something else). Note that if both options are selected, and you have topics that do not disappear after they are used, the player could get stuck in a loop, so be careful!


## Scripts

Your conversations can run scripts too. When a topic is select, the text is displayed first, and the script is then run, if there is one. This is useful when you want the topic to trigger something, perhaps to have a character start (or stop) following the player.


## Consultables

A new feature is the "consultable" type. Use this for encyclopedias and computers that the player can use to look stuff up on.

Topics are set up exactly as with conversations. In this case you probably want to untick the "Automatically hide" checkbox for each one.

At its simplest, that is all there is to, however, you might want to change the "consult" script to fit your system, for example to check if the computer is turned on and connected to the internet. 

Go to the object's Attributes tab, and find _consult_ (it will be in grey). Click on _Make editable copy_, and then you can modify it as you wish.

The important bit is this line, which will handle the topics:
```
  Converse(this, "Consult ")
```
However, you may want to test first that the computer is switched on for example (the keyword _this_ refers to the object the script is attached to, by the way).
```
  if (not this.switchedon) {
    msg("You wonder if you should turn o the computer to use it.")
  }
  else {
    Converse(this, "Consult ")
  }
```

## Display and Hidden

Behind the scenes, each topic has two flags controlling whether it will appear in the menu list or not, display and hidden. The topic will only get show if display is true and hidden is false. Any other combination and it will not appear.

What this means is that if you set a topic to be hidden, and later set it to be displayed, the hidden will take priority, and it will stay hidden.

To get a topic to display, use its "show" script. To hide it, use the "hide script.
```
  do(topic, "show")

  do(topic, "hide") 
```
Hiding topics is useful when a player's actions stops that being an option. For example, if the player has to choose between two option, each option should hide the other one in the script section.


## Tracking status

Setting something to be a _Character_ will automatically give is an integer attribute called _state_, set to zero. This is not used by the conversation system, but can be useful for you when you are tracking the state of a character.

Every topic has an integer attribute called _count_, set to zero. This will be increased by one each time the topic is seen, so gives a quick way to check if the player has seen it yet.


## Testing

There is a function called TopicTest that will do some basic testing. You can add it to game.start to check your game; it will flag any obvious issues.

* Topics without aliases

* Topics with apostophes or quotes in the alias

* Topics that try to display new topics that do not exist

Delete it from game.start before publishing!


## Alternative Topic Placement

Rather than having the topics inside the character, you can create a new room, and put them all in there. The new room must be named exavtly the same, but with "_topics" appended. You may find this more convenient, especially if the character is carrying several items anyway.

Note that you cannot have some topics in the character and some in the topics object. However, you can use one for one character and the other for another.


## More customisation

Various functions and templates can be [overriden](https://github.com/ThePix/quest/wiki/Overriding-Functions) (i.e., you create your own version of them in your game), to further customise the library.

These are the dynamic templates it uses:
```
	<dynamictemplate name="NoSpeakTopics">"You wonder what you can talk to " + GetDisplayName(object) + " about..."</dynamictemplate>
	<dynamictemplate name="NoConsultTopics">"You wonder what you can look up with " + GetDisplayName(object) + "."</dynamictemplate>
	<dynamictemplate name="CannotTalkToAnimals">"You spend a few minutes talking to " + GetDisplayName(object) + ", but something seems to be missing from the conversation... like any indication the creature understands a word you say."</dynamictemplate>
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

