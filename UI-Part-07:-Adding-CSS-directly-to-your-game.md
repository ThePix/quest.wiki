Here is a way to add CSS into a game, devised by Jay Nabonne.

You need to add a function to your game. Click Functions in the left pane, then click Add in the right pane. Give it the name `urlEncode`, set it to return a `string`, and have a parameter, `s`. Paste in this code:
```
  s = Replace(s, "%", "%25")
  s = Replace(s, " ", "%20")
  s = Replace(s, "\"", "%22")
  s = Replace(s, "#", "%23")
  s = Replace(s, "$", "%24")
  s = Replace(s, "&", "%26")
  s = Replace(s, "'", "%27")
  s = Replace(s, ",", "%2C")
  s = Replace(s, ":", "%3A")
  s = Replace(s, ";", "%3B")
  s = Replace(s, "<", "%3C")
  s = Replace(s, "=", "%3D")
  s = Replace(s, ">", "%3E")
  s = Replace(s, ">", "%3F")
  s = Replace(s, "{", "%7B")
  s = Replace(s, "}", "%7D")
  return (s)
```
Put your CSS into a string attribute; an attribute called "css" on the game object (if you go into code view you can even format this nicely).
```
  body { background-color:yellow; }
```
Then you can do this in the start script on the game object:
```
  AddExternalStylesheet ("data:text/css," + urlEncode(game.css))
```
Alternatively, you can put the data in a standard CSS file, and then retrieve it using GetFileData (but remember to add .css as a file type to game.publishfileextensions).
```
  AddExternalStylesheet ("data:text/css," + urlEncode(GetFileData("styles.css")))
