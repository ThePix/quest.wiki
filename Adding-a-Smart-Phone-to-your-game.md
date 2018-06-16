Let's add a smart phone to our game!

_Note:_ I think you will need Quest 5.8 for the command to call people to work.

This is going to use [ConvLib](https://github.com/ThePix/quest/wiki/Library:-Conversations), and I am going to assume you already have that installed because... why wouldn't you?

There are several parts to this, because phones are used for so much. There is some code you can paste into your game at the end, but it would be a good idea to at least read through this, as you will need to do some bits yourself.

## Looking things up

This is easy, it is a part of ConvLib. Create you phone object, and on the _Conversation_ tab, select "Consultable". You can now add conversation topics to the phone just as you would a character.

You might want to think of these as apps on the phone.

## Calling people

Apparently phones can be used to talk to people...

Create a new command, and give it this pattern:

> phone #object#;call #object#

Usually Quest will try to match the object to something present, which is not much use for a phone. However, we are going to give the player an object list called "contacts", and have Quest match objects there instead. To do that, just type "contacts" into the scope box.

Then paste in this code:

```
if (not phone.parent = player) {
  msg ("You will need your phone to do that.")
}
else if (not DoesInherit(object, "talkingchar")) {
  msg ("Why are you trying to phone " + GetDisplayName(object) + "?")
}
else if (object.parent = player.parent) {
  msg ("Why are you trying to phone " + GetDisplayName(object) + " when " + object.gender + " is right here with you?")
}
else if (GetBoolean(object, "noreply")) {
  msg ("You phone " + GetDisplayName(object) + ", but there is no reply.")
}
else {
  do (object, "speak")
}
```

This checks the player is holding their phone, then that the object the player has typed is a character, and then that the character is not in the same room. If all okay, it then just uses the "speak" verb as usual.

Note that you can set "noreply" to true for a character to have them not reply.

## Contacts

So now we need a list of contacts. You cannot add object lists on the _Attributes_ tab, so we will do it in the game start script. That will allow us to add some contacts too.

```
player.contacts = NewObjectList()
list add (player.contacts, mary)
list add (player.contacts, boris)
```

Of course, that is something you can look up on your phone, so we will do this as a topic. Create an object inside the phone, perhaps called "phone_contacts", and give it an alias, "Contacts". On the _Conversation_ tab, set it to be a starting conversation, and untick the "Automatically hide after showing" box. For the conversation, put in something like:

> You look at your contacts.

Then below that, paste in this code:

```
foreach (o, player.contacts) {
  msg("- " + o.alias)
}
```

## Contacts, 2

You might want to tell the player who these contacts are. If she sees Mary and Boris in the list, she will wonder what relationship there is to the player-character. What we can do is add another attribute to handle that. To help keep things straight (i.e., the two attributes consistent), we will add contacts through a new function, "AddToContacts". It has two parameters, `char` and `comment`.

```
list add (player.contacts, char)
dictionary add (player.contacts_data, char.alias, comment)
```

The code in game.start can be replaced with this:

```
player.contacts = NewObjectList()
player.contacts_data = NewStringDictionary()
AddToContacts(boris, "That creepy guy from the diner.{once: Why have you even got his number?}")
AddToContacts(mary, "An old school friend.")
```

Now go back to the _Conversation_ tab of the contacts topic, and for the script at the bottom, replace it with this:

```
foreach (key, player.contacts_data) {
  msg (key + ": " + StringDictionaryItem(player.contacts_data, key))
}
```

Alternatively, this version will print the name as a hyperlink the player can click to phone the character:

```
foreach (key, player.contacts_data) {
  msg ("{command:phone " + key + ":" + key + "}: " + StringDictionaryItem(player.contacts_data, key))
}
```


## Photo gallery

So let's take some photos with our phone. The first step is to add a gallery, and in fact, there are probably some images there already. We will store the photos as strings on the phone, and we can set that up in `game.start`. Here is some example code:

```
phone.gallery = NewStringList()
list add (phone.gallery, "A cute picture of a kitten.")
list add (phone.gallery, "A selfie with Mary, outside the cafe.")
```

Now we need another topic for the phone, as we did with contacts. Create an object inside the phone, perhaps called "phone_gallery", and give it an alias, "Photo gallery". On the _Conversation_ tab, set it to be a starting conversation, and untick the "Automatically hide after showing" box. For the conversation, put in something like:

> You look at the photos in your phone.

Then below that, paste in this code:

```
foreach (s, phone.gallery) {
  msg("- " + s)
}
```


## Taking photos

Now we need to let the player take her own photos. Create a new command, and paste in this pattern:

> photo #object#;photograph #object#;take photo of #object#;take photograph of #object#

Here is the code:

```
if (not phone.parent = player) {
  msg ("You will need your phone to do that.")
}
else {
  msg ("You take a photo of " + GetDisplayName(object) + ".")
  if (HasScript(object, "photo")) {
    do (object, "photo")
  }
  else {
    desc = PickOneString("dull;quirky;arty;badly-lit;dodgy;good;crooked;blurred")
    list add (phone.gallery, "A " + desc + " photo of " + GetDisplayName(object) + ".")
  }
}
```

First we check the player has the phone, if she does we take the photo. If the object has a "photo" script, we run that, otherwise we add a new photo to the gallery with a random description (and I encourage you to get creative here).


## Taking more photos

So we can take some basic photos, but we can do more using the "photo" script. You could use this to capture the mood of a character, or to trigger or flag an event (for example, to note that the player has a photo of the secret plans). Remember that the description needs to be added to `phone.gallery`.

The "photo" script needs to be on the subject of the photo. By way of an example, this will include the mood of the character, and whether he is wearing a certain hat. This would be an attribute of Boris. If he is wearing the hat, the fact that such a photo has been noted.

```
s = "A photo of Boris looking " + boris.mood
if (boris.has_hat) {
  s = s + ", wearing a top hat"
  boris.photo_in_hat = true
}
s = s + "."
list add (phone.gallery, s)
```


## Receiving texts

We will store texts just like photos, so in `game.start`, we can add this:

```
phone.texts = NewStringList()
list add (phone.texts, "Mary: hi wots happening")
list add (phone.texts, "Mary: where u")
list add (phone.texts, "Mary: ?")
```

And as with gallery and contacts, set up a conversation topic for the phone. The script is this:

```
foreach (s, phone.texts) {
  msg ("- " + s)
}
```

Then we will add a function, SendText, with two parameters, "char" and "s". Here is the code:

```
if (ListContains(ScopeVisible(), phone)) {
  msg ("A ping from your phone alerts you that you have a new text.")
}
list add (phone.texts, GetDisplayAlias(char) + ": " + s)
```

We can then call this function at various points in the game:

```
SendText (Mary, "anser yr txts")
```

## Sending texts

We better reply to Mary! Create a new command, and paste in the pattern:

> text #object#

As with phoning, we need to set the scope to "contacts". Here is the code:

```
if (not phone.parent = player) {
  msg ("You will need your phone to do that.")
}
else if (not DoesInherit(object, "talkingchar")) {
  msg ("Why are you trying to text " + GetDisplayName(object) + "?")
}
else if (not HasScript(object, "sendtext")) {
  msg ("You have nothing important to text " + GetDisplayName(object) + " about.")
}
else {
  do (object, "sendtext")
}
```

To have it actually do something, you need to give the character a script called "sendtext", and have that behave as required. That will depend on where the player is in the game, what texts have already been sent, and perhaps on what the player chooses. So you are kind of on your own here!

## Search the web

We started with how to handling looking something up, we will end with an alternative way to do that. In this version the player will type in a search term. Quest does something similar with the Ak/Tell feature, and we can use that.

Start be adding a new starting topic to the phone, and as usual give it an alias and untick the hide after showing box. There is no conversation text, just a script, using the built in `DoAskTell` function.

```
JS.setInterfaceString ("TypeHereLabel", "Search for:")
get input {
  DoAskTell (phone, result, "websearch", "websearchfailed", "")
  JS.setInterfaceString ("TypeHereLabel", "Type here:")
}
```

Besides that, it just changes the prompt in the command bar and gets some text from the player.

Now we need to add two attributes to the phone object. The first is a script dictionary, "websearch", and the second a script "websearchfailed". The "websearchfailed" script will run when the search term is not recognised, and at its simplest just needs to print a message. Note that "text" is a local variable with the search term, so we can do this:

```
msg("You find nothing when you search for '" + text + "'.")
```

The "websearch" is a script dictionary. Each key should be a list of search terms for one subject, and the script is what the player will see. We might set up this as the key, to match either "top hat" or "tophat" or even "hat":

> top hat tophat

And the script:

```
msg("You find a long article about the history of top hats, but nothing of use.")
```

This will work best if you have _a lot_ of entries in the script dictionary; expect the player to look up everything!


## The code

For your convenience, here are the commands, functions and a basic phone. To use, _first back up your game!_ Then go into full code view, and paste this in at the end, just above the last line (`</aslx>`). Save, go back to the GUI and drag the phone object onto the player.

You will then need to modify the `game.start script` as required for your game, and add the search terms to `phone.websearch`. You can, of course, customise to your needs.

```
    <object name="phone">
      <inherit name="editor_object" />
      <inherit name="consultable" />
      <contacts type="stringdictionary" />
      <look>Just a cheap Nokia.</look>
      <websearchfailed type="script">
        msg ("You do a search{once: on her phone} for \"" + text + "\", but find nothing.")
      </websearchfailed>
      <websearch type="scriptdictionary">
      </websearch>
      <object name="phone_contacts">
        <inherit name="editor_object" />
        <inherit name="startingtopic" />
        <alias>Contacts</alias>
        <exchange>You look at the contacts in your phone.</exchange>
        <hideafter type="boolean">false</hideafter>
        <talk type="script">
          foreach (key, player.contacts_data) {
            msg ("{command:phone " + key + ":" + key + "}: " + StringDictionaryItem(player.contacts_data, key))
          }
        </talk>
      </object>
      <object name="phone_gallery">
        <inherit name="editor_object" />
        <inherit name="startingtopic" />
        <alias>Gallery</alias>
        <exchange>You look at the photos in your phone.</exchange>
        <hideafter type="boolean">false</hideafter>
        <talk type="script">
          foreach (s, phone.gallery) {
            msg ("- " + s)
          }
        </talk>
      </object>
      <object name="phone_text">
        <inherit name="editor_object" />
        <inherit name="startingtopic" />
        <alias>Texts</alias>
        <exchange>You look at the texts in your phone.</exchange>
        <hideafter type="boolean">false</hideafter>
        <usedefaultprefix type="boolean">false</usedefaultprefix>
        <talk type="script">
          foreach (s, phone.texts) {
            msg ("- " + s)
          }
        </talk>
      </object>
      <object name="phone_search">
        <inherit name="editor_object" />
        <inherit name="startingtopic" />
        <alias>Search</alias>
        <hideafter type="boolean">false</hideafter>
        <exchange><![CDATA[<br/>]]></exchange>
        <talk type="script">
          JS.setInterfaceString ("TypeHereLabel", "Search for:")
          get input {
            DoAskTell (phone, result, "websearch", "websearchfailed", "")
            JS.setInterfaceString ("TypeHereLabel", "Type here:")
          }
        </talk>
      </object>
    </object>
  <command name="cmd_phone">
    <pattern>phone #object#;call #object#</pattern>
    <scope>contacts</scope>
    <script>
      if (not phone.parent = player) {
        msg ("You would need your phone to do that.")
        SuppressTurnscripts
      }
      else if (not DoesInherit(object, "talkingchar")) {
        msg ("Why would you try to phone " + GetDisplayName(object) + "?")
        SuppressTurnscripts
      }
      else if (object.parent = player.parent) {
        msg ("Why would you phone " + GetDisplayName(object) + " when " + object.gender + " is right here with you?")
        SuppressTurnscripts
      }
      else if (GetBoolean(object, "noreply")) {
        msg ("You phone " + GetDisplayName(object) + ", but there is no reply.")
      }
      else {
        do (object, "speak")
      }
    </script>
  </command>
  <command name="cmd_photo">
    <pattern>photo #object#;photograph #object#;take photo of #object#;take photograph of #object#</pattern>
    <script>
      if (not phone.parent = player) {
        msg ("You would need your phone to do that.")
        SuppressTurnscripts
      }
      else {
        if (not HasAttribute(phone, "gallery")) {
          phone.gallery = NewStringList()
        }
        msg ("You take a photo of " + GetDisplayName(object) + ".")
        if (HasScript(object, "photo")) {
          do (object, "photo")
        }
        else {
          desc = PickOneString("dull;quirky;arty;badly-lit;dodgy;good;crooked;blurred")
          list add (phone.gallery, "A " + desc + " photo of " + GetDisplayName(object) + ".")
        }
      }
    </script>
  </command>
  <command name="cmd_text">
    <pattern>text #object#</pattern>
    <scope>contacts</scope>
    <script>
      if (not phone.parent = player) {
        msg ("You would need your phone to do that.")
        SuppressTurnscripts
      }
      else if (not DoesInherit(object, "talkingchar")) {
        msg ("Why would you text " + GetDisplayName(object) + "?")
        SuppressTurnscripts
      }
      else if (not HasScript(object, "sendtext")) {
        msg ("You have nothing important to text " + GetDisplayName(object) + " about.")
        SuppressTurnscripts
      }
      else {
        do (object, "sendtext")
      }
    </script>
  </command>
  <function name="AddToContacts" parameters="char, comment">
    list add (player.contacts, char)
    dictionary add (player.contacts_data, char.alias, comment)
  </function>
  <function name="SendText" parameters="char, s">
    player.l = ScopeVisible()
    if (ListContains(ScopeVisible(), phone)) {
      msg ("A ping from your phone tells you you have a new text.")
    }
    list add (phone.texts, GetDisplayAlias(char) + ": " + s)
  </function>
```