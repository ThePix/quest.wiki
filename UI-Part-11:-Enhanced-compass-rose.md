NOTE: _This is only applicable if you are using the off-line editor._

Here is a way to add an enhanced compass rose to your game. The compass is at the top so it stays still when the list change, and three new buttons, LOOK, WAIT and HELP. Here is how it looks:

![Enchanced compass rose](https://raw.githubusercontent.com/ThePix/quest/master/compass.png)

The first step is to add three new attributes to the game object so we can use them later. The first is `js`, and is a set of JavaScript commands. The second is extrabuttonjs, and contains two HTML elements, a script and a style. The third, lookbutton, is the the HTML code for the new buttons.

The best way to add them is in full code view, but before doing that it would be a good idea to back up your game! If you do _Tools - Code view_, you will see the code behind your game, with something like this at the top:
```
<!--Saved by Quest 5.6.6106.39496-->
<asl version="550">
  <include ref="English.aslx" />
  <include ref="Core.aslx" />
  <game name="Playing With The User Interface">
    <gameid>ebd963a1-e1fc-4d7f-8cc6-5b589caad5c0</gameid>
    <version>1.0</version>
    <firstpublished>2016</firstpublished>
```
After that, you need to insert this:
```
    <js>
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
    </js>
    <scriptandstyle><![CDATA[
      <script>
        function ui_extra_look() {
          ui_extra('look');
        }          
        function ui_extra_wait() {
          ui_extra('wait');
        }          
        function ui_extra_help() {
          ui_extra('help');
        }          
        function ui_extra(s) {
          ASLEvent("HandleUiRequest", "" + s);
        }          
      </script>
      <style>
        .ui-selected {
          background-color: darkblue;
        }
      </style>
    ]]></scriptandstyle>
    <newcompasshtml><![CDATA[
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
          <td>
              <button disabled="" role="button" id="cmdCompassU" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-icon-primary ui-button-disabled ui-state-disabled" type="button" title="up" onclick="compassClick(_compassDirs[8]);"><span style="left: 0.8em;" class="ui-button-icon-primary ui-icon ui-icon-triangle-1-n"></span><span style="left: 0.8em;" class="ui-button-text"></span></button>
          </td>
          <td>
              <button disabled="" role="button" id="cmdCompassIn" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-only ui-button-disabled ui-state-disabled" type="button" title="in" onclick="compassClick(_compassDirs[10]);"><span style="margin-left:-7px;" class="ui-button-text">in</span></button>
          </td>
        </tr>
        <tr>
          <td>
              <button disabled="" role="button" id="cmdCompassW" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-icon-primary ui-button-disabled ui-state-disabled" type="button" title="west" onclick="compassClick(_compassDirs[3]);"><span style="left: 0.8em;" class="ui-button-icon-primary ui-icon ui-icon-arrowthick-1-w"></span><span style="left: 0.8em;" class="ui-button-text"></span></button>
          </td>
          <td>
              <button role="button" id="cmdCompassL" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-icon-primary" type="button" title="look" onclick="ui_extra_look();"><span style="left: 0.8em;" class="ui-button-icon-primary ui-icon ui-icon-search"></span><span style="left: 0.8em;" class="ui-button-text"></span></button>
          </td>
          <td>
              <button role="button" id="cmdCompassE" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-icon-primary" type="button" title="east" onclick="compassClick(_compassDirs[4]);"><span style="left: 0.8em;" class="ui-button-icon-primary ui-icon ui-icon-arrowthick-1-e"></span><span style="left: 0.8em;" class="ui-button-text"></span></button>
          </td>
          <td>
              <button disabled="" role="button" id="cmdCompassD" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-icon-primary ui-button-disabled ui-state-disabled" type="button" title="down" onclick="compassClick(_compassDirs[9]);"><span style="left: 0.8em;" class="ui-button-icon-primary ui-icon ui-icon-triangle-1-s"></span><span style="left: 0.8em;" class="ui-button-text"></span></button>
          </td>
          <td>
              <button disabled="" role="button" id="cmdCompassOut" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-only ui-button-disabled ui-state-disabled" type="button" title="out" onclick="compassClick(_compassDirs[11]);"><span style="margin-left:-10px;" class="ui-button-text">out</span></button>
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
          <td>
              <button role="button" id="cmdCompassZ" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-icon-primary" type="button" title="wait" onclick="ui_extra_wait();"><span style="left: 0.8em;" class="ui-button-icon-primary ui-icon ui-icon-clock"></span><span style="left: 0.8em;" class="ui-button-text"></span></button>
          </td>
          <td>
              <buttonrole="button" id="cmdCompassH" class="compassbutton ui-button ui-widget ui-state-default ui-corner-all ui-button-text-icon-primary" type="button" title="help" onclick="ui_extra_help();"><span style="left: 0.8em;" class="ui-button-icon-primary ui-icon ui-icon-help"></span><span style="left: 0.8em;" class="ui-button-text"></span></button>
          </td>
        </tr>
      </tbody>
    ]]></newcompasshtml>
```
Then come out of code view. If it throws an error at this point, you have inserted it wrongly, and messed up the XML. If you later go back and look at the code, you will probably find Quest has messed with the formatting a little, but it will still work fine.

Create a new function, `InitUserInterface` with no return type or parameters, and paste in this code (or add these lines to it, if you already have one):
```
JS.eval ("$('#compassTable').html('" + game.newcompasshtml + "');")
JS.eval ("$('#compassLabel').insertBefore('#inventoryLabel')")
JS.eval ("$('#compassAccordion').insertBefore('#inventoryLabel')")
JS.eval (game.js)
```
The first line replaces the contents of the compass with new HTML code, all the stuff in game.newcompasshtml; the original buttons plus the new ones. The next two lines move the compass to the top. The last line effectively runs game.js as though it is a script, and what that does is register each new button with the system.

Now go to the game.start script, and add this line:
```
OutputTextNoBr (game.scriptandstyle)
```
This adds the new script and style elements. It will get added in the normal output, and so will still be there when a save game is loaded; if we put this line in `InitUserInterface`, it would get added a second time, which we do not want.

Now test that it works!