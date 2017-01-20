Let us suppose you want to ask the player a series of questions, perhaps with `ShowMenu` or with `get input`, and you want to do it inside a loop; with each iteration of the loop, the player is asked a new question.

Here is some code, for questions held in a string list called `game.questions`.
```
game.answers = NewStringList()
foreach (s, game.questions) {
  msg (s)
  get input {
    list add (game.answers, result)
  }
  msg ("Thanks")
}
```
Easy, right? Unfortunately that code will generate this error:

> Error running script: Only one 'get input' can be in progress at a time

And _you_ might be lucky enough to get stuck in an infinite loop with your code!

Asking questions inside loops is not straightforward. The problem is that only the script attached to the `get input` waits, the rest of the thing runs immediately. 

In the code above, Quest creates the list `game.answers`, then goes to the loop. It gets the first string and prints it, then does `get input`. but it does not stop; it goes immediately to print out "Thanks" - another part of Quest is patiently waiting for the player to type something. Then it loops again, and does a second `get input`. And now you have two things waiting for input and Quest throws the error.

The solution is to put the next iteration inside the `get input`, and the way to do that is a technique called "recursion"; having a function that calls itself. Here is code for a new function called `AskAQuestion` that does just that.
```
if (ListCount(game.questions) > 0) {
  s = StringListItem(game.questions, 0)
  list remove (game.questions, s)
  msg (s)
  get input {
    list add (game.answers, result)
    msg ("Thanks")
    AskAQuestion
  }
}
```
Note that the last thing that happens inside the `get input` script is that the function calls itself. This means the next iteration of the loop happens there, and so has to wait for the player.

There are two other vital points to note. The first is that the function `AskAQuestion` is called conditionally. There has to be some condition when the function will not call itself, otherwise the player will get asked an infinite number of questions.

The second point is that you must have a way to progress the loop. This will be related to the condition just mentioned. It could be a counter, which increases in each iteration. In this case I am removing the current question from the list as I use it, and the condition is then whether there are any questions left.
