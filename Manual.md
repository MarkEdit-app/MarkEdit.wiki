## Making MarkEdit the Default

As a sandboxed app, MarkEdit cannot set itself as the default app to open Markdown files, here's how to do it:

- Select a Markdown file in Finder
- Press ⌘ I
- Select MarkEdit in the `Open with:` section
- Click `Change All...` and confirm

<img width="372" alt="Making MarkEdit the Default" src="https://user-images.githubusercontent.com/6745066/216829538-c08db76b-7251-4347-9d77-3002a14110b9.png">

## Preview Mode

For HTML preview functionality, including side-by-side view, refer to the [MarkEdit-preview](https://github.com/MarkEdit-app/MarkEdit-preview) extension.

<img width="520" alt="Preview Mode" src="https://github.com/user-attachments/assets/03e0b475-52cd-4590-88ca-41a2649621a5">

## Inline Predictive Text

MarkEdit perfectly supports [inline predictions](https://support.apple.com/guide/mac-help/mchlp2299/mac) on macOS Sonoma.

<img width="240" alt="Inline Predictive Text" src="https://github.com/MarkEdit-app/MarkEdit/assets/6745066/7a8e8cdf-ed3c-49b1-ba21-60296d640813">

In addition to that, you can press the right option key to accept the suggestion without **adding any punctuations**.

## Writing Tools

MarkEdit also perfectly supports [Writing Tools](https://www.apple.com/apple-intelligence/) on macOS Sequoia.

<img width="680" alt="Writing Tools" src="https://github.com/user-attachments/assets/2107517b-906e-4c4e-b3f0-039cc90da628">

The system already provides several ways to display the Writing Tool, and you can also customize the toolbar like this:

<img width="295" alt="Customized Toolbar" src="https://github.com/user-attachments/assets/86deaba5-0152-4df8-b3c7-1891e507f3af">

It is available on all ARM Macs (Apple Silicon), please check out documentations written by Apple to learn more.

## Command-line Tool to Open Files

MarkEdit doesn't have a built-in command-line tool, but you can open a file in terminal with just:

```sh
open -a MarkEdit /file/path.md
```

Obviously, you can make a `shell alias` to use it as `markedit /file/path.md` like this:

```
alias markedit="open -a MarkEdit"
```

Alternatively, you could also add this script to `/usr/local/bin/markedit`:

```sh
#!/bin/bash

open -a MarkEdit $1
```

After running `chmod 755` for this file, you can also run `markedit /file/path.md` to open files, [learn more](https://github.com/MarkEdit-app/MarkEdit/issues/18).

## Navigating Table of Contents

When you're working on some large documents, you can navigate between the section headers using handy keyboard shortcuts:

- ⇧ ⌘ O to open the menu (and arrow keys to navigate)
- ⌥ ⌘ ↑ to select the previous section
- ⌥ ⌘ ↓ to select the previous section

> [!NOTE]
>
> Note that, ⇧ ⌘ O requires the `Table of Contents` item available on the toolbar to work.

## Multi-caret Editing

You can easily create multiple selection, just hold ⌘ while selecting the text.

<img width="624" alt="Multi-caret Editing" src="https://user-images.githubusercontent.com/6745066/216883792-24be7e98-1c84-4664-896e-bbceb57e3026.png">

MarkEdit also allows you to select text in a rectangle, just hold the ⌥ key and start selecting.

> [!TIP]
>
> By right-clicking, you can also choose `Select All Occurrences` to edit them altogether.

## Code Folding

By hovering on the line number gutter, you can fold section headers, code blocks and so on.

<img width="624" alt="Code Folding" src="https://user-images.githubusercontent.com/6745066/216884345-ac05942a-7f30-4e83-9c79-fc5ca4f672a1.png">

## Word Completion

MarkEdit supports word completion, you can complete the input by pressing `option-esc` or `fn-F5`:

<img width="624" alt="Word Completion" src="https://user-images.githubusercontent.com/6745066/222957391-2f38da6d-7270-4404-a387-991327265679.png">

In this mode, use `arrow` keys (or `ctrl-n`, `ctrl-p`) to navigate between items, `enter` or `tab` to accept a suggestion, `esc` to dismiss the panel.

If you rely on this feature heavily, it's recommended to enable `Suggest while typing`:

<img width="624" alt="Autocomplete" src="https://user-images.githubusercontent.com/6745066/224248273-02c95a9e-f918-48ad-931c-c4685d2c6880.png">

> [!TIP]
>
> MarkEdit also auto completes internal anchors (type `#`), footnotes (type `^`), and files (type `.` or `/`) inside a link.

## Built-in Text Checker

MarkEdit supports all native text checking features, you can toggle them by going the `Edit` menu and selecting `Spelling and Grammar`.

<img width="307" alt="Built-in Text Checker" src="https://user-images.githubusercontent.com/6745066/216821340-d1eec8d8-288d-4d4a-9a9e-99218b18c577.png">

Note that if you heavily rely on automatic spelling correction, it's recommended to keep `Render Invisibles` as `selection`, which can bring better performance for autocorrect.

> [!TIP]
>
> Alternatively, right-clicking on the editing area should also show the option.

## Statistics View

MarkEdit has a built-in statistics view:

<img width="320" alt="Statistics" src="https://github.com/MarkEdit-app/MarkEdit/assets/6745066/2e13e923-7b08-42b4-9cf0-55e5bc8cc2bb">

To keep the UI clean, this is not visible by default. To enable it, right-click on the toolbar and select customize:

<img width="280" alt="image" src="https://github.com/MarkEdit-app/MarkEdit/assets/6745066/aaa7aa8c-2f86-4d4e-813f-d21596205187">

Alternatively, you can also open it by pressing ⇧ ⌘ I (press again to dismiss).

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

You can open MarkEdit from other apps using the url scheme `markedit://`.

To create new files, set parameters like this:

```
markedit://new-file?filename=[filename]&initial-content=[initial-content]
```

Both `filename` and `initial-content` are optional, they must be properly url encoded.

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

See [MarkEdit Extensions](https://markedit-app.github.io/extensions/) for example.

## System Extensions

### Quick Look Extension

MarkEdit has a Quick Look extension to provide syntax highlighting for Markdown files, in the Finder app.

To enable it, go to `System Settings` > `General` > `Login Items & Extensions`, and make sure MarkEdit's `Quick Look` extension is enabled.

Note that the Quick Look extension is intentionally kept simple, it is much smaller than the main app and doesn't have all the features, it doesn't share configurations with the main app either.

> [!NOTE]
>
> It may not work in some cases, check [#448](https://github.com/MarkEdit-app/MarkEdit/issues/448) for details.
>
> With the latest [MarkEdit-preview](https://github.com/MarkEdit-app/MarkEdit-preview) extension, Quick Look can also render Markdown as HTML.

### Finder Extension

MarkEdit has a Finder extension for quickly creating new untitled text files, from either the right-click menu or the toolbar.

To enable it, go to `System Settings` > `General` > `Login Items & Extensions`, and make sure MarkEdit's `File Provider` extension is enabled.

> [!WARNING]
>
> This is deprecated and will be removed from the app, see [#1627](https://github.com/MarkEdit-app/MarkEdit/issues/1627) for details.

## Pandoc

MarkEdit doesn't support exporting Markdown files to other formats, such as PDF or Microsoft Word. Instead, you can copy `Pandoc` commands in MarkEdit, and paste them into `Terminal` in order to execute.

<img width="200" alt="Pandoc" src="https://user-images.githubusercontent.com/6745066/216821457-b2eca000-15e8-4c77-b399-9cab872d2985.png">

The reason behind this is that we cannot do any better than Pandoc, if you write Markdown on macOS, you should really check it out: [Pandoc](https://pandoc.org/). For detailed usage of Pandoc, please refer to their official user manual.

The Pandoc [default file](https://pandoc.org/MANUAL.html#defaults-files) is located at `~/Library/Containers/app.cyan.markedit/Data/Documents/pandoc.yaml`, you can change options and variables there to better fit your needs.

> [!TIP]
>
> See [#1464](https://github.com/MarkEdit-app/MarkEdit/issues/1464) for math rendering preferences.
>
> You can also use [mdfmt](https://github.com/mnott/mdfmt), created by [@mnott](https://github.com/mnott). More details are available [here](https://github.com/MarkEdit-app/MarkEdit/issues/1341).

## Customizing The Editor

MarkEdit offers a "shy" way to keep the UI clean while leave an opportunity to let some users customize the app, relies on these files:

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

If you regret making setting changes and would like to go back to the initial state, simply run this command and restart the app:

```
defaults delete app.cyan.markedit
```

> [!NOTE]
>
> This file will be recreated and other user data like documents won't be affected.

## Advanced Topics

If you would like to manipulate text like a Pro, please check out [MarkEdit-api](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#markedit-api) and [Text Processing](https://github.com/MarkEdit-app/MarkEdit/wiki/Text-Processing).