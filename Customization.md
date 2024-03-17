## Entries

MarkEdit doesn't offer a UI entry for customizing the app, we use these files instead:

```
~/Library/Containers/app.cyan.markedit/Data/Documents/editor.css
~/Library/Containers/app.cyan.markedit/Data/Documents/editor.js
```

You can add your own style sheets and JavaScript code to override appearance and behavior.

> After editing these files, restart the app to make them take effect. To debug customizations, right click the editor, select `Inspect Element` to show the web inspector.

## Examples

To change the appearance, just open `editor.css` and put your custom style sheets there (requires restarting the app to take effect).

For example, this style sheet enables "readable width" for the editor, it looks nicer when you prefer to edit files in full screen.

```css
.cm-line {
  margin: 0 auto !important;
  max-width: 800px !important;
}
```

If you like more margins when line numbers are off, try this one:

```css
.cm-content {
  margin-left: 20px !important;
  margin-right: 20px !important;
}
```

Similarly, `editor.js` is for customizing the behavior. There's `window.editor` to interact with, to check all available interfaces, refer to [index.ts](https://github.com/MarkEdit-app/MarkEdit/blob/main/CoreEditor/index.ts).

Here is also an advanced example showing us how to add a width guide to the editor: [#416](https://github.com/MarkEdit-app/MarkEdit/issues/416#issuecomment-1825766637).

> After editing these files, we need to restart the app to make them take effect.

## References

You can check out the [styling guide](https://codemirror.net/examples/styling/) to learn selectors used in CodeMirror.

## Theming Mechanisms

Please note that this is not intended to replace the theming system or extension system, and there are situations that this approach cannot help with.

To keep the app simple, we are not going to add more themes or theming mechanisms, check out [#486](https://github.com/MarkEdit-app/MarkEdit/issues/486) to learn more.