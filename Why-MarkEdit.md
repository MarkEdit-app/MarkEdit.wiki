## Native Experience

We already have far too many cross-platform editors. Let's bring some love back to Mac.

MarkEdit is built for those who still appreciate _beautiful_ macOS apps. As a proper document-based app, it includes many familiar features out of the box.

We fully respect macOS conventions, including UI controls and key bindings. Native features remain available, such as force-clicking a word to look it up, force-clicking a link to preview it, pressing option-esc to complete words, and checking spelling as you type (including the enhanced grammar checker in macOS Golden Gate). What's more, [Inline Predictions](https://github.com/MarkEdit-app/MarkEdit/wiki/Manual#inline-predictive-text) in macOS Sonoma and [Writing Tools](https://www.apple.com/apple-intelligence/) in macOS Sequoia work perfectly in MarkEdit.

## Incredibly Fast

Many Markdown apps cannot open a 2 MB file or smoothly edit a 500 KB file with syntax highlighting enabled.

In MarkEdit, a 10 MB file opens in the blink of an eye (tested on an eight-year-old MacBook Pro), and editing a few megabytes feels just like editing a few kilobytes. Every keystroke is as smooth as butter.

> [!TIP]
>
> In fact, MarkEdit can handle huge files, as discussed in [#174](https://github.com/MarkEdit-app/MarkEdit/issues/174).

## Extremely Lightweight

You don't need a 300 MB app to edit Markdown files.

What about 30 MB? Better, but MarkEdit is only 4 MB (the gzipped installer size), and that's enough.

## Easy to Learn

We lied; there is almost nothing to learn because it works just as naturally as you would expect.

Spending time learning tools instead of focusing on writing is absurd. We provide a delightful Markdown writing experience, and that's it.

You don't need to learn countless irrelevant concepts just to start writing, and you won't feel lost if you decide to leave.

## You Own Your Data

Apart from editor settings, MarkEdit doesn't store anything. Files created with MarkEdit are simply plain-text files on your machine.

We also don't care how you sync your files. You can use iCloud, any other cloud storage service, or a version-control system such as Git.

Furthermore, we don't even run a server for MarkEdit. The app makes only one request to the [GitHub releases API](https://api.github.com/repos/MarkEdit-app/MarkEdit/releases/latest) to check for updates. It doesn't track anything.

## 100% GitHub Flavored Markdown

It's exactly 100%, not 80% or 120%. We follow the [spec](https://github.github.com/gfm/) closely **and** don't invent anything else.

## Distraction Free

MarkEdit has a remarkably clean user interface. We don't need 100 buttons on the screen to make the app powerful, and it feels right at home on macOS.

## Multi-caret Editing

Native macOS apps rarely offer this feature because it is difficult to implement. In MarkEdit, you can simply cmd-click to create multiple carets and select multiple ranges to edit at once.

All commands designed for Markdown are multi-caret aware and handle multiple carets and ranges correctly.

## Accessible

We believe that a great product should be accessible to everyone, and we do our best to make that happen. Please open an issue whenever you discover an accessibility bug; improving accessibility is always a priority for us.

## Extensible

Because MarkEdit embraces native macOS app conventions, it fully supports [system services](https://support.apple.com/en-sg/guide/mac-help/mchlp1012/mac), opening up many possibilities.

With the [v1.19.0](https://github.com/MarkEdit-app/MarkEdit/releases/tag/v1.19.0) release, we introduced [MarkEdit-api](https://github.com/MarkEdit-app/MarkEdit-api), taking extensibility to the next level.

You can also create your own Shortcuts to manipulate text, as explained in [Text Processing](https://github.com/MarkEdit-app/MarkEdit/wiki/Text-Processing).

## Feature Poor

You heard that right. Most apps are promoted as "feature-rich"; MarkEdit is the opposite.

MarkEdit is not a note-taking app, a knowledge base, or your second brain. We don't have a grand vision like that. MarkEdit was built with just enough features for editing Markdown.

Unlike most other Markdown apps, MarkEdit doesn't even let you preview an entire Markdown document as HTML. We believe Markdown is intuitive enough that you don't need to preview its output, which may differ depending on where you publish it.

However, previews are helpful in some situations, such as for tables, embedded LaTeX formulas, and Mermaid diagrams, so we provide popover previews for them. If you still want to preview an entire document as HTML, you can use the [MarkEdit-preview](https://github.com/MarkEdit-app/MarkEdit-preview) extension or a tool such as [markserv](https://github.com/markserv/markserv).

Similarly, MarkEdit doesn't convert documents to formats such as PDF or HTML. We simply don't believe we can do a better job than [Pandoc](https://pandoc.org/), so you should use Pandoc instead. MarkEdit helps make that easier.

From an engineering perspective, complexity also increases the risk of poor quality. Amazing things are often simple and straightforward.

## We Do Things Correctly

We built the core editor with CodeMirror 6. We know what you're thinking: wow, that's not native! However, we chose a web editor despite knowing macOS text editing, including TextKit 1 and TextKit 2, very well.

The simple fact is that TextKit is not better than contentEditable, and the community doesn't have a single TextKit editor that can compete with CodeMirror or Monaco. Implementing features such as multi-caret editing and code folding with TextKit is much harder than with web technologies. TextKit 2 was introduced years ago, yet there are few good examples of using it, and Apple's documentation and sample code are too basic. Building a code editor is extremely difficult. We grew tired of exploring the darkness inside TextKit, while CodeMirror's open-source community gave us much more confidence.

We also don't simply wrap a web editor in Electron and publish it as a "macOS app". We use the native WebView on macOS and rewrote the UI controls to make the app truly delightful. The development team has more than ten years of experience with Apple platforms and web technologies. You can trust that we are making informed decisions, but check the code and let us know if you disagree.

If you still have concerns about performance, try finding a TextKit-based editor that can edit a 10 MB file without setting your computer on fire.
