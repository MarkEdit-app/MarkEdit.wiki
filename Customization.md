> [!NOTE]
>
> This page is for those looking to customize the appearance and behavior of MarkEdit (as a user). To make changes to MarkEdit (as a developer), refer to [Development Guide](https://github.com/MarkEdit-app/MarkEdit/wiki/Development).
>
> For contributors: please read [Philosophy](https://github.com/MarkEdit-app/MarkEdit/wiki/Philosophy) and [Why MarkEdit](https://github.com/MarkEdit-app/MarkEdit/wiki/Why-MarkEdit) before submitting PRs that introduce behavioral changes.

## Entries

MarkEdit relies on these files to customize some behaviors, including the editor and some advanced settings:

```
~/Library/Containers/app.cyan.markedit/Data/Documents/editor.css
~/Library/Containers/app.cyan.markedit/Data/Documents/editor.js
~/Library/Containers/app.cyan.markedit/Data/Documents/pandoc.yaml
~/Library/Containers/app.cyan.markedit/Data/Documents/statistics-rules.json
~/Library/Containers/app.cyan.markedit/Data/Documents/settings.json
```

You can add your own style sheets and JavaScript code to override appearance and behavior.

These files live in the `Documents` folder of MarkEdit, you can also open the folder from the main menu:

<img alt="Open Documents Folder" width="510" src="https://github.com/user-attachments/assets/4d0b0621-355f-469b-b5b5-2a9c23721444">

Note they only affect the main app, the appearance and behavior of the [Quick Look extension](https://github.com/MarkEdit-app/MarkEdit/wiki/Manual#quick-look-extension) is not customizable.

> [!TIP]
>
> After editing these files, restart the app to make them take effect. To debug editor customizations, right click the editor, select `Inspect Element` to show the web inspector (or press `Option-Command-I`).
>
> For `pandoc.yaml` and `statistics-rules.json`, learn more [here](https://github.com/MarkEdit-app/MarkEdit/wiki/Manual).

## Editor Appearance and Behavior

To change the appearance, just open `editor.css` and put your custom style sheets there.

For example, this style sheet enables "readable width" for the editor, it looks nicer when you prefer to edit files in full screen.

```css
.cm-content {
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

If you have lots of customizations and would like to manage them separately, there are now two folders:

```
~/Library/Containers/app.cyan.markedit/Data/Documents/styles
~/Library/Containers/app.cyan.markedit/Data/Documents/scripts
```

Put your `.css` and `.js` files in there and you're done. Please note that the order of code injection is not guaranteed.

## MarkEdit-api

Inspired by [#627](https://github.com/MarkEdit-app/MarkEdit/issues/627), MarkEdit now supports programmable interfaces as [MarkEdit-api](https://github.com/MarkEdit-app/MarkEdit-api).

There is a global object called `MarkEdit` that offers many interfaces, here are some of them:

```ts
interface MarkEdit {
  // CodeMirror EditorView instance of the current editor.
  editorView: EditorView;
  // Convenient text editing interfaces.
  editorAPI: TextEditable;
  // Add an extension to MarkEdit.
  addExtension: (extension: Extension) => void;
  // CodeMirror modules used by MarkEdit.
  codemirror: { view, state, language, commands, search };
  // Lezer modules used by MarkEdit.
  lezer: { common, highlight, lr },
  // ...
}
```

You can take control of the editor by leveraging [CodeMirror extensions](https://codemirror.net/docs/extensions/).

For a complete example, refer to [Example (Markdown Table Editor)](https://github.com/MarkEdit-app/MarkEdit-mte) and [MarkEdit Extensions](https://markedit-app.github.io/extensions/#extensions).

### Custom Themes

To keep the app simple, we are not going to add more built-in themes.

If you want to build your own themes, the best way to do it is to rely on the [markedit-theming](https://github.com/MarkEdit-app/MarkEdit-theming) package.

Refer to [MarkEdit Themes](https://markedit-app.github.io/extensions/#themes) for examples.

## Advanced Settings

As [mentioned](https://github.com/MarkEdit-app/MarkEdit/wiki/Philosophy#keep-the-app-dead-simple-make-settings-minimum), we would like to keep settings clean, but we have noticed an increasing demand for more settings.

> [!TIP]
>
> You can press `Shift-Command-Comma` to quickly edit this file with your default text editor.
>
> You can add the [schema](https://github.com/MarkEdit-app/schemas/raw/refs/heads/main/settings.json) to your JSON editor (like VS Code) to have this file fully typed.

The `~/Library/Containers/app.cyan.markedit/Data/Documents/settings.json` file was introduced for that purpose, these settings are for Pro users and are not visible in the Settings panel. For example:

```json
{
  "editor.autoCharacterPairs" : true,
  "editor.autoSaveWhenIdle" : false,
  "editor.closeAlwaysConfirmsChanges" : false,
  "editor.restoreLastSelection" : true,
  "editor.indentBehavior" : "never",
  "editor.writingToolsBehavior" : "limited",
  "editor.undoGroupingInterval" : 300,
  "editor.headerFontSizeDiffs" : [5, 3, 1],
  "editor.visibleWhitespaceCharacter" : "·‌",
  "editor.visibleLineBreakCharacter" : "¬",
  "editor.searchNormalizers" : {
    "[‘’]" : "'",
    "[“”]" : "\""
  },
  "editor.nativeSearchQuerySync" : false,
  "editor.toolbarTranslucency" : "default",
  "editor.customToolbarItems" : [],
  "general.updateBehavior" : "quiet",
  "general.defaultOpenDirectory" : "~/Downloads",
  "general.defaultSaveDirectory" : "~/Desktop",
  "general.disableOpenPanelOptions" : true,
  "general.disableCorsRestrictions" : true,
  "general.disabledWebKitFeatures" : [],
  "general.preferredTerminalApp" : null,
  "general.mainWindowHotKey" : {
    "key" : "M",
    "modifiers" : [
      "Shift",
      "Command",
      "Option"
    ]
  }
}
```

The file must be a valid JSON format and follow the spec strictly.

Key values are all optional, but if they exist, they must follow the specification. Here are two examples of invalid key values in `settings.json`:

```
"editor.autoCharacterPairs" : "yes" // The value type is not boolean
"editor.indentBehavior" : "all"     // The value is not recognized
```

We don't like error-tolerant design, invalid key values will cause the entire `settings.json` file to be invalid.

### editor.autoCharacterPairs

Whether to automatically wrap selections with characters like `[]`, `**`, etc.

> If not provided, the default behavior is to wrap.

### editor.autoSaveWhenIdle

Whether to save changes explicitly after stop typing for a while.

When enabled, the editor does not show an "Edited" label after making changes.

This feature requires `editor.closeAlwaysConfirmsChanges` to be disabled.

> If not provided, the default behavior is not to do that.

### editor.closeAlwaysConfirmsChanges

Basically "Ask to keep changes when closing documents" in system settings, except that this is for MarkEdit only.

> If not provided, the default behavior respects the system decision.

### editor.restoreLastSelection

Whether to restore the selection range from the previous edit session.

> If not provided, the default behavior is to restore.

### editor.indentBehavior

Whether to indent paragraphs or lines, similar to list items.

Possible values are (letter case matters): `paragraph` to indent all paragraphs, `line` to indent all lines, and `never` to opt it out.

> If not provided, the default behavior is not to do that.

### editor.writingToolsBehavior

For macOS Sequoia and higher, controls the [Writing Tools](https://www.apple.com/apple-intelligence/) behavior.

Possible values are (letter case matters): `complete` for an inline experience, `limited` for a panel experience, and `none` to opt it out.

> If not provided, the default behavior respects the system decision.

### editor.undoGroupingInterval

Maximum time in milliseconds between edits for them to be grouped into a single undo step.

> If not provided, the default value is 300ms.

### editor.headerFontSizeDiffs

An array of numbers to dynamically increase the font size of headers (from heading 1 to heading 6).

> If not provided, the default values are [5, 3, 1]. For example, if the body text is 15px, heading 1 will be 20px.

## editor.visibleWhitespaceCharacter

Character used to render whitespaces, takes effect only when "Render Invisibles" is enabled.

> If not provided, `·` is used. To hide them, use an empty string.

## editor.visibleLineBreakCharacter

Character used to render line breaks, takes effect only when "Render Invisibles" is enabled.

> If not provided, `¬` is used. To hide them, use an empty string.

## editor.searchNormalizers

A key-value map to provide normalizers for search queries, use a regex pattern as the key and the replacement string as the value.

For example, you can use the below configuration to ignore the difference between curly quotes and straight quotes:

```json
{
  "[‘’]" : "'",
  "[“”]" : "\""
}
```

> If not provided, the default value is empty.

### editor.nativeSearchQuerySync

Whether to sync the search query from native apps. For example, automatically populates the search bar with the query you entered in TextEdit.

> If not provided, the default is to ignore them.

### editor.toolbarTranslucency

Change the toolbar translucency, presets: `readable`, `default`, or `vibrant`.

To fine-tune, a custom 3-value number string is supported as `backdropBlur, tintedOpacity, plainOpacity`.

For example, `default` internally resolves to `8, 0.7, 0.4`.

This requires macOS Tahoe or later.

> If not provided, the default value is `default`.

### editor.customToolbarItems

Define customized toolbar items like this:

```json
[
  {
    "title" : "View Mode",
    "icon" : "eye",
    "menuName" : "View Mode"
  }
]
```

The `menuName` value must refer to a valid submenu in the main menu. If the menu item represents an action, specify `actionName` instead.

The `icon` value must be a valid [SF Symbol](https://developer.apple.com/sf-symbols/) name. You can browse available symbols using the official SF Symbols app or [third-party websites](https://hotpot.ai/free-icons).

> After adding these items, relaunch the app and customize the toolbar to use them.

### general.updateBehavior

Defines the behavior for presenting new app versions, valid values: `never`, `quiet`, `notify`, and `automatic` (installs on next launch).

> If not provided, the default value is `quiet`.

### general.checksForUpdates

Whether to check for updates, set to `false` to disable automatic updates.

> [!WARNING]
>
> Deprecated, use [general.updateBehavior](#generalupdatebehavior) instead.

### general.defaultOpenDirectory

The default directory for opening files. For example, always open files from `~/Downloads`.

> If not provided, the default behavior is to use the last accessed directory.

### general.defaultSaveDirectory

The default directory for saving files. For example, always open files from `~/Desktop`.

> If not provided, the default behavior is to use the last accessed directory.

### general.disableOpenPanelOptions

Whether to disable options in the file open panel.

> If not provided, the default value is true in macOS Tahoe and later because having it can lead to performance issues.

### general.disableCorsRestrictions

Whether to disable [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) restrictions and allow [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) to work with any URL.

> If not provided, CORS restrictions are not enforced.

### general.disabledWebKitFeatures

An array of feature names to disable in WebKit. See [UnifiedWebPreferences.yaml](https://github.com/WebKit/WebKit/blob/main/Source/WTF/Scripts/Preferences/UnifiedWebPreferences.yaml) for the full list of names.

For example: `["NotificationsEnabled", "PushAPIEnabled"]`.

> If not provided, the default value is an empty array.

### general.preferredTerminalApp

The bundle identifier of the preferred terminal application, used to execute Pandoc commands. For example, `"com.apple.Terminal"`.

> If not provided, MarkEdit detects installed popular terminal apps.

### general.mainWindowHotKey

Define a hotkey to toggle the visibility of the main window. It must be in the following format (letter case matters):

```json
{
  "key" : "M",
  "modifiers" : [
    "Shift",
    "Command",
    "Option"
  ]
}
```

For printable characters, just use their uppercase form. For example, `M`, `F`, `=`, `.`, etc.

For non-printable characters, user their names. For example, `Tab`, `Return`, `F1` etc. (Check [here](https://github.com/MarkEdit-app/MarkEdit/blob/main/MarkEditMac/Sources/Main/AppHotKeys.swift#L144) for a list of all valid keys.)

Valid modifiers are `Shift`, `Control`, `Command`, and `Option`; the order does not matter.

> If not provided, the app will not register a global hotkey.

## References

If you are new to front-end development, we recommend documentations from Mozilla: [CSS reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference) and [JavaScript reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference).

To have the best experience in both light mode and dark mode, we recommend taking a look [Dark Mode in CSS](https://css-tricks.com/dark-modes-with-css/) and [Dark Mode Support in WebKit](https://webkit.org/blog/8840/dark-mode-support-in-webkit/).

Since we use a CodeMirror editor, you can check out the [styling guide](https://codemirror.net/examples/styling/) to learn selectors used in CodeMirror.

Also, we enabled [classHighlighter](https://lezer.codemirror.net/docs/ref/#highlight.classHighlighter) to have stable classes for tokens, prefixed with `tok-`. Please check out the documentation to learn details.

### Markdown Syntax Classes

Markdown elements in MarkEdit generally have a class name with a `cm-md-` prefix. Here is a quick reference:

| Element         | Classes                                                   |
|-----------------|-----------------------------------------------------------|
| Heading         | cm-md-header, cm-md-heading1, cm-md-heading2, ...         |
| Bold            | cm-md-bold                                                |
| Italic          | cm-md-italic                                              |
| Strikethrough   | cm-md-strikethrough                                       |
| Blockquote      | cm-md-quote, cm-md-quoteMark                              |
| List Mark       | cm-md-listMark                                            |
| Task            | cm-md-taskMarker, cm-md-taskMarker-checked, -unchecked    |
| URL             | cm-md-url                                                 |
| Link            | cm-md-link, cm-md-linkMark                                |
| Code            | cm-md-inlineCode, cm-md-codeBlockWrapper, cm-md-codeBlock |
| Table           | cm-md-tableWrapper, cm-md-table                           |
| Front Matter    | cm-md-frontMatterWrapper, cm-md-frontMatter               |
| Horizontal Rule | cm-md-horizontalRule                                      |

Note, you often need to use the [!important](https://developer.mozilla.org/en-US/docs/Web/CSS/important) syntax to make sure your style sheets have higher priority than built-in ones (not always the case).

For example, to customize the font used for code blocks:

```css
.cm-md-codeBlock, .cm-md-codeBlock * {
  font-family: Menlo !important;
}
```

## Leveraging Symbolic Links

The customization files mentioned above can be symbolic linked. For example, you can create a symbolic link like this:

```
ln -s ~/Library/Mobile\ Documents/com~apple~CloudDocs/MarkEdit/editor.css ~/Library/Containers/app.cyan.markedit/Data/Documents/editor.css
```

In that case, these files can be synced across devices via iCloud. After creating the symbolic link, you will need to [grant access](#grant-folder-access) to the folder: select the folder that contains the original file and restart the app to take effect. In our example, it should be the folder in the iCloud container.

For more details, please check out [#537](https://github.com/MarkEdit-app/MarkEdit/issues/537).

> [!NOTE]
>
> Note, you will have to use `ln -s`, creating an alias in Finder would not work the same way.

## Grant Folder Access

MarkEdit is sandboxed and only has access to user selected folders (there's an [exception](https://github.com/MarkEdit-app/MarkEdit/blob/main/MarkEditMac/Info.entitlements#L13) applied but may not work reliably), this step is necessary when we cannot access files outside the app sandbox.

<img alt="Grant Folder Access" width="510" src="https://github.com/user-attachments/assets/4ad9ffbb-d346-4d5d-b257-cd13657365fd">

To revoke access of granted folders, open the Terminal app and run:

```
defaults delete app.cyan.markedit general.granted-folder-bookmark
```

> [!TIP]
>
> The entry can also be found from the "File" menu.
