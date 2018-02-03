You really need some idea of how XML/HTML are formatted. If you are unsure, there is a decent guide [here](http://www.xmlnews.org/docs/xml-basics.html).

## Web Pages

To really get to grips with the UI you have to understand how it is represented in the computer. To do that it is best to focus on the web player. The principles are the same, but playing on-line nicely separates the two parts.

When you access a web page, such as this one, your browser sends a message, an HTTP request, to a server, which sends an HTTP response. Both of these are just a string of characters, a file in effect (and often the response actually is a file on the server).

When a player accesses your game they send an HTTP request, the Quest web player sends back an HTTP response; the user interface, with no output on it.


## JavaScript

JavaScript is a programming language built into most web browsers. Most interactive web pages use JavaScript to make stuff happen on them.

By the way, JavaScript is not the same as Java!

JavaScript is also used in Quest, which, even when playing off-line, uses a web browser interface. Without JavaScript, you would have a static page. The JavaScript collects and processes the user clicking on the compass or whatever, it takes input from the command bar, it communicates with the web player on the Quest server, and it updates the web page being displayed as most text is output.

The way JavaScript communicates with a web server if called [AJAX](https://en.wikipedia.org/wiki/Ajax_(programming)). Quest also uses a JavaScript extension called [jQuery](https://en.wikipedia.org/wiki/JQuery), which is a set of functions that gets downloaded with the original page.

Quest has a JavaScript object, called `JS`, and we can use that to dynamically change the web page that the player is looking at. Getting information back from the web page is something else again.


## Output Text

Let us start with the easy stuff. Quest has an `addText` method on the `JS` object which simply adds the given text to the web page at a certain point, i.e., at the end of the existing output text. It seems to keep a counter, so each output section has its own ID, however, there is no simple way to find what it is in your program that I have found.

Here is the HTML from the start of a game; this would all be in the `gameContent` element. You can see that the `divOutput` element holds all the output (the contents of this element is also what gets saved when the player saves the game). The first element inside that seems to hold the current element number. All subsequent elements are numbered in sequence.
```
<div id="divOutput" style="margin-top: 20px; min-height: 1029px;">
  <div id="outputData" style="display: none" data-divcount="5" data-currentdiv="#divOutputAlign5">
  </div>
  <div id="divOutputAlign1" style="text-align: left" class="section1">
    <span style="font-family:Playball;color:Maroon;font-size:12pt;"> </span><br>
    <span style="font-family:Playball;color:Maroon;font-size:28pt;"><i><b>The Sun Queen</b></i></span><br>
    <span style="font-family:Playball;color:Maroon;font-size:12pt;"> </span><br>
    <span style="font-family:Playball;color:Maroon;font-size:20pt;"><i><b> . . . Because Ice Queens are so 2014.</b></i></span><br>
    <span style="font-family:Playball;color:Maroon;font-size:12pt;"> </span><br>
    <span style="font-family:Playball;color:Maroon;font-size:14pt;"><i><b>The Market in Tandren</b></i></span><br>
    <span style="font-family:Arvo;color:Maroon;font-size:12pt;">The market in Tandren is always a lively place, and today is no different. You wonder amongst the brightly coloured stalls where traders are plying their wares, looking at trinkets and curios, with no particular plan.</span><br>
    <span style="font-family:Arvo;color:Maroon;font-size:12pt;">'You want something special?' says a voice at your shoulder. You turn, a man in dark robes is there. 'I have some special items I think you will like. Not you all eyes...' Intrigued, you follow him to a secluded alley...</span><br>
    <span style="font-family:Arvo;color:Maroon;font-size:12pt;">A sudden pain at the back of your head, darkness, confusion...</span><br>
    <span style="font-family:Arvo;color:Chocolate;font-size:12pt;"></span><br>
    <span style="font-family:Playball;color:Maroon;font-size:12pt;"> </span><br>
    <span style="font-family:Playball;color:Maroon;font-size:14pt;"><i><b>Road, Approaching Town</b></i></span><br>
    <span style="font-family:Arvo;color:Maroon;font-size:12pt;">'Arg..' you say. 'What...' You look around. This is not the market in Tandren; it is not Tandren at all. 'Where...' Head hurting, you get to your feet, and look around.<br><br>You are stood on a road; a properly laid road, though not in a good state of repair. To the north is a town, or perhaps village would be a better word. A few dozen houses, a tavern and a tower. To the south, the road continues for some miles before disappearing in the hills.</span><br>
    <span style="font-family:Arvo;color:Maroon;font-size:12pt;">You can see  a Leather Armour  and  a Rapier.</span><br>
    <span style="font-family:Arvo;color:Maroon;font-size:12pt;">A magpie is stood by the side of the road, looking at you.</span><br>
  </div>
  <div id="divOutputAlign2" style="text-align: left" class=""></div>
  <div id="divOutputAlign3" style="text-align: left" class="section2">
    <span style="font-family:Arvo;color:Chocolate;font-size:12pt;"></span><br>
    <span style="font-family:Arvo;color:Chocolate;font-size:12pt;">&gt; look at Magpie</span><br>
    <span style="font-family:Arvo;color:Maroon;font-size:12pt;">The black and white bird is staring at you.</span><br>
  </div>
  <div id="divOutputAlign4" style="text-align: left" class="">
  </div>
  <div id="divOutputAlign5" style="text-align: left" class="section3">
    <span style="font-family:Arvo;color:Chocolate;font-size:12pt;"></span><br>
    <span style="font-family:Arvo;color:Chocolate;font-size:12pt;">&gt; north</span><br>
    <span style="font-family:Arvo;color:Chocolate;font-size:12pt;"></span><br>
    <span style="font-family:Playball;color:Maroon;font-size:12pt;"> </span><br>
    <span style="font-family:Playball;color:Maroon;font-size:14pt;"><i><b>Street</b></i></span><br>
    <span style="font-family:Arvo;color:Maroon;font-size:12pt;">A narrow street between the houses, this connects the road to the south with the market square to the northeast. To the east is a tavern, <i>The Drunken Pig</i>. Besides that, the buildings are modest, single-story affairs.</span><br>
    <span style="font-family:Arvo;color:Maroon;font-size:12pt;">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The magpie hops along the road behind you.</span><br>
  </div>
</div>
```
The `JS.addText` is used by both `OutputTextRaw` and `OutputTextRawNoBr`. Both add the current formatting to the string before calling `JS.addText`. The former also appends `<br>`, which is the HTML code for an end-of-line. If you look at the HTML above, this is what has been added by `OutputTextRaw`:
```
    <span style="font-family:Playball;color:Maroon;font-size:12pt;"> </span><br>
```
We also have `OutputText` and `OutputTextNoBr`, which use the text processor to modify the text, before calling `OutputTextRaw` and `OutputTextRawNoBr` respectively.

Finally we have `msg`, which, as far as I know, just calls `OutputText`. The `msg` command is a holdover from the original Quest 5.0, which did not use JavaScript, and is kept for backwards compatibility.

The upshot is that all these use `JS.addText`.

## Other Changes

The `JS` object can be used to access any JavaScript function, including any you add yourself, which allows us to do anything to the interface (except get information from it).

Using jQuery we can readily access any element on the web page, as long as we know its ID, and we can change its CSS properties, or its content or its position in the page.

## Where to do it

If you want to make changes to how your game looks, you might thin doing it in the "start" script of the game object makes sense. However, that will fail when someone loads a save game, because the "start" script will not fire. 

Go to the _Features_ tab of the game object, and tick "Show advanced scripts for the game object", then go to the _Advanced scripts_ tab. At the top is the "User interface initialisation script"; this is the place to put code to set up the user interface.

## Getting Information Back

Sometimes you want to communicate the other way; the player does something that is picked up by JavaScript on the web page, and communicated back to Quest, and the way to do that is with a special JavaScript function called `ASLEvent`. This takes two parameters, the name of a Quest function that will be called and a string that will be the parameter for that function.

Note that a call from `ASLEvent` will cause a turn to pass in your game.

---

Go on to [part two](https://github.com/ThePix/quest/wiki/Advanced-UI-Part-02:-New-Status-Pane).
