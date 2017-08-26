Add these settings to your [user or workspace settings
file](https://code.visualstudio.com/docs/getstarted/settings). (File ->
Preferences -> Settings).

Additionally, all settings work with the [Language-specific
settings](https://code.visualstudio.com/updates/v1_9#_language-specific-settings)
feature added in VSCode 1.9 ([see below](#language-specific-settings)).


### Wrapping width ###

You can set the column to wrap at directly with the `rewrap.wrappingColumn`
setting. This takes precedence over other options.
``` json5
{
  // Wraps after 72 characters
  "rewrap.wrappingColumn": 72
}
```

However maybe you already have rulers set up in VSCode. In this case you don't
need the above setting; Rewrap will use the first value in the list of rulers.
``` json5
{
  // Also wraps after 72 characters
  "editor.rulers": [72, 80]
}
```

Thirdly, if neither of the above two settings are present, VSCode's
`"editor.wordWrapColumn"` setting is used. This has a default of 80.


### Wrapping whole or parts of comments ###

With `wholeComment:true` (default), Rewrap will wrap a whole comment block when
a text cursor is inside it. This is how Rewrap has traditionally behaved.

``` json5
{
  "rewrap.wholeComment": true
}
```
<img src="/stkb/Rewrap/wiki/images/wholeCommentTrue.png" width="500" alt="wholeComment: true" />


But with `wholeComment:false`, Rewrap will only wrap that paragraph within the
comment.

``` json5
{
  "rewrap.wholeComment": false
}
```

<img src="/stkb/Rewrap/wiki/images/wholeCommentFalse.png" width="500" alt="wholeComment: false" />\
(Here the second paragraph is not wrapped)

**Note:** This setting only affects empty selections. You can always manually
select the lines to wrap.


### Double sentence spacing ###

The wrap/fill commands in Vim and Emacs have another feature, where if lines end
with a period (or ? or !), two spaces will be added after that sentence when the
paragraph is re-wrapped. This is not enabled by default, but you can enable it
with a setting.

``` json5
{
  "rewrap.doubleSentenceSpacing": true
}
```

### Reformat (experimental) ###

This is an experimental setting that reformats paragraph indents when wrapping.
[More info
here](https://github.com/stkb/Rewrap/blob/master/specs/Detail/Indents-Reformat.md).


## Language-specific settings ##

This example sets the wrapping at column 72 for Python, with
doubleSentenceSpacing on, and the wrapping column at 90 for Javascript.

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

VSCode has a helper command for adding language sections to your settings file:
press F1 and search for `Preferences: Configure Language Specific Settings...`.

Notes:
- Language-specific settings for extensions are not officially supported in
  vscode yet, so you will get some warnings in the settings.json file, but it
  will still work.
- Be aware that a global `rewrap.wrappingColumn` setting will take precedence
  over a language-specific `editor.rulers` setting.