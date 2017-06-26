Options are available in the standard Options dialog (Tools -> Options) under
the "Rewrap" category.

Per-language settings are not yet available but will be added in a future release.

### Wrapping column ###

Set the column for wrapping; eg: a value of `80` will wrap after 80 characters.


### Wrapping whole or parts of comments ###

With "Wrap whole comments" set to `true` (default), Rewrap will wrap a whole comment block when
a text cursor is inside it.

[[/images/wholeCommentTrue.png|wholeComment: true]]

But set to `false`, Rewrap will only wrap that paragraph within the
comment.

[[/images/wholeCommentFalse.png|wholeComment: false]]\
(Here the second paragraph is not wrapped)

**Note:** This setting only affects empty selections. You can always manually
select the lines to wrap.


### Double sentence spacing ###

The wrap/fill commands in Vim and Emacs have another feature, where if lines end
with a period (or ? or !), two spaces will be added after that sentence when the
paragraph is re-wrapped. Enabling this adds this feature.

[More info here](https://github.com/stkb/Rewrap/blob/master/specs/Basics/7-OtherFeatures.md#doublesentencespacing)


### Reformat (expermental) ###

This is an experimental setting that reformats paragraph indents when wrapping.
[More info
here](https://github.com/stkb/Rewrap/blob/master/specs/Detail/Indents-Reformat.md).
