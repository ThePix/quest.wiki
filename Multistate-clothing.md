A multi-state garment is something that can be worn in more than one way. I am going to use a jacket as an example; it can be worn fastened up, or it can be worn open. This just has two states, but you can have as many as you want.

Create the jacket as normal, setting it up as wearable. Then tick the _Multistate?_ box, and a whole bunch of new stuff will appear (it is easy to untick the box by mistake, and have it all disappears; do not worry, it will all reappear with the data, when you tick it again).

You will see a number of list controls waiting for strings to be put in. Each line will be one state, so the first entry in each control will define the first state, the second line on each control will define the second state and so. It is therefore vital that you have clear in your head what each state is.

Also, bear in mind that the first state will be the default; i.e., this is how it will be whenever the player first puts the garment on.

For the jacket, there are two states:
```
Open
Fastened
```
With that in mind, we can fill in the data. The first box is the descriptor, a word to add to the alias to note that it is in this state, just as "(worn)" is added when it is put on. This is optional, and you can use * to indicate nothing should be added. For the jacket, we will put in:
```
unfastened
*
```
Next the wear slots. Again you can use * to just use the default, and that will be enough for us.
```
*
*
```
Now the additional verbs. This is likely to be important as this will be how the player can move between states (though they are only display verbs, the actual work will be done later). When the jacket is open, we want "Fasten" to be displayed, and when open, "Unfasten" (we cannot use "open", by the way, because of the container system). If there are several, separate with semi-colons.
```
Fasten
Unfasten
```
Finally the attribute bonuses; we are not worried about that, so just put in * for each again.
```
*
*
```
Every time the player wears a multistate item the system will check it has these four lists, and that there is the same number of entries in each one, so it is worth going in game and confirming you get no errors when the item is worn.

You should see that if you wear the jacket, it is now `(worn unfastened)` and it has a "Fasten" verb.


## Adding verbs

To transition from one state to another, use verbs. Each verb has to check if the item is worn, check it is not already in the new state, and if all is okay, change its state. The state changing is done with the `SetMultistate` function, which takes the object and the new state as parameters. States number from 1, so the first state is 1; you will get an error if you try to set it to a state that does not exist ("Attempt to set state to ...").

For the jacket, then, on the _Verbs_ tab, add a new verb, "fasten". Set it to run a script and paste in this code, which will put the jacket into the second state, fastened up:
```
  if (not this.worn) {
    msg ("You're not wearing it.")
  }
  else if (this.multistate_status = 2) {
    msg ("It already is.")
  }
  else {
    msg ("You button up the jacket.")
    SetMultistate (this, 2)
  }
```
All your verbs should be variations on this, just changing the numbers and strings as appropriate.

If you want to force the player to change the state before the item can be removed, you can set the removable attribute to false in the `fasten` verb, and back to true in the `unfasten` verb.


## Adding Variation

what is the point of having a garment with several states? Ideally this should have an impact on the game. For the jacket, you might be interested in whether a female character is properly attired, and so you might have "bust" as a wear slot. When the jacket is open, this is not covered. The wear slots could be set up like this:
```
upper
upper;bust
```
Maybe there are different bonuses depending on how the jacket is worn. Perhaps the jacket gives a +3 bonus to defense when fastened, but only +2 when open. It does, however, give a +1 cool bonus when open. Simple, just set the bonuses like this:
```
defense+2;cool
defense+3
```