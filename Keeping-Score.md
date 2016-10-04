Many years ago I wrote a library to help track the player's score. It was pretty simple, but worked well, and five years later on I cannot think of any way to improve. So, I am going drop it altogether! You do not need a library to do this, instead, I present a tutorial. The advantages of a tutorial are that you will learn more of Quest coding whilst following it, and it will be useable by anyone using the on-line editor too.

This system will not just keep score, it will also allow the player to see a list of achievements, and give her a rank. The on-going score will appear in the status panel.


## Setting up

If off-line, you can set these on the Attributes tab of the game object, but I will do it another way, so on-line users can do it too. Go to the Script tab of the game object, and paste in this code:
```
  game.ranks = "Serf;Peasant;Citizen;Peer;Lord;Monarch"
  game.score_rank_list = Split(game.ranks, ";")
  player.score = 0
  game.score_max = 100
  game.score_achievements = NewStringDictionary()
  player.statusattributes = NewStringDictionary()
  dictionary add (player.statusattributes, "score", "Score: !/" + max)
```
This is setting up the starting values, and you may want to adjust these for your game. The first line defines the ranks the player can achieve. You can change this how you like, with more or less ranks as suits your game. Note that each rank is separated by a semi-colon, and there is a double quote at the start and end. The second line splits that list up in to a string list.

The third line sets the current score is zero, and the fourth line sets the maximum score, and again you can set this to any value you like (above zero).

The fifth line creates a new string list, and this will be used to store the player's achivements.

The last two lines add the status variable. 