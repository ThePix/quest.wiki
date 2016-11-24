On [this page](https://github.com/ThePix/quest/wiki/Advanced-UI-Part-03:-New-Button-Pane) we added a new pane, and put buttons on it. Building on those ideas, this time we will modify the compass pane to add the buttons there.


## Quest function handling button clicks

The other page used a function called `HandleButtonClick` to process the button clicks in Quest, and we need to do the exact same thing here. If you have not already done so, create a new function with that name, no return type, and a single parameter, `s`, and paste in this code:
```
  HandleSingleCommand (s)
```

## The new buttons

The compass buttons are arranged in a table using HTML. We need to replace that HTML with our own, keeping the original buttons, plus adding our own. Here is the code for the new LOOK button, formatted so you can see what is going on a little better:
```
<button
    role="button"
    id="cmdCompassLook"
    class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-only"
    type="button" 
    title="look" 
    onclick="ASLEvent(&quot;HandleButtonClick&quot;,&quot;look&quot;);"
    >
  <span
      style="margin-left:-5px;" 
      class="ui-button-text"
      >
    look
  </span>
</button>
```
So we have a `span` element that controls how the text will look, and a `button` element that creates the button on the page. What about the attributes?

The `role`, `type` and `class` attributes should not be changed.

The `id` attribute must be unique, so I have called this "cmdCompassLook" following the pattern of the other buttons. The `title` attribute is the tooltip text; when the player hovers the mouse over this button this is the text that will appear. The `margin-left` attribute controls where the text is placed, and you may want to adjust this to get text positioned properly.

The `onclick` attribute defines what happens. On the previous page we used this:
```
onclick="ASLEvent('HandleButtonClick', 'look');"
```
For some reason this does not work here; the single quotes somehow confuses the system. Instead we have to use HTML-escaped quotes, i.e, `&quot;`, like this:
```
onclick="ASLEvent(&quot;HandleButtonClick&quot;,&quot;look&quot;);"
```

## The table

You can do a lot with HTML tables, but they are not necessarily that easy to get you head around. There are, however, plenty of tutorials on the web, such as [here](https://www.tutorialspoint.com/html/html_tables.htm), [here](http://html.com/tables/) and [here](http://www.htmlgoodies.com/tutorials/tables/article.php/3479851).

Here is what we want:

[[https://raw.githubusercontent.com/ThePix/quest/master/enhanced_compass.png]]

I am not going to go through all the HTML, just point out that the help button is in a cell that spans two columns, whilst the bottom row is in a table in a cell that spans all the columns of the outer table.

Here is the code, which needs to be inserted into the game object in full code view.
```
    <lookbutton><![CDATA[
      <tbody>
        <tr>
          <td>
              <button disabled="" role="button" id="cmdCompassNW" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-icon-primary ui-button-disabled ui-state-disabled" type="button" title="northwest" onclick="compassClick(_compassDirs[0]);"><span style="left: 0.8em;" class="ui-button-icon-primary ui-icon ui-icon-arrowthick-1-nw"></span><span style="left: 0.8em;" class="ui-button-text"></span></button>
          </td>
          <td>
              <button role="button" id="cmdCompassN" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-icon-primary" type="button" title="north" onclick="compassClick(_compassDirs[1]);"><span style="left: 0.8em;" class="ui-button-icon-primary ui-icon ui-icon-arrowthick-1-n"></span><span style="left: 0.8em;" class="ui-button-text"></span></button>
          </td>
          <td>
              <button disabled="" role="button" id="cmdCompassNE" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-icon-primary ui-button-disabled ui-state-disabled" type="button" title="northeast" onclick="compassClick(_compassDirs[2]);"><span style="left: 0.8em;" class="ui-button-icon-primary ui-icon ui-icon-arrowthick-1-ne"></span><span style="left: 0.8em;" class="ui-button-text"></span></button>
          </td>
          <td/>
          <td>
              <button role="button" id="cmdCompassStats" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-only" type="button" title="stats" onclick="ASLEvent(&quot;HandleButtonClick&quot;,&quot;stats&quot;);"><span style="margin-left:-10px;" class="ui-button-text">stats</span></button>
          </td>
          <td>
              <button role="button" id="cmdCompassQuest" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-only" type="button" title="quest" onclick="ASLEvent(&quot;HandleButtonClick&quot;,&quot;quest&quot;);"><span style="margin-left:-10px;" class="ui-button-text">quest</span></button>
          </td>
        </tr>
        <tr>
          <td>
              <button disabled="" role="button" id="cmdCompassW" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-icon-primary ui-button-disabled ui-state-disabled" type="button" title="west" onclick="compassClick(_compassDirs[3]);"><span style="left: 0.8em;" class="ui-button-icon-primary ui-icon ui-icon-arrowthick-1-w"></span><span style="left: 0.8em;" class="ui-button-text"></span></button>
          </td>
          <td>
              <button role="button" id="cmdCompassL" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-only" type="button" title="look" onclick="ASLEvent(&quot;HandleButtonClick&quot;,&quot;look&quot;);"><span style="margin-left:-5px;" class="ui-button-text">look</span></button>
          </td>
          <td>
              <button role="button" id="cmdCompassE" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-icon-primary" type="button" title="east" onclick="compassClick(_compassDirs[4]);"><span style="left: 0.8em;" class="ui-button-icon-primary ui-icon ui-icon-arrowthick-1-e"></span><span style="left: 0.8em;" class="ui-button-text"></span></button>
          </td>
          <td/>
          <td>
              <button role="button" id="cmdCompassSave" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-only" type="button" title="save" onclick="ASLEvent(&quot;HandleButtonClick&quot;,&quot;save&quot;);"><span style="margin-left:-10px;" class="ui-button-text">save</span></button>
          </td>
          <td>
              <button role="button" id="cmdCompassSearch" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-only" type="button" title="Search the current location for goodies" onclick="ASLEvent(&quot;HandleButtonClick&quot;,&quot;search&quot;);"><span style="margin-left:-12px;" class="ui-button-text">search</span></button>
          </td>
        </tr>
        <tr>
          <td>
              <button disabled="" role="button" id="cmdCompassSW" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-icon-primary ui-button-disabled ui-state-disabled" type="button" title="southwest" onclick="compassClick(_compassDirs[5]);"><span style="left: 0.8em;" class="ui-button-icon-primary ui-icon ui-icon-arrowthick-1-sw"></span><span style="left: 0.8em;" class="ui-button-text"></span></button>
          </td>
          <td>
              <button role="button" id="cmdCompassS" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-icon-primary" type="button" title="south" onclick="compassClick(_compassDirs[6]);"><span style="left: 0.8em;" class="ui-button-icon-primary ui-icon ui-icon-arrowthick-1-s"></span><span style="left: 0.8em;" class="ui-button-text"></span></button>
          </td>
          <td>
              <button disabled="" role="button" id="cmdCompassSE" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-icon-primary ui-button-disabled ui-state-disabled" type="button" title="southeast" onclick="compassClick(_compassDirs[7]);"><span style="left: 0.8em;" class="ui-button-icon-primary ui-icon ui-icon-arrowthick-1-se"></span><span style="left: 0.8em;" class="ui-button-text"></span></button>
          </td>
          <td/>
          <td colspan="2" align="center">
              <buttonrole="button" id="cmdCompassH" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-icon-primary" type="button" title="help" onclick="ASLEvent(&quot;HandleButtonClick&quot;,&quot;help&quot;);"><span style="left: 0.8em;" class="ui-button-icon-primary ui-icon ui-icon-help"></span><span style="left: 0.8em;" class="ui-button-text"></span></button>
          </td>
        </tr>
        <tr>
          <td colspan="6">
          <table align="center">
          <tr>
          <td>
              <button disabled="" role="button" id="cmdCompassU" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-icon-primary ui-button-disabled ui-state-disabled" type="button" title="up" onclick="compassClick(_compassDirs[8]);"><span style="left: 0.8em;" class="ui-button-icon-primary ui-icon ui-icon-triangle-1-n"></span><span style="left: 0.8em;" class="ui-button-text"></span></button>
          </td>
          <td>
              <button disabled="" role="button" id="cmdCompassD" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-icon-primary ui-button-disabled ui-state-disabled" type="button" title="down" onclick="compassClick(_compassDirs[9]);"><span style="left: 0.8em;" class="ui-button-icon-primary ui-icon ui-icon-triangle-1-s"></span><span style="left: 0.8em;" class="ui-button-text"></span></button>
          </td>
          <td>
              <button disabled="" role="button" id="cmdCompassIn" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-only ui-button-disabled ui-state-disabled" type="button" title="in" onclick="compassClick(_compassDirs[10]);"><span style="margin-left:-7px;" class="ui-button-text">in</span></button>
          </td>
          <td>
              <button disabled="" role="button" id="cmdCompassOut" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-only ui-button-disabled ui-state-disabled" type="button" title="out" onclick="compassClick(_compassDirs[11]);"><span style="margin-left:-10px;" class="ui-button-text">out</span></button>
          </td>
          </tr>
          </table>
        </tr>
      </tbody>
    ]]></lookbutton>
```
## Getting it to work

So we have the table, we now need to insert that into the game's HTML in the correct place, replacing the default table. The JavaScript/JQuery to do that uses the `html` function to set the content of an element. However, once we do that, the buttons will not work; we need to tell Quest about our new buttons. While we are at it, we will move the compass to the top of the panes (so it will stay in one place when items go in and out of the inventory lists) and change its name, as it is not just a compass now.

All that is a lot of JavaScript, so it is convenient to put it all in an attribute, and run the attribute. Add this to the game object in full code view:
```
    <js>
      $('#compassLabel').insertBefore('#inventoryLabel');
      $('#compassAccordion').insertBefore('#inventoryLabel');
      $("#cmdCompassNW").button();
      $("#cmdCompassN").button();
      $("#cmdCompassNE").button();
      $("#cmdCompassW").button();
      $("#cmdCompassE").button();
      $("#cmdCompassSW").button();
      $("#cmdCompassS").button();
      $("#cmdCompassSE").button();
      $("#cmdCompassU").button();
      $("#cmdCompassD").button();   
      $("#cmdCompassIn").button();   
      $("#cmdCompassOut").button();   
      $("#compassLabel").html($("#compassLabel").html().replace("Compass", "Compass and Commands"));   
    </js>
```
To get it all to work, we just need to put this in the `InitUserInterface` function:
```
  JS.eval ("$('#compassTable').html('" + game.lookbutton + "');")
  JS.eval (game.js)
```
The first line changes the content of the `compassTable` element to our new table, the second line runs the JavaScript in the attribute we just added.

Now go in game and see how it looks!