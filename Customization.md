## Entries

MarkEdit relies on these files to customize some behaviors, including the editor and some advanced settings:

```
~/Library/Containers/app.cyan.markedit/Data/Documents/editor.css
~/Library/Containers/app.cyan.markedit/Data/Documents/editor.js
~/Library/Containers/app.cyan.markedit/Data/Documents/settings.json
```

You can add your own style sheets and JavaScript code to override appearance and behavior.

These files live in the `Documents` folder of MarkEdit, you can also open the folder from the main menu:

<img alt="Open Documents Folder" width="540" src="https://github.com/user-attachments/assets/3471c38c-bdd7-433f-919e-5741b5744f1c">

Note they only affect the main app, the appearance and behavior of the [Quick Look extension](https://github.com/MarkEdit-app/MarkEdit/wiki/Manual#quick-look-extension) is not customizable.

> After editing these files, restart the app to make them take effect. To debug editor customizations, right click the editor, select `Inspect Element` to show the web inspector (or press `Option-Command-I`).

## Examples

To change the appearance, just open `editor.css` and put your custom style sheets there.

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

To leverage both files, here is also an advanced example showing us how to add a width guide to the editor: [#416](https://github.com/MarkEdit-app/MarkEdit/issues/416#issuecomment-1825766637).

## References

If you are new to front-end development, we recommend documentations from Mozilla: [CSS reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference) and [JavaScript reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference).

To have the best experience in both light mode and dark mode, we recommend taking a look [Dark Mode in CSS](https://css-tricks.com/dark-modes-with-css/) and [Dark Mode Support in WebKit](https://webkit.org/blog/8840/dark-mode-support-in-webkit/).

Since we use a CodeMirror editor, you can check out the [styling guide](https://codemirror.net/examples/styling/) to learn selectors used in CodeMirror.

Also, we enabled [classHighlighter](https://lezer.codemirror.net/docs/ref/#highlight.classHighlighter) to have stable classes for tokens, prefixed with `tok-`. Please check out the documentation to learn details.

## Markdown Syntax Classes

Markdown elements in MarkEdit generally have a class name with a `cm-md-` prefix. Here is a quick reference:

| Element         | Classes                                           |
|-----------------|---------------------------------------------------|
| Heading         | cm-md-header, cm-md-heading1, cm-md-heading2, ... |
| Bold            | cm-md-bold                                        |
| Italic          | cm-md-italic                                      |
| Strikethrough   | cm-md-strikethrough                               |
| Blockquote      | cm-md-quote, cm-md-quoteMark                      |
| List Mark       | cm-md-listMark                                    |
| URL             | cm-md-url                                         |
| Link            | cm-md-link, cm-md-linkMark                        |
| Code            | cm-md-inlineCode, cm-md-codeBlock                 |
| Table           | cm-md-table                                       |
| Horizontal Rule | cm-md-horizontalRule                              |

Note, you often need to use the [!important](https://developer.mozilla.org/en-US/docs/Web/CSS/important) syntax to make sure your style sheets have higher priority than built-in ones (not always the case).

## Theming Mechanisms

Please note that this is not intended to replace the theming system or extension system, and there are situations that this approach cannot help with.

To keep the app simple, we are not going to add more themes or theming mechanisms, check out [#486](https://github.com/MarkEdit-app/MarkEdit/issues/486) to learn more.

## Leveraging Symbolic Links

The customization files mentioned above can be symbolic linked. For example, you can create a symbolic link like this:

```
ln -s ~/Library/Mobile\ Documents/com~apple~CloudDocs/MarkEdit/editor.css ~/Library/Containers/app.cyan.markedit/Data/Documents/editor.css
```

In that case, these files can be synced across devices via iCloud. After creating the symbolic link, you will need to grant access to the folder, because MarkEdit is sandboxed and only has access to user selected folders:

<img alt="Grant Folder Access" width="540" src="https://github.com/MarkEdit-app/MarkEdit/assets/6745066/b965d6b4-2315-416f-9156-43f8aa22549c">

Select the folder that contains the original file and restart the app to take effect. In our example, it should be the folder in the iCloud container.

For more details, please check out [#537](https://github.com/MarkEdit-app/MarkEdit/issues/537).

> Note, you will have to use `ln -s`, creating an alias in Finder would not work the same way.