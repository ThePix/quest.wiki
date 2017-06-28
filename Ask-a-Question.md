Often in a text adventure you want the game to ask an open-ended question of the player - the answer to a riddle, perhaps. The `get input` script command exists to handle just that. Here is an example script:
```
  msg ("'Hello. Can you answer my riddle? What walks on four legs in the morning, two in the afternoon, and three in the evening?'")
  get input {
    if (result = "man") {
      msg ("'Is it a man?' you ask.")
      msg ("'How come everyone knows the answer?'")
      msg ("'We have this thing called the internet nowadays...'")
    }
    else {
      msg ("'Is it \"" + result + "\"?' you ask.")
      msg ("'No!'")
    }
  }
```
The first line just asks the riddle. Then we see the `get input` command. The block after that gets run only once the player has typed a response. A magic variable called `result` has the text the player typed, so we just need to check it is the correct answer and react accordingly.

This will work, but has a couple of issues that we can handle.


## Testing Input

The first problem is that the player has to type the exact string “man”. What if he types “Man” or “a man”? We might also like to handle “woman” and “human” so the riddle is more politically correct.

To do this, replace the third line with this:
```
  if (IsRegexMatch  ("man", LCase (result))) {
```
The LCase function will convert the player's text to all lower case, so “Man” will be handled as “man”. This text will then be matched against a Regex (a pattern) rather than a specific string. As long as the player has “man” somewhere in the answer, the pattern will match.

In this case, that will match human and woman too, which is great. Usually multiple answers are not so convenient, but you can do that too - just put them inside brackets and separate each with a vertical bar.
```
  if (IsRegexMatch  ("(man|lady)", LCase (result))) {
```
In fact, this will match anything with "man" in the word, so would also match "shaman". We could improve it by using `\b` to match against the word boundary, and then include all the options we will allow (note that you have to "escape" backslashes, so we use two here, `\\b`):
```
  if (IsRegexMatch  ("\\b(man|lady|woman|human|person)\\b", LCase (result))) {
```
Alternatively, we could optionally match "a" (the `?` indicates it is optional), and also match the start and end of the string with `^` and `$`:
```
  if (IsRegexMatch  ("^(a )?(man|lady|woman|human|person)$", LCase (result))) {
```
There is a section on regex in the [Complex Commands](https://github.com/ThePix/quest/wiki/Using-Complex-Commands) page.


## Changing the Prompt

This is worthwhile doing as it makes it clear to the player that he or she should not be typing a command. To get this to work, you need to use some JavaScript! 
```
  JS.eval("$('#txtCommand').attr('placeholder', 'Your answer');")
```
It might be worth also turning off the panes on the right, to stop the player messing with them when she should be answering the question:
```
  request (Hide, "Panes")
```
Remember to set them back to normal after.


## Altogether Now...

Here is the full the script, doing all we have discussed:
```
  msg ("'Hello. Can you answer my riddle? What walks on four legs in the morning, two in the afternoon, and three in the evening?'")
  JS.eval("$('#txtCommand').attr('placeholder', 'Your answer');")
  request (Hide, "Panes")
  get input {
  if (IsRegexMatch  ("^(a )?(man|lady|woman|human|person)$", LCase (result))) {
      msg ("'Is it a man?' you ask.")
      msg ("'How come everyone knows the answer?'")
      msg ("'We have this thing called the internet nowadays...'")
    }
    else {
      msg ("'Is it \"" + result + "\"?' you ask.")
      msg ("'No!'")
    }
    JS.eval("$('#txtCommand').attr('placeholder', 'Type here...');")
    request (Show, "Panes")
  }
```

