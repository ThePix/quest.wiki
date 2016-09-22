So you want to display some kind of status values in a cool way (say like [this](http://textadventures.co.uk/games/view/em15b32xd0o-y-ysvgrtcg/deeper)). There are two parts to the process, the first is to put the box on the screen, the second is updating it during the game. Some knowledge of CSS is going to be useful here!


## Putting the box on the screen

For the first part we have to go to _File - Code view_, which generally I would advise against, but here is is necessary. At the top you will see something like this:

<asl version="550">
  <include ref="English.aslx" />
  <include ref="Core.aslx" />
  <game name="test">


There may be more lines if you have added libraries (or are using another language), and the name will be different. You need to insert this text into the very next line:
```
    <statusbox><![CDATA[
       <div id="status_div" style="padding: 5px;font-weight: bold;border-radius: 5px;text-align:center;margin-top:50 px;color:maroon;font-size:14pt;position:fixed;left:5px;top:40px;border:grey solid thin;background-color:#FCF0EA;width:200px;">
         This is your status!
       </div>
        ]]></statusbox>
```
By the way, if you have to come back and edit this later, you may find Quest has moved it down a bit; if it has, that is not a problem, you can leave it there, and edit away.

Now go back to the GUI. Go to the Script tab of the game object, and add this as your starting script:
```
  OutputTextNoBr (game.statusbox)
```
Go in game, and you should see your new status box at the top left.

Usually you put fancy formatting stuff in `InitUserInterface`, but in this case we are printing to screen, not styling existing content.


## How does it work?

The `OutputTextNoBr` just prints out the text; you can use `msg`, and get the same effect, but you will get a new line at the end. The text that is printed out is a new HTML DIV, i.e., a section of text that we can format. It is given the name (or id) "status_div", so we can handle it later. It is also given a bunch of CSS styling.

The important stylings are "position", "left" and "top". The "position" is set to "fixed", so this text area will have the same position on the screen all the time. The "left" and "top" are used to define what that position is (and you can also use "right" and "bottom" to set it relative to the right or bottom).

The rest of the styling gives a nice border, etc. Giving it a "width" means it stays the same size when the text changes (you might want to add a "height" too).


## Updating

To change the status, we can use a JQuery method called `html`, which changes the content of an HTML element. The JavaScript looks like this:
```
  $('#status_div').html('The status has changed!');
```
For Quest, to change the status to the value of a string, s, do this:
```
  JS.eval ("$('#status_div').html('" + s + "');")
```
Probably the best way is to create a new function, `UpdateStatus`, set its return type to none, give is a single parameter, s, then paste the above code into the script. Now you can do this:
```
  UpdateStatus("You are feeling hungry")
```

## Finally

If you put the status bar at the bottom, you should change the margin of the `gameContent` element. All the text gets output into this, and you do not want it appearing behind your status box, so set the bottom margin to perhaps 70 px in `InitUserInterface`:
```
  JS.eval("$('#gameContent').css('margin-bottom', '70px');")

