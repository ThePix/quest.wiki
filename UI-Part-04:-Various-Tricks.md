## The "Continue" link

You can change in the colour of hyperlinks on the Display tab of the game object, but it does not affect the "Continue" message when the game waits for the player to press a button, because that is actually part of the command line, not the output text. However, you can change it with JQuery, like this:
```
  JS.eval ("$('#txtCommandDiv a').css('color', 'orange');")
```

## The "Saved" text

The message that says the game is saved is also odd, in that is has no ID so cannot be changed through JQuery/CSS. The off-line version will set it to be the current default colour, but nothing else, while the on-line version will not even do that.

The solution is to change the style of a container element, however, even that is problematic as they may not exist yet when 'InitUserInterface' fires, so I suggest setting style properties on the body element (this is not an id, so has no # before it.
```
  JS.eval ("$('body').css('color', 'orange');")
  JS.eval ("$('body').css('font-family', 'georgia,serif');")
```

## Reordering the Panes

You can use JQuery to rearrange the panes on the right. Why would you want to do that? If you put the compass rose a the top, then it will stay in the same place. The way it is set out normally, the compass rose jumps around depending on how many items are in the location and inventory and what the player is doing with them.

The JQuery we are going to use looks like this:
```
  $('#compassLabel').insertBefore('#inventoryLabel')
```
As before, the $ flags this as JQuery, and then we grab the element with the ID `compassLabel`. Then we invoke the `insertBefore` method (function), telling JQuery it want the elemet to go before the `inventoryLabel` element.

In Quest, it will look like this (I am moving the status variables up as well, they they do not change their height much either):
```
  JS.eval ("$('#compassLabel').insertBefore('#inventoryLabel')")
  JS.eval ("$('#compassAccordion').insertBefore('#inventoryLabel')")
  JS.eval ("$('#statusVarsLabel').insertBefore('#inventoryLabel')")
  JS.eval ("$('#statusVarsAccordion').insertBefore('#inventoryLabel')")
```

## Removing Just One Pane

Perhaps you just want to get rid of one of the panes altogether. This example removes he compass by setting the CSS "display" property to "none":
```
  JS.eval ("$('#compassLabel').css('display', 'none')")
  JS.eval ("$('#compassAccordion').css('display', 'none')")
```

## Changing the Ending

The `finish` script command terminates the game, and replaces the panes on the right with a message. You can change the default font using JQuery again, to make it consistent with your game:
```
  JS.eval ("$('#gamePanesFinished').css('font-family', 'Berkshire Swash');")
```
You can also change what gets displayed, using the JQuery html method. In this example, I am modifying the text, and adding an image (and we have to use GetFileURL to do that). I am also building the string first, and then calling JS.eval.
```
  s = "$('#gamePanesFinished').html('<h2>Game Over</h2>"
  s = s + "<p>This game has finished and you are dead!".</p><img src=\""
  s = s + GetFileURL("gravestone.png")
  s = s + "\" />');"
  JS.eval (s)
  finish
```

## Changing the Arrows

The arrows in the compass rose and the triangles to the left of the panes are icons that are defined in JQuery. To change their color, you need to replace the image file (they are all in one file).

You an get an image file with the right colours, from here:
[http://download.jqueryui.com/themeroller/images/ui-icons_800080_256x240.png](http://download.jqueryui.com/themeroller/images/ui-icons_800080_256x240.png)

You can change the number 800080 to the RGB colour what you want (I guess the file server creates the images on the fly, and will accept any value, but that may not be the case), this is a dark purple I was trying. Save the file in your game folder.

Then you just need to do this to get the new icons in your game (again, modifying the number for your downloaded file):
```
  JS.eval ("$('.ui-icon').css('background-image', 'url(" + GetFileURL("ui-icons_800080_256x240.png") + ")')")
```
Once you have the file, you could edit it to change the shape of the arrows too, or make them multicoloured.


## Changing the Status Bar

How do you change the colour of the status bar across the top? Its identity is `status`, but if you set its background color like this, nothing will happen:
```
  JS.eval ("$('#status').css('background-color', 'black')")
```
The reason is that there is an image there, and you need to get rid of that first:
```
  JS.eval ("$('#status').css('background-image', 'none')")
```

## Turning the Map On and Off

These lines of code will turn the grid/map on and off respectively in game.
```
  JS.eval ("$('#gridPanel').css('display', 'block')")
  JS.eval ("$('#gridPanel').css('display', 'none')")
```

## Disable the panes

This will leave the panes there, but clicking on them will do nothing.
```
  JS.eval ("$('#gamePanesRunning').css('pointer-events', 'none')")
```

To enable them again:

```
  JS.eval ("$('#gamePanesRunning').css('pointer-events', 'inherit')")
```


## Moving the screen to the bottom

Sometimes when you dislay something on the screen, Quest fails to scroll down for. You can force that with this:
```
  JS.scrollToEnd()
```

## Sticking the command bar to the bottom of the screen.

You can use this to keep the box where the player types pinned to the bottom of the screen. The first line sets its position to "fixed", this means it will stay in one place relative to the screen. The second line specifies where it will be fixed. The third line stops the game printing messages behind the input box.
```
  JS.eval("$('#txtCommandDiv').css('position', 'fixed');")
  JS.eval("$('#txtCommandDiv').css('bottom', '10px');")
  JS.eval("$('#gameContent').css('margin-bottom', '70px');")
```

## Colour blend background

This will give a background that fades from colour1 at the top to colour2 at the bottom of the window.
```
  JS.eval ("$('#gamePanes').css('background-color', 'transparent');")
  JS.eval ("$('#gameBorder').css('background-color', 'transparent');")
  JS.eval ("$('body').css('background-color', '" + colour1 + "');")
  JS.eval ("$('body').css('background-image', 'linear-gradient(to bottom,  " + colour1 + ", " + colour2 + ")');")
  JS.eval ("$('body').css('background-image', '-webkit-linear-gradient(top,  " + colour1 + ", " + colour2 + ")');")
  JS.eval ("$('body').css('background-attachment', 'fixed');")
  JS.eval ("$('body').css('background-position', 'left bottom');")
```

## Easier attribute setting

If you are doing a lot of this in your game, you might find it easier to have a custom function to make it easier. Add a new function as normal, and call it `SetCss`, leave it with no return type, but give it two parameters, `id` and `css`. Paste in this code:
```
    foreach (s, Split(css, ";")) {
      l = Split(s, ":")
      att = StringListItem(l, 0)
      list remove (l, att)
      value = Join(l, ":")
      JS.eval ("$('#" + id +"').css('" + att + "', '" + value + "')")
      msg ("$('#" + id +"').css('" + att + "', '" + value + "')")
    }
```
Now you can set all the CSS for one element in one line, like this:
```
  SetCss ("inventoryLabel", "font-family:Bubblegum Sans;font-size:12pt;color:maroon")
```
The first parameter is the element ID (cannot use the class by the way). The second parameter is the CSS, in the standard HTML format, with a colon between the attribute name and its value, and semi-colon between each pair.

If you want to set a group of elements to the same look, put the CSS in a string first:
```
  labels = "font-family:Bubblegum Sans;font-size:12pt;color:maroon"
  SetCss ("inventoryLabel", labels)
  SetCss ("Inventory2Label", labels)
  SetCss ("compassLabel", labels)
  SetCss ("placesObjectsLabel", labels)
  SetCss ("gamePanesFinished", labels + ";margin-left:77px;background:transparent")
```