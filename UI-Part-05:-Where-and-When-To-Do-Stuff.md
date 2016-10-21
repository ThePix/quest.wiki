When changing the styles of existing elements, put the code in the `InitUserInterface` function. However, if you are adding new elements that may not work.

To add a new element, you need to output the HTML code, and Quest only offers one way to do that - using the `JS.addText` command (there are also some `OutputXxx` functions as well as the `msg` command, but ultimately they all use `JS.addText`). We have no control where the text will appear in the HTML source, it will go at the end of the output section.

All the HTML code will get saved when the player clicks the save button, because it is part of the output text. For this reason it may be better in `game.start`, rather than `InitUserInterface` - if it is in `InitUserInterface`, when the player resumes play from a save, the HTML code will be added a second time, and that can stop some things working.

However, it is important to remember that if you try to change the CSS values of your new HTML code before it has been added, it will not work. If you have JavaScript telling it to be in blue in `InitUserInterface`, but your `msg` command is in `game.start`, the text will not be blue because the JavaScript will try to change it before it exists. You should, therefore, try to have all the styling included in the HTML.

If you find you need to change CSS styles before adding the elements, the way to do that is to add a new style element to the HTML source, and in there define the styles for a class. When you later add your new HTML code, use that class. A fair knowledge of HTML and CSS is useful here!

Another approach is to move the HTML after it has been added, using the JQuery functions `insertAfter` or `insertBefore` for example. If the code gets moved out of the `divOutput` part then it will not be saved. In this case it should be safe to put it into `InitUserInterface`. That said, using `insertAfter` or `insertBefore` in `InitUserInterface` can have problems of its own, and you can find that after the player reloads a saved game, new output text appears above the old text instead of below it. I have yet to establish under what conditions this happens.


## Testing

The moral here is that if you are doing fancy stuff with the UI, it is vital that you properly test it. To do that, upload the game, and play it on-line (click Restart if there are two buttons), and confirm it looks okay so far. Check any buttons or other features you have added or altered work. Now save the game.

Go back to the title page for your click, and click Refresh/Reload to ensure it is pointing to the latest save game. Now click Play (Resume), and again check it looks okay. Check any buttons or other features you have added or altered still work, and that text is appearing in the right place.

You do not need to do that every time you edit your game, but you do every time you make any significant changes to the UI, and definitely before releasing to the public.