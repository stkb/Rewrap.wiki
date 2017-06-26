Rewrap's main command has the default keybinding `Alt+Q`. If you want to change it to something else, add something like this to your [keybindings.json](https://code.visualstudio.com/docs/customization/keybindings#_customizing-shortcuts) file. For example for `Ctrl+Shift+Q`:

```json5```
{ 
  "key": "ctrl+shift+q", "command": "rewrap.rewrapComment"
}
```

### Custom column command ###
To add a keybinding for the **Wrap Comment / Text at column...** command, use its `rewrap.rewrapCommentAt` id:
```json5```
{ 
  "key": "alt+shift+q", "command": "rewrap.rewrapCommentAt"
}
```

## Old keybinding

The original keybinding for Rewrap was `Ctrl+K Ctrl+W`, but this has been deprecated and may be removed in the future.

If you prefer to use this shortcut, you should add it to your keybindings.json file so that it will keep working if it's removed:
```json5```
{ 
  "key": "ctrl+k ctrl+w", "command": "rewrap.rewrapComment"
}
```

`Ctrl+K Ctrl+W` conflicts with VSCode's built-in command `workbench.action.closeAllEditors`. If you want to disable this keybinding for the Rewrap command to re-enable the built-in command, you should add this to your keybindings.json. Note the `-` before the command name.
```json5```
{ 
  "key": "ctrl+k ctrl+w", "command": "-rewrap.rewrapComment"
}
```