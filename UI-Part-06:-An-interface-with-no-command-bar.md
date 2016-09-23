I have had a play around with some JavaScript, and created a tiny example game with commands above the panes on the right, and a help pop-up. You can see it in action here:

[http://textadventures.co.uk/games/view/aspfn1yddk6i6cllr5xapa/ui-example](http://textadventures.co.uk/games/view/aspfn1yddk6i6cllr5xapa/ui-example)

My motivation was to keep the narrative flowing. There is no chance for the player to mistype something and with careful use of verbs you can ensure that the player has no opportunity to try something the parser cannot handle. Everything the player sees in the output is what happens to the player character in the game world.

Here is the code:
```
<!--Saved by Quest 5.6.5510.29036-->
<asl version="550">
  <include ref="English.aslx" />
  <include ref="Core.aslx" />
  <game name="UI Example">
    <gameid>df6b8f30-03fa-444f-9a57-639b6dc5ceee</gameid>
    <version>1.0</version>
    <firstpublished>2015</firstpublished>
    <stuff><![CDATA[
       <div id="spacer">
            <br/>
            <br/>
            <br/>
       </div>
       <div id="command_buttons" style="border:#79b7e7 thin solid; padding: 5px;font-weight: bold;border-radius: 5px;text-align:center;margin-top:50 px;">
            <span id="look_button"  class="ui-widget"><a id="verblink1" style="text-decoration: none;color:Orange;font-size:12pt;" class="cmdlink commandlink" data-elementid="look" data-command="look">Look</a></span>
            &nbsp;&nbsp;&nbsp;&nbsp;
            <span id="wait_button"  class="ui-widget"><a id="verblink1" style="text-decoration: none;color:Orange;font-size:12pt;" class="cmdlink commandlink" data-elementid="wait" data-command="wait">Wait</a></span>
            &nbsp;&nbsp;&nbsp;&nbsp;
            <span id="help_button"  class="ui-widget"><a id="verblink1" style="text-decoration: none;color:Orange;font-size:12pt;" class="cmdlink commandlink" data-elementid="help" data-command="help">Help</a></span>
       </div>
       <div id="dialog_window_1" class="dialog_window" title="Help">
            <p id="page0">Welcome to <i>UI Example</i> help system. Click the buttons at the bottom to see different stuff!</p>
            <p id="page1" style="display:none;">Click on an object or person in the lists on the right to see what actions you can perform with them.<br/><br/>If you are reading this, you probably already found the <i>HELP</i> coomand, with <i>LOOK</i> and <i>WAIT</i>.</p>
            <p id="page2" style="display:none;">Just try clicking stuff. Seriously, how hard can it be?</p>
            <p id="page3" style="display:none;">Created by The Pixie.<br/><br/>Thanks to Alex Warren for creating Quest, and to members of the forum for various bits of code, in particular The Pixie for this interface stuff (bits of which originate with Jay Nabonne).<br/><br/>Feel free to use and abuse this in your own games!</p>
       </div>
       <script>
            function setPage(page) {
                $('#page0').css('display', 'none');
                $('#page1').css('display', 'none');
                $('#page2').css('display', 'none');
                $('#page3').css('display', 'none');
                $('#page' + page).css('display', 'block');
            }
       
            $(document).ready(function () {
                $('#dialog_window_1').dialog({
	                autoOpen: false,
                   height: 400,
                   width: 640,
                   buttons: {
	                   "Intro": function() { setPage(0);},
	                   "Commands": function() { setPage(1);},  
	                   "Hints": function() { setPage(2);},  
	                   "Credits": function() { setPage(3);},  
	                   "Done": function() { $(this).dialog("close");} 
	               }
               });
            });
       </script>
            ]]></stuff>
    <showcommandbar type="boolean">false</showcommandbar>
    <autodescription type="boolean">false</autodescription>
    <echohyperlinks type="boolean">false</echohyperlinks>
    <autodisplayverbs type="boolean">false</autodisplayverbs>
    <start type="script">
      OutputTextNoBr (game.stuff)
      JS.eval ("$('#spacer').insertBefore('#inventoryLabel')")
      JS.eval ("$('#command_buttons').insertBefore('#inventoryLabel')")
      JS.eval ("$('#compassLabel').insertBefore('#inventoryLabel')")
      JS.eval ("$('#compassAccordion').insertBefore('#inventoryLabel')")
      JS.eval ("$('#statusVarsLabel').insertBefore('#inventoryLabel')")
      JS.eval ("$('#statusVarsAccordion').insertBefore('#inventoryLabel')")
      request (SetInterfaceString, "PlacesObjectsLabel=People and Objects")
      request (Hide, "Command")
      game.echocommand = false
    </start>
    <author>The Pixie</author>
  </game>
  <command>
    <pattern>help</pattern>
    <script>
      JS.eval ("$('#dialog_window_1').dialog('open')")
    </script>
  </command>
  <object name="big_room">
    <inherit name="editor_room" />
    <description>This is a big room with lots of space.</description>
    <alias>Big Room</alias>
    <object name="player">
      <inherit name="editor_object" />
      <inherit name="editor_player" />
    </object>
    <exit alias="south" to="small_room">
      <inherit name="southdirection" />
    </exit>
    <object name="teapot">
      <inherit name="editor_object" />
      <alias>Teapot</alias>
      <take />
      <look>A funny little teapot with a broken spout.</look>
    </object>
  </object>
  <object name="small_room">
    <inherit name="editor_room" />
    <description>A room so small you barely fit in it.</description>
    <alias>Small room</alias>
    <exit alias="north" to="big_room">
      <inherit name="northdirection" />
    </exit>
  </object>
</asl>