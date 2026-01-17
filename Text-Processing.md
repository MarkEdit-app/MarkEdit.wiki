## Using System Services

As a native macOS app, MarkEdit works with system services seamlessly, please check out the official [user manual](https://support.apple.com/en/guide/mac-help/mchlp1012/mac) from Apple. If you're already familiar with similar workflows in `TextEdit`, there's no difference.

Note that, this also means that what we learned from this page works for all decent text editing apps on macOS.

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

## Leveraging Shortcuts

Here we are introducing how could we add services easily by leveraging the [Shortcuts](https://support.apple.com/en/guide/shortcuts-mac/apdf22b0444c/mac) app, taking changing text to upper case as an example:

<img width="862" alt="Shortcuts" src="https://user-images.githubusercontent.com/6745066/224064280-826639a7-93ce-43fe-9711-115e8dc94fc4.png">

By enabling `Service Menu` and `Provide Output`, this shortcut will appear in the system service menu and can replace the selected text, we can also set up a keyboard shortcut so that we don't need to rely on right-click.

This example is extremely simple, the "processing" part is just converting the input to upper case. Luckily, Shortcuts is super powerful, there are tons of advanced actions, such as sending HTTP requests and parsing responses. We can even run scripts to further unlock possibilities.

> [!TIP]
>
> Note that, you can trigger the Shortcuts from both the contextual menu with text selections, and from the main menu without text selections.

### MarkEdit Actions

Shortcuts has tons of built-in actions, and it allows third-party apps like MarkEdit to create their own actions, we have done that.

<img width="889" alt="MarkEdit Actions" src="https://user-images.githubusercontent.com/6745066/225045593-f7364763-5b5d-4182-b578-5eb5a77745f2.png">

For the above example, you can preview the current active Markdown document as HTML. Note that this shortcut requires running from the main menu, as it doesn't take the selected text as input.

Here's also a more advanced example based on [Markdeep](https://casual-effects.com/markdeep/), if you prefer preview with style sheets:

<img width="1019" alt="Markdeep" src="https://github.com/MarkEdit-app/MarkEdit/assets/6745066/338a348b-b873-4d70-9bd4-9e30603e5558">

MarkEdit has a few actions built in, you can also implement `Send to MarkEdit` easily with the `Create New Document` action. Also, Shortcuts comes with several actions for Markdown conversion, you can build things like `Paste from HTML` quickly.

> [!NOTE]
>
> Requires macOS 13 or above as this feature uses the latest [App Intents](https://developer.apple.com/documentation/appintents) framework.

### Evaluating JavaScript

Similar to the way we [customize the editor](https://github.com/MarkEdit-app/MarkEdit/wiki/Manual#customizing-the-editor), we can also evaluate JavaScript on the current document and get the result, by using the advanced `Evaluate JavaScript` action.

For example, this shortcut toggles the zoom level of the editor, without changing the actual font size.

<img width="862" alt="Evaluate JavaScript" src="https://user-images.githubusercontent.com/6745066/227768728-347af31d-abd1-4b70-809d-b2c069bc24dd.png">

In addition to standard [Web APIs](https://developer.mozilla.org/en-US/docs/Web/API), there's also a `window.editor` object to interact with. Also, you can leverage interfaces exposed to the `MarkEdit` object as documented in [MarkEdit-api](https://github.com/MarkEdit-app/MarkEdit-api?tab=readme-ov-file#using-javascript).

> [!NOTE]
>
> To leverage techniques mentioned in this section, we assume you have basic understanding of frontend development. Please [open issues](https://github.com/MarkEdit-app/MarkEdit/issues/new/choose) if you run into errors or have suggestions.

### Building Your AI Assistant

As mentioned above, Shortcuts can do lots of things magically, so why not integrate it with some nice [openai](https://openai.com/) APIs to build an AI assistant?

You're the lucky one! The community has built some great ones, such as `Summarize`, `Improve readability`, `Translate`, you can learn more from this post: [How to use Apple Shortcuts to integrate GPT-4o in macOS and iOS](https://www.innoq.com/en/blog/2023/03/openai-gpt-on-macos-ios-apple-shortcuts/).

> [!NOTE]
>
> Please check the Shortcuts before running, as they send requests to a server, which may cause potential privacy issues.

## Leveraging AppleScript

In MarkEdit [v1.23.0](https://github.com/MarkEdit-app/MarkEdit/releases/tag/v1.23.0), we added AppleScript support to the app, see discussions in [#854](https://github.com/MarkEdit-app/MarkEdit/issues/854), here is an example:

```scpt
tell application "MarkEdit"
  -- Getting the full content
  set full_content to source of document 1
  display dialog full_content

  -- Getting the selected text
  set selected_text to selection of document 1
  display dialog selected_text

  -- Replacing the selection
  set selection of document 1 to "Bazinga!"

  -- Creating a new document
  set new_document to make new document with properties {name:"New File.md"}

  -- Modifying the document we just created
  delay 0.5
  set source of new_document to "Hello, World!"
end tell
```

> [!TIP]
>
> For more examples, learn from [the PR](https://github.com/MarkEdit-app/MarkEdit/pull/867) and [this gist](https://gist.github.com/SKaplanOfficial/9637cd69e2b21b1749521aafa1f71c95).

## Wrapping Up

As a conclusion, we really don't need to build text processing features inside MarkEdit. Instead, we will keep MarkEdit a good macOS citizen, and make the app programmable to leverage system services.