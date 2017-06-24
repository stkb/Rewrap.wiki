Add these settings to your [user or workspace settings file](https://code.visualstudio.com/docs/customization/userandworkspace). (File -> Preferences -> User Settings).

Additionally, all settings work with the [Language-specific settings](https://code.visualstudio.com/updates/v1_9#_language-specific-settings) feature added in vscode 1.9 ([see below](#language-specific-settings)).

### Wrapping width ###

You can set the column to wrap at directly with the `rewrap.wrappingColumn` setting. This takes precedence over other options.
``` json5
{
  // Wraps after 72 characters
  "rewrap.wrappingColumn": 72
}
```

However maybe you already have rulers set up in vscode. In this case you don't need the above setting; rewrap will use the first value in the list of rulers.
``` json5
{
  // Also wraps after 72 characters
  "editor.rulers": [72, 80]
}
```

Thirdly, if neither of the above two settings are present, vscode's `"editor.wrappingColumn"` setting is used if set.

Finally, a default value of `80` is used if no other settings are found.

### Double sentence spacing ###

The wrap/fill commands in Vim and Emacs have another feature, where if lines end with a period (or ? or !), two spaces will be added after that sentence when the paragraph is rewrapped. This is not enabled by default in rewrap, but you can enable it with a setting.

``` json5
{
  "rewrap.doubleSentenceSpacing": true
}
```

## Language-specific settings ##

This example sets the wrapping at column 72 for Python, with doubleSentenceSpacing on, and the wrapping column at 90 for Javascript.

``` json5
{
  "[python]": {
    "editor.rulers": [72, 79],
    "rewrap.doubleSentenceSpacing": true
  },

  "[javascript]": {
    "editor.rulers": [90]
  }
}
```

Notes:
- Language-specific settings for extensions are not officially supported in vscode yet, so you will get some warnings in the settings.json file, but it will still work.
- Be aware that a global `rewrap.wrappingColumn` setting will take precedence over a language-specific `editor.rulers` setting.