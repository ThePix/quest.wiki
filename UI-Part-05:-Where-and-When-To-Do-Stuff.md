The `start` script of the game object will run when your game starts, so might appear to be a good place to put changes to the UI. However, if the player is loading a saved game, the start script will not run, and the changes will not get made.

The solution - if working off-line - is to use the `InitUserInterface` function. This is a built-in function that is empty by default, but is designed to be [overridden](https://github.com/ThePix/quest/wiki/Overriding-Functions)
However, if you are adding new elements that may not work.

Unfortunately, if you are using the on-line editor, you cannot override functions, and there is no good work around to the problem (a poor work around would be to prevent saves).

## Special Consideration For New Elements

To add a new element, you need to output the HTML code, and Quest only offers one way to do that - using the `JS.addText` command (there are also some `OutputXxx` functions as well as the `msg` command, but ultimately they all use `JS.addText`). We have no control where the text will appear in the HTML source, it will go at the end of the output section.

All the HTML code will get saved when the player clicks the save button, because it is part of the output text. For this reason it may be better in `game.start`, rather than `InitUserInterface` - if it is in `InitUserInterface`, when the player resumes play from a save, the HTML code will be added a second time, and that can stop some things working.

However, it is important to remember that if you try to change the CSS values of your new HTML code before it has been added, it will not work. If you have JavaScript telling it to be in blue in `InitUserInterface`, but your `JS.addText` command is in `game.start`, the text will not be blue because the JavaScript will try to change it before it exists. You should, therefore, try to have all the styling included in the HTML.

## Special Consideration For New Elements That Are Moved

If, after outputting your new element, you move it, then is will not get saved with your game. Say you have a panel of buttons above the compass. You use `JS.addText` to add the HTML code, then perhaps the JQuery 'insertBefore` command to move it into the pane on the right. As it is outside the output section, it will not get saved.

In this case, then, it needs to go into `InitUserInterface`. That presents a problem. `InitUserInterface` runs before the output text is loaded, and using `JS.addText` in there will confuse Quest as to where to output the new text, effectingly resetting it to the beginning. You will find that when loading a saved game all the new responses get appended to the old responses, with the first new paragraph going after the first of the old paragraphs, and so on.

The solution (and this is a hack) is to add a delay so the `JS.addText`, and all the instructions to move the content, only fires once the output is loaded. This can now go in `InitUserInterface`, and might look like this:
```
    SetTimeout(2) {
      JS.addText (game.newhtmlstuff)
      JS.eval ("$('#button_div').insertBefore($('#compassLabel'))")
    }
```

## Testing

The moral here is that if you are doing fancy stuff with the UI, it is vital that you properly test it. To do that, upload the game, and play it on-line (click Restart if there are two buttons), and confirm it looks okay so far. Check any buttons or other features you have added or altered work. Now save the game.

Go back to the title page for your game, and click Refresh/Reload to ensure it is pointing to the latest save game. Now click Play (Resume), and again check it looks okay. Check any buttons or other features you have added or altered still work, and that text is appearing in the right place.

You do not need to do that every time you edit your game, but you do every time you make any significant changes to the UI, and definitely before releasing to the public.