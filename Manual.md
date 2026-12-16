## Making MarkEdit the Default

As a sandboxed app, MarkEdit cannot set itself as the default app for opening Markdown files. Here's how to set it manually:

- Select a Markdown file in Finder
- Press ⌘ I
- Select MarkEdit in the `Open with:` section
- Click `Change All...` and confirm

<img width="372" alt="Making MarkEdit the Default" src="https://user-images.githubusercontent.com/6745066/216829538-c08db76b-7251-4347-9d77-3002a14110b9.png">

## Language Packs

Community language packs let you use MarkEdit in languages that aren't built into the app. Anyone can [add a language or improve a translation](https://github.com/MarkEdit-app/localizations#working-with-a-translation) without waiting for the next MarkEdit release.

To install a pack in MarkEdit v1.39.0 or later:

1. Choose `MarkEdit` > `Get Language Packs…` or visit the [language pack directory](https://markedit-app.github.io/localizations/).
2. Download a pack and double-click the `.markeditlang` file.
3. Choose `Install and Relaunch` to apply it, or `Cancel` to keep your current language.

An installed pack takes priority over your macOS language preferences. To switch languages or update a translation, download and install a pack from the directory. It replaces the previous one.

Once a pack is installed, `Get Language Packs…` changes to `Restore Default Language…`. To remove the pack, choose this command and confirm `Restore and Relaunch`. Look for the globe below Settings in the `MarkEdit` menu. The command uses your preferred built-in language, even when the rest of the app is in another language.

`MarkEdit` > `Developer` > `Launch Safe Mode` temporarily ignores the pack without removing it. To replace or remove it manually, quit MarkEdit, replace or delete `~/Library/Containers/app.cyan.markedit/Data/Documents/user.markeditlang`, then reopen MarkEdit.

> [!NOTE]
>
> If you use [custom toolbar items](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#editorcustomtoolbaritems), `actionName` and `menuName` must match the displayed menu titles. You may need to update them after changing languages.

## Quick Search

Press ⇧ ⌘ O or choose `File` > `Quick Search…` to search recent and bookmarked files, headings and text in the current document, and menu commands.

<img width="720" alt="Quick Search" src="https://github.com/user-attachments/assets/47aeb577-315f-4704-a59c-ac6ff6dd8585" />

Type to search, use ↑ / ↓ to select a result, and press Return to open it or run the command. Press Esc to dismiss. Use the filter menu to narrow your search.

To include more files and folders, [add file bookmarks](#managing-file-bookmarks).

> [!TIP]
>
> In app settings, you can always set "New Window Behavior" to Quick Search.

## Managing File Bookmarks

Bookmarks let MarkEdit remember access to files and folders outside its sandbox. Manage them in `File` > `Bookmarks`:

- `Add Bookmarks…`: select one or more files or folders to grant access.
- Choose a bookmark to `Reveal in Finder` or `Revoke Bookmark`.
- `Revoke All`: remove all bookmarks.

Revoking bookmarks does not delete files.

## Preview Mode

For HTML preview functionality, including side-by-side view, refer to the [MarkEdit-preview](https://github.com/MarkEdit-app/MarkEdit-preview) extension.

<img width="520" alt="Preview Mode" src="https://github.com/user-attachments/assets/03e0b475-52cd-4590-88ca-41a2649621a5">

## Inline Predictive Text

MarkEdit fully supports [inline predictions](https://support.apple.com/guide/mac-help/mchlp2299/mac) on macOS Sonoma.

<img width="240" alt="Inline Predictive Text" src="https://github.com/MarkEdit-app/MarkEdit/assets/6745066/7a8e8cdf-ed3c-49b1-ba21-60296d640813">

You can also press the right Option key to accept a suggestion without **adding any punctuation**.

## Writing Tools

MarkEdit also fully supports [Writing Tools](https://www.apple.com/apple-intelligence/) on macOS Sequoia.

<img width="680" alt="Writing Tools" src="https://github.com/user-attachments/assets/2107517b-906e-4c4e-b3f0-039cc90da628">

The system provides several ways to access Writing Tools, and you can also customize the toolbar like this:

<img width="295" alt="Customized Toolbar" src="https://github.com/user-attachments/assets/86deaba5-0152-4df8-b3c7-1891e507f3af">

Writing Tools are available on all ARM-based Macs (Apple silicon). See Apple's documentation to learn more.

## Command-line Tool to Open Files

MarkEdit doesn't have a built-in command-line tool, but you can open a file from Terminal with:

```sh
open -a MarkEdit /file/path.md
```

You can create a `shell alias` to use it as `markedit /file/path.md`:

```
alias markedit="open -a MarkEdit"
```

Alternatively, you could also add this script to `/usr/local/bin/markedit`:

```sh
#!/bin/bash

open -a MarkEdit $1
```

After running `chmod 755` on this file, you can use `markedit /file/path.md` to open files. [Learn more](https://github.com/MarkEdit-app/MarkEdit/issues/18).

## Navigating Table of Contents

When working with large documents, you can navigate between section headings using these keyboard shortcuts:

- ⌥ ⌘ O to open the menu (and arrow keys to navigate)
- ⌥ ⌘ ↑ to select the previous section
- ⌥ ⌘ ↓ to select the next section

> [!NOTE]
>
> The ⌥ ⌘ O shortcut requires the `Table of Contents` item to be available on the toolbar.

## Multi-caret Editing

You can easily create multiple selections by holding ⌘ while selecting text.

<img width="624" alt="Multi-caret Editing" src="https://user-images.githubusercontent.com/6745066/216883792-24be7e98-1c84-4664-896e-bbceb57e3026.png">

MarkEdit also lets you select a rectangular block of text by holding ⌥ while selecting.

> [!TIP]
>
> You can also right-click and choose `Select All Occurrences` to edit every occurrence at once.

## Code Folding

Hover over the line-number gutter to fold section headings, code blocks, and other elements.

<img width="624" alt="Code Folding" src="https://user-images.githubusercontent.com/6745066/216884345-ac05942a-7f30-4e83-9c79-fc5ca4f672a1.png">

## Word Completion

MarkEdit supports word completion. Press `option-esc` or `fn-F5` to complete your input:

<img width="624" alt="Word Completion" src="https://user-images.githubusercontent.com/6745066/222957391-2f38da6d-7270-4404-a387-991327265679.png">

In this mode, use the `arrow` keys (or `ctrl-n` and `ctrl-p`) to navigate between items, `enter` or `tab` to accept a suggestion, and `esc` to dismiss the panel.

If you rely on this feature heavily, it's recommended to enable `Suggest while typing`:

<img width="624" alt="Autocomplete" src="https://user-images.githubusercontent.com/6745066/224248273-02c95a9e-f918-48ad-931c-c4685d2c6880.png">

> [!TIP]
>
> MarkEdit also autocompletes internal anchors (type `#`), footnotes (type `^`), and files (type `.` or `/`) inside links.
>
> “Speak selection” also uses `option-esc`, see https://support.apple.com/guide/mac-help/mh27448/mac for details.

## Built-in Text Checker

MarkEdit supports all native text-checking features. You can toggle them from `Spelling and Grammar` in the `Edit` menu.

<img width="307" alt="Built-in Text Checker" src="https://user-images.githubusercontent.com/6745066/216821340-d1eec8d8-288d-4d4a-9a9e-99218b18c577.png">

If you rely heavily on automatic spelling correction, we recommend setting `Render Invisibles` to `selection` for better autocorrect performance.

> [!TIP]
>
> Alternatively, right-click in the editing area to access these options.

## Statistics View

MarkEdit has a built-in statistics view:

<img width="320" alt="Statistics" src="https://github.com/MarkEdit-app/MarkEdit/assets/6745066/2e13e923-7b08-42b4-9cf0-55e5bc8cc2bb">

To keep the UI clean, this view is hidden by default. To enable it, right-click the toolbar and select Customize Toolbar:

<img width="280" alt="image" src="https://github.com/MarkEdit-app/MarkEdit/assets/6745066/aaa7aa8c-2f86-4d4e-813f-d21596205187">

You can also open it by pressing ⇧ ⌘ I. Press the shortcut again to dismiss it.

### Custom Statistics Rules

Define custom counting rules for the Statistics panel in:

```
~/Library/Containers/app.cyan.markedit/Data/Documents/statistics-rules.json
```

Each rule has three fields:

| Field | Type | Description |
|-------|------|-------------|
| `title` | String | Label shown in the Statistics panel |
| `icon` | String | [SF Symbol](https://developer.apple.com/sf-symbols/) name |
| `pattern` | String | Regular expression pattern to match |

Rules with zero matches are automatically hidden. Example:

```json
[
  {
    "title": "CJK Characters",
    "icon": "character.textbox.zh",
    "pattern": "[\\p{Han}\\u{3000}-\\u{303F}\\u{FF01}-\\u{FF60}\\u{FE30}-\\u{FE4F}\\u{2018}-\\u{201F}\\u{2013}\\u{2014}\\u{2026}]"
  }
]
```

## Using URL Schemes

You can open MarkEdit from other apps using the URL scheme `markedit://`.

To create new files, set parameters like this:

```
markedit://new-file?filename=[filename]&initial-content=[initial-content]
```

Both `filename` and `initial-content` are optional and must be properly URL-encoded.

To bring up the open panel, use:

```
markedit://open
```

To open a file with its path, use:

```
markedit://open?path=[file-path]
```

To install extensions, use:

```
markedit://install-extension?id=[id]
markedit://install-extension?url=[url]
```

See [MarkEdit Extensions](https://markedit-app.github.io/extensions/) for examples.

## Extension Credentials

Extensions can use MarkEdit's secret storage API to keep passwords, tokens, and other credentials in macOS Keychain instead of plain-text settings. macOS encrypts items under each extension's ID.

Every read requires approval. The dialog shows the extension, script location, and credential key. **Allow Once** approves only that read; **Cancel** denies it. Only approve trusted extensions: they can use or transmit retrieved credentials.

### Managing Saved Credentials

In [**Keychain Access**](https://support.apple.com/guide/keychain-access/what-is-keychain-access-kyca1083/mac), search for `app.cyan.markedit.extension-secrets` to find credentials saved by MarkEdit extensions. The service name ends with the extension ID, and **Account** contains the credential's key. You can view or delete these items there.

## System Extensions

### Quick Look Extension

MarkEdit has a Quick Look extension that provides syntax highlighting for Markdown files in Finder.

To enable it, go to `System Settings` > `General` > `Login Items & Extensions` and make sure MarkEdit's `Quick Look` extension is enabled.

The Quick Look extension is intentionally kept simple. It is much smaller than the main app, does not include every feature, and does not share the main app's configuration.

> [!NOTE]
>
> Use [Quick Look Doctor](https://markedapp.com/ql/doctor/) to ensure MarkEdit is set as the handler for Markdown files. This covers conflicts with both third-party apps and Apple's native Markdown preview introduced in macOS 27.3. See [#448](https://github.com/MarkEdit-app/MarkEdit/issues/448) and [#1863](https://github.com/MarkEdit-app/MarkEdit/issues/1863) for more details.
>
> With the latest [MarkEdit-preview](https://github.com/MarkEdit-app/MarkEdit-preview) extension, Quick Look can also render Markdown as HTML.

### Finder Extension

MarkEdit has a Finder extension for quickly creating untitled text files from either the contextual menu or the toolbar.

To enable it, go to `System Settings` > `General` > `Login Items & Extensions` and make sure MarkEdit's `File Provider` extension is enabled.

> [!WARNING]
>
> This feature is deprecated and will be removed from the app. See [#1627](https://github.com/MarkEdit-app/MarkEdit/issues/1627) for details.

## Pandoc

MarkEdit doesn't support exporting Markdown files to formats such as PDF or Microsoft Word. Instead, you can copy `Pandoc` commands in MarkEdit and paste them into `Terminal` to run them.

<img width="200" alt="Pandoc" src="https://user-images.githubusercontent.com/6745066/216821457-b2eca000-15e8-4c77-b399-9cab872d2985.png">

We cannot improve on what Pandoc already does. If you write Markdown on macOS, you should try [Pandoc](https://pandoc.org/). For detailed instructions, refer to its official user manual.

The Pandoc [defaults file](https://pandoc.org/MANUAL.html#defaults-files) is located at `~/Library/Containers/app.cyan.markedit/Data/Documents/pandoc.yaml`. You can change its options and variables to suit your needs.

> [!TIP]
>
> See [#1464](https://github.com/MarkEdit-app/MarkEdit/issues/1464) for math rendering preferences.
>
> You can also use [mdfmt](https://github.com/mnott/mdfmt), created by [@mnott](https://github.com/mnott). More details are available [here](https://github.com/MarkEdit-app/MarkEdit/issues/1341).

## Customizing The Editor

MarkEdit keeps the UI clean while still providing a subtle way to customize the app through these files:

```
~/Library/Containers/app.cyan.markedit/Data/Documents/editor.css
~/Library/Containers/app.cyan.markedit/Data/Documents/editor.js
~/Library/Containers/app.cyan.markedit/Data/Documents/settings.json
```

For details, please check out [Customization](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization).

## Shortcuts Remapping

By leveraging the `App Shortcuts` feature provided by macOS, you can assign a key combination to a function, as long as it is available as a menu bar item. For example:

<img width="827" alt="App Shortcuts" src="https://github.com/MarkEdit-app/MarkEdit/assets/6745066/35076b1c-5035-48f1-a92e-4a17260d25fb">

Learn more: [Create keyboard shortcuts for apps on Mac](https://support.apple.com/guide/mac-help/create-keyboard-shortcuts-for-apps-mchlp2271/mac).

## Resetting Preferences

To discard your settings changes and return to the initial state, run this command and restart the app:

```
defaults delete app.cyan.markedit
```

> [!NOTE]
>
> The preferences file will be re-created, and other user data, such as documents, will not be affected.

## Debug Files

MarkEdit stores recovery and diagnostic files in:

```text
~/Library/Containers/app.cyan.markedit/Data/Documents/debug/
```

These files stay local. MarkEdit does not upload them. They are enabled in release builds too.

| File | Purpose |
| --- | --- |
| `last-edited.md` | A text-only recovery copy, updated during document synchronization, such as saving, autosaving, or closing an untitled document. Shared across all documents; may contain unsaved text. |
| `user-settings.xml` | A settings snapshot written shortly after launch. May include personal preferences and paths. |
| `last-crash.log` | Details of the last uncaught Objective-C exception. Not every crash produces this file. |

Files remain until overwritten or deleted. Discarding changes, quitting MarkEdit, or deleting the original document does not clear them.

To recover text, copy `last-edited.md` elsewhere before editing further. It is not a full backup.

To opt-out, set [general.disableDebugFiles](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#generaldisabledebugfiles) to `true`.

## Advanced Topics

If you would like to manipulate text like a Pro, please check out [MarkEdit-api](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#markedit-api) and [Text Processing](https://github.com/MarkEdit-app/MarkEdit/wiki/Text-Processing).
