This is a library for handling time in your game. As well as tracking time, and displaying it properly, you can also use it to trigger events at a certain time or so many minutes in the fuure. It assumes that in general one turn takes one minute, and that the game will not continue beyond 99 days.

## The Library

The library can be downloaded here:


## Setting up

Once you have included the library in your game, you need to do a few things to get it to work properly. If the player mistypes a command, we do not want that to count as a turn, and there is some work to do to make that happen.

To get this to work, go to the game object and create a Boolean attribute, `notarealturn`, and a script attribute called `unresolvedcommandhandler`. Set the script to this:
```
  game.notarealturn = true
  msg (Template("UnrecognisedCommand"))
```
Quest automatically calls `unresolvedcommandhandler` whenever a command cannot be handled (if it exists), so what this will do is flag that turn up as one that does not count in the game, and the system will not move time on. You might want to add that first line to other commands too, such as HELP and possibly LOOK too. Just paste it in at the end of the command's script.

The next bit is optional, but a good idea. At the top of the _Attributes_ tab are the status attributes. Click _Add_, then type in "clock" in the first box and "Time: !" in the second. 

Now go in to the game, and see what happens. The time will be displayed in the status attributes (after your first turn away, but we will deal with that soon), and will move on by one minute when you do stuff, but not if you type in nonsense.


## Set the start time

By default the game starts at midnight; odds are you want it to start at some other time. To do that, use the `SetTime` function. Go the _Scripts_ tab of the `game` object, and add this to the `start` script:
```
  SetTime("01:14:35")
  game.clock = TimeAsString()
```
The SetTime function will set the game time to the given number of minutes past midnight on day 1, however, it will also accept a string, as above, and that is rather easier. In this case the time will be 1435 (i.e., 2:35 pm), on day 1.



## Altering the waiting time

By default, the WAIT command will allow up to 15 minutes to pass. You can change that by setting `game_clock.waittime`, in the `game.start` script.
```
  game_clock.waittime = 20
```


## Debugging

Set `game_clock.testing` to true to have the clock system display diagnostic messages. This may help you find obscure bugs.