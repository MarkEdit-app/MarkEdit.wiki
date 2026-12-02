> [!NOTE]
>
> This page is for users who want to customize MarkEdit's appearance and behavior. Developers who want to modify MarkEdit itself should refer to the [Development Guide](https://github.com/MarkEdit-app/MarkEdit/wiki/Development).
>
> For contributors: please read [Philosophy](https://github.com/MarkEdit-app/MarkEdit/wiki/Philosophy) and [Why MarkEdit](https://github.com/MarkEdit-app/MarkEdit/wiki/Why-MarkEdit) before submitting PRs that introduce behavioral changes.

## Entries

MarkEdit uses the following files for editor customizations and advanced settings:

```
~/Library/Containers/app.cyan.markedit/Data/Documents/editor.css
~/Library/Containers/app.cyan.markedit/Data/Documents/editor.js
~/Library/Containers/app.cyan.markedit/Data/Documents/pandoc.yaml
~/Library/Containers/app.cyan.markedit/Data/Documents/statistics-rules.json
~/Library/Containers/app.cyan.markedit/Data/Documents/settings.json
```

You can add your own style sheets and JavaScript code to override the app's appearance and behavior.

These files are located in MarkEdit's `Documents` folder, which you can also open from the main menu:

<img alt="Open Documents Folder" width="510" src="https://github.com/user-attachments/assets/4d0b0621-355f-469b-b5b5-2a9c23721444">

They affect only the main app. The appearance and behavior of the [Quick Look extension](https://github.com/MarkEdit-app/MarkEdit/wiki/Manual#quick-look-extension) cannot be customized.

> [!TIP]
>
> After editing these files, restart the app for the changes to take effect. Fresh registry CSS theme installations and switching in Settings do **not** require a restart (v1.38.0+). Updating a JavaScript theme to CSS requires one relaunch to remove the old script's styling.
>
> To debug editor customizations, right-click the editor and select `Inspect Element` to open the web inspector, or press `Option-Command-I`.
>
> For `pandoc.yaml` and `statistics-rules.json`, learn more [here](https://github.com/MarkEdit-app/MarkEdit/wiki/Manual).

## Editor Appearance and Behavior

In v1.38.0+, installed CSS themes appear alongside built-in themes in **Settings**. Choose your light and dark themes there; switching is immediate.

For personal styling, open `editor.css` and add your custom style sheets.

For color themes and semantic styling without relying on `!important`, see [Theming](https://github.com/MarkEdit-app/MarkEdit/wiki/Theming) (MarkEdit v1.38.0+).

For example, this style sheet gives the editor a more readable width when editing files in full screen.

```css
.cm-content {
  margin: 0 auto !important;
  max-width: 800px !important;
}
```

If you prefer wider margins when line numbers are hidden, try this:

```css
.cm-content {
  margin-left: 20px !important;
  margin-right: 20px !important;
}
```

Use `editor.js` to customize behavior. You can interact with `window.editor`; for all available interfaces, refer to [index.ts](https://github.com/MarkEdit-app/MarkEdit/blob/main/CoreEditor/index.ts).

For an advanced example that uses both files to add a width guide to the editor, see [#416](https://github.com/MarkEdit-app/MarkEdit/issues/416#issuecomment-1825766637).

If you have lots of customizations and would like to manage them separately, there are now two folders:

```
~/Library/Containers/app.cyan.markedit/Data/Documents/styles
~/Library/Containers/app.cyan.markedit/Data/Documents/scripts
```

For manual installation, place `.css` and `.js` files in these folders, then restart MarkEdit. CSS files without matching registry metadata remain ordinary customization, not selectable themes.

To add a theme to Settings instead, install a CSS theme from the [theme registry](https://markedit-app.github.io/extensions/#themes). A fresh installation selects it automatically for its supported appearances, without restarting; future updates preserve your selections.

When updating an existing JavaScript theme to CSS, relaunch to automatically select its replacement for the supported appearances. Themes disabled in Extensions do not change your selections. If several enabled themes migrate together, the last eligible theme in installed order wins each appearance. Legacy theme settings remain stored but are not applied to CSS.

In MarkEdit v1.38.0+, `editor.css` loads after CSS files in `styles`. Keep personal overrides there: they win at equal selector specificity, without changing installed theme files. Higher-specificity rules and `!important` can still win. This precedence applies to CSS files, not styles added by JavaScript.

## MarkEdit-api

Inspired by [#627](https://github.com/MarkEdit-app/MarkEdit/issues/627), MarkEdit now provides programmable interfaces through [MarkEdit-api](https://github.com/MarkEdit-app/MarkEdit-api).

The global `MarkEdit` object provides many interfaces, including:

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

You can control the editor through [CodeMirror extensions](https://codemirror.net/docs/extensions/).

For a complete example, refer to [Example (Markdown Table Editor)](https://github.com/MarkEdit-app/MarkEdit-mte) and [MarkEdit Extensions](https://markedit-app.github.io/extensions/#extensions).

### Custom Themes

To keep the app simple, we do not plan to add more built-in themes.

For new themes, prefer [native CSS theming](https://github.com/MarkEdit-app/MarkEdit/wiki/Theming), available in MarkEdit v1.38.0 or later. Registry CSS themes behave like built-ins in Settings, switch without restarting, and need only a stylesheet rather than JavaScript or a theming framework.

Existing CodeMirror/JavaScript themes remain supported through [markedit-theming](https://github.com/MarkEdit-app/MarkEdit-theming), which is also useful for customization beyond the semantic CSS controls.

Refer to [MarkEdit Themes](https://markedit-app.github.io/extensions/#themes) for examples.

## Advanced Settings

As [mentioned](https://github.com/MarkEdit-app/MarkEdit/wiki/Philosophy#keep-the-app-dead-simple-make-settings-minimum), we want to keep the settings clean, but we have seen growing demand for more options.

> [!TIP]
>
> You can press `Shift-Command-Comma` to quickly edit this file with your default text editor.
>
> You can add the [schema](https://github.com/MarkEdit-app/schemas/raw/refs/heads/main/settings.json) to a JSON editor such as VS Code for type information and validation.

The `~/Library/Containers/app.cyan.markedit/Data/Documents/settings.json` file provides these additional options. They are intended for advanced users and do not appear in the Settings panel. For example:

```json
{
  "editor.autoCharacterPairs" : true,
  "editor.autoSaveWhenIdle" : false,
  "editor.closeAlwaysConfirmsChanges" : false,
  "editor.restoreLastSelection" : true,
  "editor.indentBehavior" : "never",
  "editor.writingToolsBehavior" : "limited",
  "editor.writingToolsAffordance" : "systemDefault",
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
  "general.disableDebugFiles" : false,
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

The file must contain valid JSON and strictly follow the specification.

All keys are optional, but any values you provide must follow the specification. Here are two examples of invalid values in `settings.json`:

```
"editor.autoCharacterPairs" : "yes" // The value type is not boolean
"editor.indentBehavior" : "all"     // The value is not recognized
```

MarkEdit uses strict validation, so any invalid value makes the entire `settings.json` file invalid.

### editor.autoCharacterPairs

Controls whether selections are automatically wrapped with characters such as `[]` and `**`.

> If not provided, the default behavior is to wrap.

### editor.autoSaveWhenIdle

Controls whether changes are saved after you stop typing for a while.

When enabled, the editor does not show an "Edited" label after making changes.

This feature requires `editor.closeAlwaysConfirmsChanges` to be disabled.

> If not provided, changes are not saved automatically.

### editor.closeAlwaysConfirmsChanges

This is equivalent to "Ask to keep changes when closing documents" in System Settings, but applies only to MarkEdit.

> If not provided, the system setting is used.

### editor.restoreLastSelection

Controls whether the selection range from the previous editing session is restored.

> If not provided, the default behavior is to restore.

### editor.indentBehavior

Controls whether paragraphs or lines are indented like list items.

Possible values are (letter case matters): `paragraph` to indent all paragraphs, `line` to indent all lines, and `never` to disable indentation.

> If not provided, indentation is disabled.

### editor.writingToolsBehavior

On macOS Sequoia and later, controls the behavior of [Writing Tools](https://www.apple.com/apple-intelligence/).

Possible values are (letter case matters): `complete` for an inline experience, `limited` for a panel experience, and `none` to disable Writing Tools.

> If not provided, the system setting is used.

### editor.writingToolsAffordance

Controls the visibility of the floating Writing Tools button without disabling Writing Tools itself.

Possible values are (letter case matters): `systemDefault` to follow the system behavior, `alwaysHidden` to always hide the button, and `completeModeOnly` to allow it only when Writing Tools is in `complete` mode.

> If not provided, the system behavior is used.

### editor.undoGroupingInterval

The maximum time, in milliseconds, between edits that are grouped into a single undo step.

> If not provided, the default value is 300ms.

### editor.headerFontSizeDiffs

An array of numbers that dynamically increase the font size of headings, from heading 1 to heading 6.

> If not provided, the default values are [5, 3, 1]. For example, if the body text is 15px, heading 1 will be 20px.

## editor.visibleWhitespaceCharacter

The character used to display whitespace. This setting takes effect only when "Render Invisibles" is enabled.

> If not provided, `·` is used. To hide them, use an empty string.

## editor.visibleLineBreakCharacter

The character used to display line breaks. This setting takes effect only when "Render Invisibles" is enabled.

> If not provided, `¬` is used. To hide them, use an empty string.

## editor.searchNormalizers

A key-value map of search-query normalizers. Use a regular expression as the key and the replacement string as the value.

For example, the following configuration ignores the difference between curly and straight quotes:

```json
{
  "[‘’]" : "'",
  "[“”]" : "\""
}
```

> If not provided, the default value is an empty map.

### editor.nativeSearchQuerySync

Controls whether search queries are synchronized with native apps. For example, it can automatically populate the search bar with a query entered in TextEdit.

> If not provided, search queries from other apps are ignored.

### editor.toolbarTranslucency

Controls the toolbar translucency. Available presets are `readable`, `default`, and `vibrant`.

For finer control, use a custom three-number string in the form `backdropBlur, tintedOpacity, plainOpacity`.

For example, `default` internally resolves to `8, 0.7, 0.4`.

This requires macOS Tahoe or later.

> If not provided, the default value is `default`.

### editor.customToolbarItems

Defines custom toolbar items like this:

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

Controls how new app versions are presented. Valid values are `never`, `quiet`, `notify`, and `automatic` (installs on next launch).

> If not provided, the default value is `quiet`.

### general.checksForUpdates

Controls whether the app checks for updates. Set it to `false` to disable automatic update checks.

> [!WARNING]
>
> Deprecated. Use [general.updateBehavior](#generalupdatebehavior) instead.

### general.defaultOpenDirectory

The default directory for opening files. For example, always open files from `~/Downloads`.

> If not provided, the default behavior is to use the last accessed directory.

### general.defaultSaveDirectory

The default directory for saving files. For example, always save files to `~/Desktop`.

> If not provided, the default behavior is to use the last accessed directory.

### general.disableDebugFiles

Disables all debug files, see: [Debug Files](https://github.com/MarkEdit-app/MarkEdit/wiki/Manual#debug-files).

> If not provided, the default behavior is to allow writing debug files.

### general.disableOpenPanelOptions

Controls whether options in the file-open panel are disabled.

> If not provided, the default value is true on macOS Tahoe and later because enabling these options can cause performance issues.

### general.disableCorsRestrictions

Controls whether [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/CORS) restrictions are disabled, allowing the [Fetch API](https://developer.mozilla.org/en-US/docs/Web/API/Fetch_API) to work with any URL.

> If not provided, CORS restrictions are not enforced.

### general.disabledWebKitFeatures

An array of feature names to disable in WebKit. See [UnifiedWebPreferences.yaml](https://github.com/WebKit/WebKit/blob/main/Source/WTF/Scripts/Preferences/UnifiedWebPreferences.yaml) for the full list of names.

For example: `["NotificationsEnabled", "PushAPIEnabled"]`.

> If not provided, the default value is an empty array.

### general.preferredTerminalApp

The bundle identifier of the preferred terminal app used to run Pandoc commands. For example, `"com.apple.Terminal"`.

> If not provided, MarkEdit detects installed popular terminal apps.

### general.mainWindowHotKey

Defines a hotkey for toggling the visibility of the main window. Use the following format (letter case matters):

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

For printable characters, use their uppercase form. For example, `M`, `F`, `=`, or `.`.

For non-printable characters, use their names. For example, `Tab`, `Return`, or `F1`. See the [list of valid keys](https://github.com/MarkEdit-app/MarkEdit/blob/main/MarkEditMac/Sources/Main/AppHotKeys.swift#L144).

Valid modifiers are `Shift`, `Control`, `Command`, and `Option`; the order does not matter.

> If not provided, the app will not register a global hotkey.

## References

If you are new to frontend development, we recommend Mozilla's [CSS reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference) and [JavaScript reference](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference).

For the best experience in both light and dark modes, we recommend reading [Dark Mode in CSS](https://css-tricks.com/dark-modes-with-css/) and [Dark Mode Support in WebKit](https://webkit.org/blog/8840/dark-mode-support-in-webkit/).

Because MarkEdit uses CodeMirror, you can refer to its [styling guide](https://codemirror.net/examples/styling/) to learn about the available selectors.

We also enable [classHighlighter](https://lezer.codemirror.net/docs/ref/#highlight.classHighlighter) to provide stable token classes prefixed with `tok-`. Refer to its documentation for details.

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

For colors and typography, prefer the [semantic CSS variables](https://github.com/MarkEdit-app/MarkEdit/wiki/Theming) instead of styling these classes directly. Direct selector overrides can still require higher specificity or [!important](https://developer.mozilla.org/en-US/docs/Web/CSS/important), depending on the competing rules.

For example, to customize the font used for code blocks:

```css
.cm-md-codeBlock, .cm-md-codeBlock * {
  font-family: Menlo !important;
}
```

## Leveraging Symbolic Links

The customization files mentioned above can be linked symbolically. For example, you can create a symbolic link like this:

```
ln -s ~/Library/Mobile\ Documents/com~apple~CloudDocs/MarkEdit/editor.css ~/Library/Containers/app.cyan.markedit/Data/Documents/editor.css
```

This allows the files to be synchronized across devices through iCloud. After creating the symbolic link, [grant access](#grant-folder-access) to the folder containing the original file, then restart the app. In this example, select the folder in the iCloud container.

For more details, please check out [#537](https://github.com/MarkEdit-app/MarkEdit/issues/537).

> [!NOTE]
>
> You must use `ln -s`; an alias created in Finder does not work the same way.

## Grant Folder Access

To grant or revoke access to files and folders, see [Managing File Bookmarks](https://github.com/MarkEdit-app/MarkEdit/wiki/Manual#managing-file-bookmarks).
