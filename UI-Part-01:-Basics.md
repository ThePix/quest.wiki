Quest sets up the User Interface in the `InitInterface` function, which is defined in Core.aslx. The last thing it does is call a scrip on the game object called, `inituserinterface`, which is empty (after which game.start will run, unless the player is resuming with a saved game). The best way to modify the user interface, then, is to define your own `inituserinterface` script, which you can access by ticking the "Advanced scripts" option on the _Features_ tab of he game object, then going to the _Advanced scripts_ tab.

The big advantage of doing it this way is that this will be called whenever Quest thinks the interface needs updating, which is not just at the start of the game (for example, when a saved game is loaded). You also get the bonus of having all your interface stuff in the same place, which keeps it neat.

Note, however, that you should not print anything from the `inituserinterface` script (you might feel tempted to output CSS or some JavaScripts using `msg` or `OutputTextRawNoBr`). If you do, when a saved game is reloaded, all the new text will get inserted into the top of the existing text.


Because it is easier to show, all the tricks here will be in code. In the script section at the bottom, click on the seventh icon, "Code view", and a text box will appear, or if using the web version, click "Code view". Just copy-and-paste code into there. You can paste in as many code blocks as you like, and it should work fine (note that that is not necessarily true of all code).




## Change the look and feel with Built-in Functions

There are some built-in functions to change the UI.
```
  SetFramePicture (filename)
  ClearFramePicture
  SetBackgroundOpacity (opacity)
  SetBackgroundColour(string colour)
  SetBackgroundImage (filename)
  SetAlignment(string alignment)
  SetFontName
  SetFontSize
  SetForegroundColour
  SetWebFontName
```

Most of these can be done by setting options on the game object (i.e., setting on the tabs in the editor), and that is generally a better way to do, unless you want to make changes during play.


## Using the JS object

The JS object (JavaScript) has a bunch of functions (or methods, they should probably be called).
```
  JS.setGameWidth(width)
  JS.hideBorder()
  JS.showBorder()
  JS.setGamePadding(top, bottom, left, right)
  JS.addExternalStyleheet(stylesheet)
  // I think the stylesheet should be a file name (or perhaps a URL) as the parameter
  JS.SetMenuBackground(colour)
  JS.SetMenuForeground(colour)
  JS.SetMenuHoverBackground(colour)
  JS.SetMenuHoverForeground(colour)
  JS.SetMenuFontName(fontname)
  // these refer to the menu that appears when the player clicks on a hyperlink in the text
  JS.SetMenuFontSize(size)
  // the size must be a string that is a number followed by "pt"
  JS.TurnOffHyperlinksUnderline()
  JS.TurnOnHyperlinksUnderline()
  JS.panesVisible(Boolean)
  JS.showStatusVisible(Boolean)
  JS.uiShow(element)
  JS.uiHide(element)
  // Valid element names include "#gamePanes", "#txtCommandDiv", "#location"
  JS.setBackground(colour)
```

You can change the various texts in the interface in this way:
```
  JS.setInterfaceString ("InventoryLabel", "You are holding")
  JS.setInterfaceString ("SetInterfaceString", "StatusLabel=How you are doing")
  JS.setInterfaceString ("SetInterfaceString", "PlacesObjectsLabel=Things you can see")
  JS.setInterfaceString ("SetInterfaceString", "CompassLabel=Directions you can go")
  JS.setInterfaceString ("SetInterfaceString", "InButtonLabel=In")
  JS.setInterfaceString ("SetInterfaceString", "OutButtonLabel=out")
  JS.setInterfaceString ("SetInterfaceString", "EmptyListLabel=Stuff all")
  JS.setInterfaceString ("SetInterfaceString", "NothingSelectedLabel=-")
  JS.setInterfaceString ("SetInterfaceString", "TypeHereLabel=Now what?")
  JS.setInterfaceString ("SetInterfaceString", "ContinueLabel=Just press a button to get on with it")
```
Not sure when you see `EmptyListLabel` or `NothingSelectedLabel`, but the rest are obvious enough.


## Using JavaScript, CSS and JQuery

When you have exhausted those possibilities you are delving into the murky world of CSS and JQuery, via the `eval` method of `JS`. To understand how that fits together, we will look at each technology in turn.


### Using CSS

Cascading style sheets (CSS) is the primary way for web pages to define the style, as opposed to the content; what font to use, colours, etc. An example might looks like this:
```
#gameBorder {
  background-color: #800080;
}
```

The first line determines what is controlled - in this case an element with the ID "gameBorder" (the # indicates ID rather than a class or element type). The second line defines the settings. There can be several lines, before we get to the close brace (this is the conventional way to layout CSS). For the second line, there are two parts, the name, in this case "background-color", and the value, "#800080" (which is a dark magenta).

In summary, then, this CSS code will set the background colour of something with the ID "gameBorder" to be dark magenta.


### Using JQuery

Static web pages use CSS like that, but it you want things to change, you need JavaScript, and JQuery is a quick way to access an element in JavaScript. To do the above in JavaScript/JQuery, you would do this:
```
  $('#gameBorder').css('background-color', '#800080');
```
Notice that all the same information is there, just arranged differently, according to the syntax of JavaScript/JQuery. The $ at the start signifies this is JQuery, and $('#gameBorder') will grab the thing with the ID "gameBorder" (again, the # indicates this is an ID). Once we have that we call a method (function) called "css", and send it two parameters, the thing we want to change and the new value.


### Using JQuery in Quest

To do it is Quest, you have to send that as a string to the JS.eval function:
```
  JS.eval("$('#gameBorder').css('background-color', '#800080');")
```
Once you have that template, you can change a shed load of setting, you just need to know what each bit (like "gameBorder") is called, what the CSS property (like "background-color") is called and what value (like "#800080") is allowed. 