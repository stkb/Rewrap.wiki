Auto-wrap works like the [auto-fill mode in Emacs](https://www.gnu.org/software/emacs/manual/html_node/emacs/Auto-Fill.html). When pressing \<space\> or \<enter\> after the cursor is past the wrapping column, that line is wrapped onto the next.

Like in Emacs function, auto-wrap does not attempt to re-flow the entire paragraph; it only adds a break in the current line. It's handy when typing new text, but won't automatically fix a paragraph after inserting/removing text. For this you can always do an `alt+q` again after making edits.*

\* If you'd really like this feature, or any other improvements, please [create an issue](https://github.com/stkb/Rewrap/issues).

## Activating ##

Auto-wrap is turned off by default. Turning it on is global: it affects all documents edited. In code files, only comments will be affected, so it's pretty safe to leave it on.

### VSCode ###

The Command *Rewrap: Toggle Auto-Wrap* toggles it on/off.

A message shows in the status bar for a few seconds indicating the status.

There's no default keybinding for this command, but you can add one by binding to the command id `rewrap.toggleAutoWrap`.

```json5
{
    "key": "shift+alt+q",
    "command": "rewrap.toggleAutoWrap"
}
```

### Visual Studio ###

On the **Edit** menu, under the *Rewrap Lines* command, is the *Toggle Auto-Wrap* item.

The check-mark shows the status and a brief statusbar message is shown when turning on/off.

To add a keybinding, go to *Tools* -> *Options*, *Environment*, *Keyboard*. In this dialog pane search for the command `Edit.ToggleAutoWrap` and you can assign a shortcut key to it.
