This continues from [this page](https://github.com/ThePix/quest/wiki/CombatLib-Part-10:-Magic-Items), and assumes you have installed the libraries in your game, have some basic equipment, three goblins and some simple spells in your game.

In this part we will look at how to handle character creation and leveling.

## Considerations

The basic point of character creation is to assign values to the four primary attributes: stamina; strength; agility; and intelligence. There are various basic ways to do that. These include:

> Generate a random value for each attribute

> Generate random values, but allow the player to assign them to attributes

> Player can assign a specific set of values to attributes

> Player selects from a set of professions

> Player can assign points to the attributes

For any system that involves randomly generated attributes there is the distinct possibility the player will just restart the game every time she gets a poor or average character generated. I therefore prefer the last option, as it is not at all random, but gives the most flexibility, and this page will look at how to handle that, though you can put in your own system of course.

## Simple

The easiest way to do this is to set the `pointsleft` attribute of the `player` object to be an integer, and give it a value, say 10. The player can then assign a point to an attribute with the INCREASE command.

When the player goes up a level, simply add one (or more) to the attribute.
```
  player.pointsleft = player.pointsleft + 1
```

## Cool

That works fine, but doing it in a interact dialogue would be far cooler. That said, you should still implement the simple method for people using _Text-to-Speech_, as they will be unable to properly use the dialogue box, so the first step is to set `player.pointsleft` to 10.

Now we will add a dialogue box. The basic principles are discussed on [this page](https://github.com/ThePix/quest/wiki/Advanced-UI-Part-04:-Dialogue-Panels), so if you want to know how it works read that.

Press F9 to go into full code view. Towards the top you will see a line like this:
```
    <firstpublished>2016</firstpublished>
```
After it, paste in this new attribute:
```
    <ccdialogue><![CDATA[
       <div id="dialog_window_1" class="dialog_window" title="Your Character">
         <table style="-webkit-touch-callout: none; -webkit-user-select: none; -khtml-user-select: none; -moz-user-select: none; -ms-user-select: none; -o-user-select: none; user-select: none;">
           <tr class="details">
            <td>Name: <input type="text" id="name_input" value="Skybird"/></td>
            <td>Sex: <input type="radio" name="sex_input" value="Male" checked="checked"/>Male
                     <input type="radio" name="sex_input" value="Female" checked="checked"/>Female</td>
           </tr>
           <tr>
            <td style="text-align:right;" width="50%">
              <br/><b>Attributes</b>
            </td>
            <td width="50%">
            </td>
           </tr> 
           <tr>
            <td style="text-align:right;">
              Strength
            </td>
            <td>
              <span onclick="incAtt('strength');" style="cursor: pointer;">&#x25B2;</span>
              <span onclick="decAtt('strength');" style="cursor: pointer;">&#x25BC;</span>
              <div id="strength" style="display:inline;">0</div>
            </td>
           </tr> 
           <tr>
            <td style="text-align:right;">
              Agility
            </td>
            <td>
              <span onclick="incAtt('agility');" style="cursor: pointer;">&#x25B2;</span>
              <span onclick="decAtt('agility');" style="cursor: pointer;">&#x25BC;</span>
              <div id="agility" style="display:inline;">0</div>
            </td>
           </tr> 
           <tr>
            <td style="text-align:right;">
              Intelligence
            </td>
            <td>
              <span onclick="incAtt('intelligence');" style="cursor: pointer;">&#x25B2;</span>
              <span onclick="decAtt('intelligence');" style="cursor: pointer;">&#x25BC;</span>
              <div id="intelligence" style="display:inline;">0</div>
            </td>
           </tr> 
           <tr>
            <td style="text-align:right;">
              Stamina
            </td>
            <td>
              <span onclick="incAtt('stamina');" style="cursor: pointer;">&#x25B2;</span>
              <span onclick="decAtt('stamina');" style="cursor: pointer;">&#x25BC;</span>
              <div id="stamina" style="display:inline;">0</div>
            </td>
           </tr> 
           <tr>
            <td style="text-align:right;">
              Points left
            </td>
            <td>
              <div id="points" style="display:inline;">10</div>
            </td>
           </tr> 
         </table>
       </div>
       <script>
            function incAtt(att) {
                pts = parseInt($('#points').html());
                flag = (pts > 0);
                if (flag) {
                  n = parseInt($('#' + att).html());
                  $('#' + att).html(n + 1);
                  $('#points').html(pts - 1);
                }
            }
       
            function decAtt(att) {
                n = parseInt($('#' + att).html());
                flag = (n > 0);
                if (flag) {
                  pts = parseInt($('#points').html());
                  $('#' + att).html(n - 1);
                  $('#points').html(pts + 1);
                }
            }
       
            function setValues() {
                that.dialog("close");
                answer = $('#name_input').val() + "|" + $("input:radio[name='sex_input']:checked").val();
                answer += "|" + parseInt($('#strength').html()) + "|" + parseInt($('#agility').html()); 
                answer += "|" + parseInt($('#intelligence').html()) + "|" + parseInt($('#stamina').html()); 
                ASLEvent("HandleDialogue", answer);
            }
       
            $(document).ready(function () {
                that = $("#dialog_window_1");
                $('#dialog_window_1').dialog({
                   height: 400,
                   width: 640,
                   buttons: {
                      "Done": function() { setValues();}
                  }
                });
                $("button[title='Close']")[0].style.display = 'none';
            });
       </script>
    ]]></ccdialogue>
```
Press F9 again to go back to the normal view, and in the `game.start` add this:
```
JS.addText (game.ccdialogue)
```
Now if you go into the game, you should see the dialogue, and be able to spend points.


### Customising

If you want the player to have more or less than 10 points to spend, you have to change `player.pointsleft' obviously, but you also need to change this line in the text above:
```
              <div id="points" style="display:inline;">10</div>
```
You will probably want to change the default name too, that is this line (it is a good idea to have a default to avoid handling it being blank):
```
            <td>Name: <input type="text" id="name_input" value="Skybird"/></td>
```

### Further Options

If you are competent in HTML and JavaScript, you can add further options to the dialogue (like the bonus item in _Deeper_). You will need to override the `HandleDialogue` function, and also modify the JavaScript function `setValues`.

### Suspending Other Inputs

As it is the game will allow the player to type commands, click on the compass rose, etc. whiler the dialogue box is there, which we do not want, so go to the _Interface_ tab, and untick "Show panes" and "Show command bar".

We can then override the `AfterDialogue` function to turn them back on. It is also a good idea to start the player in a special start room with no description, and in this function we can move her to the start of the game.
```
request(Show, "Command")
request(Show, "Panes")
player.parent = start_room
```

### Leveling

The simple way to handle leveling is to allow the player to raise a single attribute. To do that, just call the `LevelUp` function:
```
  LevelUp
```

## Next...

In the [next part](https://github.com/ThePix/quest/wiki/CombatLib-Part-11:-Crafting-Blade-Venoms-and-Potions) we will look at some more esoteric options for weapons.

