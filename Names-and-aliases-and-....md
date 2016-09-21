Quest has a number of ways of naming things...


## The name attribute

Everything in Quest is identified by its name attribute; effectively this is the ID of the database record. This means everything must have a name (they are some things that get names automatically, such as exits), and each must be unique.

The name is also the way to reference the object in code, and this means there are certain characters that cannot be used, including most punctuation. The name attribute can contain spaces, but not at the start or end, and it cannot contain consecutive spaces. Some people do not like spaces in names, as it looks weird in code if you are familiar with programming. It can contain digits, but not start with a digit. It can contain underscores. It can also contain upper and lower case letters. Note that when you later refer to an object by its name, the name is case-sensitive.

It is good practice to have a consistent naming policy, for example, always using lower case. That will make it easier to remember what you called it later.

The name attribute is the only one of these attribute that is required; the rest are optional.


## The alias attribute

The alias attribute is what the player will see when Quest mentions the object, for example in a list of objects present in the room. If it does not exist, the name attribute is used instead. Similarly, when matching objects in a command the player has typed, Quest will use the alias attribute if it exists, and the name attribute otherwise (if there is an alias attribute, it will not even attempt to match with the name).

The alias attribute can contain any characters you like, so you could use this for items that have punctuation in their title, such as "Dave's ball".


## The listalias attribute

The listalias attribute is what the player will see in the Inventory and Places and Objects lists on the right. It can be set on the Object tab. If it does not exist, Quest will use the attribute alias instead, and if that does not exist, the name attribute.

Like the alias attribute, this can contain any characters. 

The listattribute is useful if you want to capitalise objects in the inventory pane, but not in the room descriptions. You can also include HTML codes in the listalias attribute to control how the item is displayed in the pane (if you do this for the alias attribute, the HTML codes will appear in the room descriptions too).
```
<span style="background-color:yellow;">Ball</span>
```

## The alt attribute

The alt attribute is a string list of alternative names, and again is found on the Object tab. Quest will use this list, in addition to alias or name, when trying to match an object to a command the player has typed. This is where you type all the synonyms for the object.

Quest will match bits of names, so if you have "Dave's ball" as the alias, and "blue orb" in the alt list, it will match all these:

> X BALL

> X DAVE

> X BLUE

> X BLUE ORB

If there is also someone called "dave" in the room, it will match that in preference to his ball for X DAVE.

You can also use the alt list in a text processor command. The `rndalt' command will pick an entry in the alt list at random.
```
msg("You see a {rndalt:ball}")
```