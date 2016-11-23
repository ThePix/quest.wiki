This library gives some added features to the built-in Text Processor functionality.

[TextProcessorPlus](https://github.com/ThePix/quest/blob/master/TextProcessorPlus.aslx)

## `either`

Use "either" instead of "if" when you also have text for when the condition is false. Here is an example. If `game.weather` is over 5 the player is told it is sunny, otherwise she is told it is cloudy.
```
  You look up at the sky. It is {either game.weather > 5:sunny:cloudy}.
  The player is {either player.male:male:female}.")
  Where is the ball? {either ball.parent=player:The player has it:The player is looking everywhere}!
```
Note that you cannot have additional text processor commands inside an `either` section.


## `either` and `or` error handling

The `either` and `or` directives allow you to compare two values. Occasionally things go wrong, and one of those values may not be what you were expecting; perhaps an attribute has not been set or is a string. With this library in place, the system handles missing attributes smoothly, and even allows you to check for null.

In these examples, `player.home` does not exist (or is set to `null` - in Quest that is the same thing).
```
  You head off{if player.home=castle:, back to the castle}.
  You wonder where to go{if player.home=null:, now you have no home}.
```
The player will see:
```
  You head off.
  You wonder where to go, now you have no home.
```
For equality operators, like '<' and '>=', you will get an error message if one side does not work out to a number. However, unlike the original version, the error will tell you what the problem is!

## `eval`

Use `eval` to display the result of a Quest expression. This could be the return value of a function, a calculation, etc.
```
  You look up at the sky. {eval:WeatherDescription()}
  Your health is {eval:GetHealth()}.
  Your progress is {eval:100 * GetScore() / 312}%.
  Hi, {eval:CapFirst(\"mary\")}
```
The expression must return a value, you will get an error otherwise. If the expression has double quotes, you will need to escape them (place a backslash before each one), as shown in the last example.


## `colour`

You can use `colour` to display the text in a different colour (you can also use `color` if you prefer that spelling). Use `back` to change the background colour (highlighting).
```
  Some {back:red:text of a red background} here.
  This text {colour:red:is in red}!
  Some text in {color:green:green} even with funny US spelling.
  Now text {back:red:{color:yellow:in yellow on red}} by nesting.
```

## `popup`

Text inside a popup section will appear in blue. If the player clicks it, a popup box will appear showing the rest of the text. The popup can be hidden by clicking it.

In this example, it is used to explain an obscure term.
```
  Across the street there is a {popup:TeleMat booth:TeleMat booths offer instant travel around the world; just step inside, type in your destination, and you will be instantly teleported there.}.
```

## Clothing

You can use this in conjuction with my [ClothingLib](https://github.com/ThePix/quest/blob/master/ClothingLib.aslx), and get two extra functions. Note that this library must be above ClothingLib in the list in your game. Three new directives are available.

_`bare`:_ This text is only seen if the given body part is exposed.

_`covered`:_ This text is only seen if the given body part is covered.

_`covering`:_ Shows the outermost garment covering this body part.

Here are some examples:
```
  Your legs are {bare:legs:exposed}{covered:legs:properly covered}.
  On your chest, you are wearing {covering:chest}, and on your legs {covering:legs}.
```
Note that you can supply an NPC name, and have the text depend on what he or she is wearing, rather than the player.
```
  Mary's legs are {bare:mary:legs:exposed}{covered:mary:legs:properly covered}.
  On her chest, Mary is wearing {covering:mary:chest}, and on her legs {covering:mary:legs}.
```
Note that you cannot have additional text processor commands inside any clothing sections.