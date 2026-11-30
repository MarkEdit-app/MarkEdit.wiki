> [!IMPORTANT]
>
> The semantic CSS variables described on this page require **MarkEdit v1.38.0 or later**. Extensions may also need updating to support them.

For new themes, prefer plain CSS. MarkEdit provides named CSS variables for editor controls, Markdown, and syntax highlighting, so common customizations do not require JavaScript, generated CodeMirror class names, or `!important`.

Existing CodeMirror/JavaScript themes remain supported. Use them when you need behavior or styling beyond the CSS controls described here.

## Getting Started

Open MarkEdit's `Documents` folder from the app menu, as described in [Customization](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#entries). Add this to `editor.css`:

```css
@media (prefers-color-scheme: light) {
  .cm-editor {
    --markedit-editor-background-color: #fff4dc;
    --markedit-editor-color: #38234f;
    --markedit-markdown-heading-color: #7b285f;
    --markedit-markdown-heading-text-shadow: none;
    --markedit-selection-background-color: #ffd166;
  }
}
```

Restart MarkEdit to load the file. This changes a few colors in light appearance while leaving the remaining styling alone.

The file is located at:

```text
~/Library/Containers/app.cyan.markedit/Data/Documents/editor.css
```

You can also put a standalone `.css` file in the adjacent `styles` folder. No JavaScript wrapper or build tool is required. Avoid relying on the injection order of separate files; keep related theme rules together and avoid enabling multiple competing themes for the same appearance.

To undo a customization, remove its declaration or stylesheet and restart the app.

## How Overrides Work

- **Start from an existing theme.** Unspecified values retain the built-in or extension theme's applicable styling. A small override is not a complete replacement palette.
- **Declare variables on `.cm-editor`.** This is the recommended scope, including for typography. Some defaults are maintained by the app on the document root; editor-level declarations override inherited defaults without fighting their priority.
- **Choose only what you want to change.** Most color inputs are optional. Removing them restores the existing styling rather than forcing every token to inherit plain text colors.
- **Component controls take precedence over derived defaults.** For example, `--markedit-completion-background` wins over a background derived from `--markedit-editor-background-color`.
- **The CSS cascade still applies.** Competing variable declarations, direct property rules, and legacy `!important` rules can affect the result. The variables are not a universal override of arbitrary extension CSS.

Syntax roles overlap. A function can also be a variable or a name; specific role overrides generally win over broad ones. Markdown marker overrides take precedence over ordinary formatting colors on delimiters.

For a full theme, check headings, quotes, code, tables, selection/search, and completion UI in addition to the editor's foreground and background. Changing the two editor colors does not automatically recolor every syntax or interaction role.

## Light and Dark Appearance

Use native `prefers-color-scheme` queries to keep the palettes independent:

```css
@media (prefers-color-scheme: light) {
  .cm-editor {
    --markedit-editor-background-color: #faf8f3;
    --markedit-editor-color: #30343b;
    --markedit-markdown-heading-color: #7651a8;
    --markedit-markdown-heading-text-shadow: none;
    --markedit-markdown-link-color: #2468a0;
    --markedit-syntax-comment-color: #667466;
    --markedit-caret-color: #7651a8;
    --markedit-selection-background-color: #ddd1ef;
  }
}

@media (prefers-color-scheme: dark) {
  .cm-editor {
    --markedit-editor-background-color: #20242c;
    --markedit-editor-color: #d8dee9;
    --markedit-markdown-heading-color: #c7a6ee;
    --markedit-markdown-heading-text-shadow: none;
    --markedit-markdown-link-color: #88c0d0;
    --markedit-syntax-comment-color: #97aa97;
    --markedit-caret-color: #c7a6ee;
    --markedit-selection-background-color: #49415c;
  }
}
```

This is a starting palette, not an exhaustive theme. The query follows the **editor window's appearance**, which can be influenced by the built-in theme selected in MarkEdit's settings. CSS colors do not themselves switch the native appearance or CodeMirror's light/dark theme mode.

## Typography

Color themes normally should **leave typography unset**, so the user's font and size preferences continue to work. Set these only when typography is an intentional part of your customization.

| Variable | Value / purpose |
| --- | --- |
| `--markedit-editor-font-family` | CSS font-family list for editor text and completion text |
| `--markedit-editor-font-size` | Editor font size, for example `18px` |
| `--markedit-editor-line-height` | Prefer a unitless number such as `1.6` |
| `--markedit-monospace-font-family` | Font-family list for code and other monospace content |
| `--markedit-fold-placeholder-font-size` | Size of the folded-content placeholder |
| `--markedit-markdown-heading1-font-size` through `--markedit-markdown-heading6-font-size` | Size for each heading level |

```css
.cm-editor {
  --markedit-editor-font-family: Georgia, "Times New Roman", serif;
  --markedit-editor-line-height: 1.6;
  --markedit-monospace-font-family: Menlo, monospace;
}
```

An explicit CSS size or font takes precedence over the corresponding app-provided default. Remove it to return control to the user's settings. Themes do not need to specify heading sizes.

Heading and quote `font-weight` / `font-style` controls below are defaults: they preserve actual Markdown bold and italic emphasis within those contexts.

## Markdown Styling

Variable names follow `--markedit-<role>-<property>`. For example:

```css
.cm-editor {
  --markedit-markdown-bold-color: #a54a16;
  --markedit-markdown-quote-font-style: normal;
  --markedit-markdown-inline-code-color: #9b315e;
  --markedit-markdown-inline-code-background-color: rgba(155, 49, 94, 0.1);
}
```

Unless noted otherwise, every role in the following table supports these four property suffixes:

- `color`: any CSS color; see [Color Formats and Refresh](#color-formats-and-refresh) for native background limitations.
- `text-shadow`: a CSS text shadow, or `none` to remove a theme's glow.
- `font-weight`: for example `normal`, `bold`, or `500`.
- `font-style`: for example `normal` or `italic`.

| Role | Applies to |
| --- | --- |
| `markdown-heading` | General heading styling; color/shadow defaults exclude quoted headings |
| `markdown-heading1`, `markdown-heading2`, `markdown-heading3`, `markdown-heading4`, `markdown-heading5`, `markdown-heading6` | Individual heading levels, including Setext levels 1 and 2 |
| `markdown-quote` | Blockquote text |
| `markdown-bold` | Bold text |
| `markdown-italic` | Italic text |
| `markdown-strikethrough` | Struck-through text |
| `markdown-link` | Link text and destinations |
| `markdown-link-destination` | The URL/destination portion of a link |
| `markdown-inline-code` | Inline code |
| `markdown-divider` | Horizontal rules |
| `markdown-code-info` | Fenced-code language/info text |
| `markdown-marker` | General Markdown delimiters |
| `markdown-list-marker` | List prefixes |
| `markdown-table-marker` | Table delimiters |
| `markdown-quote-marker` | Quote prefixes |
| `markdown-link-marker` | Link delimiters |
| `markdown-code-marker` | Code delimiters |

Heading-level colors and shadows are defaults, not a way to suppress explicit inline-role colors. They do not replace quote colors in quoted headings.

Additional Markdown controls:

| Variable | Value / purpose |
| --- | --- |
| `--markedit-markdown-link-text-underline-position` | CSS `text-underline-position`, for example `under` |
| `--markedit-markdown-inline-code-background-color` | Inline-code background |
| `--markedit-markdown-code-block-background-color` | Source code-block tint |
| `--markedit-markdown-frontmatter-background-color` | Source frontmatter tint |
| `--markedit-markdown-table-background-color` | Source Markdown-table tint, not rendered table widgets |
| `--markedit-markdown-task-marker-color` | Task-list marker color |

### Uniform Headings and Quotes

**Uniform means using one color across a whole heading or quote, including its inline formatting and markers.** It does not mean making everything the same font size or removing bold and italic.

Without a uniform override, a blue heading can contain a red link:

```css
.cm-editor {
  --markedit-markdown-heading-color: #2468a0;
  --markedit-markdown-link-color: #b03a48;
}
```

Add the following to make the heading's link, other inline text, and markers use the heading color too:

```css
.cm-editor {
  --markedit-markdown-heading-uniform-color: #2468a0;
  --markedit-markdown-heading-uniform-text-shadow: none;
}
```

There are four optional controls:

| Variable | Purpose |
| --- | --- |
| `--markedit-markdown-heading-uniform-color` | Uniform heading color |
| `--markedit-markdown-heading-uniform-text-shadow` | Uniform heading shadow |
| `--markedit-markdown-quote-uniform-color` | Uniform quote color |
| `--markedit-markdown-quote-uniform-text-shadow` | Uniform quote shadow |

When supplied, uniform values take precedence over ordinary role colors/shadows in that context. Quoted headings use the quote context, not the heading-uniform context. These controls affect color and shadow only; they do not flatten font weight, font style, or text decoration.

Remove the uniform declarations to restore normal role precedence. Their scope is the Markdown context identified by the parser, not an instruction to recolor every descendant widget or embedded programming language.

### Block Tints and Selection

Use translucent colors for source-block backgrounds:

```css
.cm-editor {
  --markedit-markdown-code-block-background-color: rgba(90, 120, 170, 0.1);
  --markedit-markdown-frontmatter-background-color: rgba(130, 100, 150, 0.1);
  --markedit-markdown-table-background-color: rgba(90, 130, 110, 0.1);
}
```

> [!WARNING]
>
> Opaque source-block backgrounds can cover CodeMirror's selection layer. This hides the **selection indicator**, not syntax highlighting. Opacity around 10-15% is a useful starting point, but check selection contrast with your palette. The same caution applies to inserted/deleted token backgrounds.

## Syntax Highlighting

Syntax roles are based on the tags supplied by CodeMirror's language parsers. Different languages can classify similar-looking text differently; a theme does not add missing parser distinctions.

Every role below supports `color`, `text-shadow`, `font-weight`, and `font-style`. Use the same naming pattern, for example `--markedit-syntax-keyword-color` or `--markedit-syntax-comment-font-style`.

| Group | Roles |
| --- | --- |
| General | `syntax-name`, `syntax-name-definition`, `syntax-literal`, `syntax-meta`, `syntax-processing-instruction`, `syntax-comment` |
| Keywords | `syntax-keyword`, `syntax-keyword-definition`, `syntax-keyword-modifier`, `syntax-keyword-control`, `syntax-keyword-module`, `syntax-keyword-operator` |
| Special values | `syntax-self`, `syntax-null`, `syntax-unit`, `syntax-atom`, `syntax-boolean`, `syntax-number` |
| Operators and punctuation | `syntax-operator`, `syntax-punctuation`, `syntax-separator` |
| Brackets | `syntax-bracket`, `syntax-bracket-curly`, `syntax-bracket-curly-special`, `syntax-bracket-square`, `syntax-bracket-angle` |
| Strings | `syntax-string`, `syntax-string-special`, `syntax-character`, `syntax-regular-expression`, `syntax-escape`, `syntax-url` |
| Variables | `syntax-variable`, `syntax-variable-local`, `syntax-variable-definition`, `syntax-constant`, `syntax-variable-special` |
| Properties and functions | `syntax-property`, `syntax-property-definition`, `syntax-function`, `syntax-function-property` |
| Types and markup | `syntax-type`, `syntax-type-definition`, `syntax-namespace`, `syntax-class`, `syntax-attribute`, `syntax-annotation`, `syntax-tag`, `syntax-label` |
| Other | `syntax-macro`, `syntax-inserted`, `syntax-deleted`, `syntax-changed`, `syntax-invalid` |

Additional controls:

| Variable | Purpose |
| --- | --- |
| `--markedit-syntax-inserted-background-color` | Inserted-token background |
| `--markedit-syntax-deleted-background-color` | Deleted-token background |
| `--markedit-syntax-invalid-border-bottom` | CSS bottom border, for example `1px dotted #c00028` |

Broad roles provide convenient defaults; refinements let you distinguish cases such as ordinary and definition keywords, properties and methods, or types and namespaces. If a broader override affects more tokens than intended, use the corresponding specific role.

## Editor UI Reference

These controls affect the main editor's UI, not every native macOS control or independently styled extension.

| Area | Variables |
| --- | --- |
| Editor | `--markedit-editor-color`, `--markedit-editor-background-color` |
| Caret | `--markedit-caret-color` |
| Selection | `--markedit-selection-background-color` |
| Other occurrences of selected text | `--markedit-selection-match-color`, `--markedit-selection-match-background-color` |
| Search matches | `--markedit-search-match-color`, `--markedit-search-match-background-color`, `--markedit-search-match-outline` |
| Selected search match | `--markedit-search-match-selected-color`, `--markedit-search-match-selected-background-color`, `--markedit-search-match-selected-box-shadow` |
| Matching brackets | `--markedit-bracket-match-color`, `--markedit-bracket-match-background-color`, `--markedit-bracket-match-box-shadow`, `--markedit-bracket-match-outline` |
| Gutter | `--markedit-gutter-color`, `--markedit-gutter-background-color`, `--markedit-gutter-active-color`, `--markedit-gutter-active-background-color` |
| Folding | `--markedit-fold-color`, `--markedit-fold-placeholder-background-color` |
| Visible whitespace | `--markedit-invisibles-color`, `--markedit-invisibles-selected-color` |
| Active line | `--markedit-line-active-background-color`, `--markedit-line-active-box-shadow` |
| Completion popup | `--markedit-completion-background`, `--markedit-completion-border-color` |
| Selected completion | `--markedit-completion-selected-color`, `--markedit-completion-selected-background` |
| Matching completion text | `--markedit-completion-match-color`, `--markedit-completion-match-text-shadow` |
| Built-in preview button | `--markedit-preview-button-color`, `--markedit-preview-button-hover-background-color` |

Names ending in `background` accept the CSS background shorthand, including gradients. Names ending in `background-color` accept colors. `outline`, `border-bottom`, `box-shadow`, and `text-shadow` accept the corresponding CSS property values; use `none` where appropriate to remove an effect.

### Automatic UI Fallbacks

When editor colors are explicitly customized, some neutral UI colors follow them automatically:

| Surface | Default behavior without a component override |
| --- | --- |
| Gutter background / active gutter text | Follow the editor background / text |
| Completion text / selected row | Follow editor text / background, retaining the theme's light/dark treatment |
| Completion popup background | Uses the editor background at 85% opacity with the existing subtle scheme tint and blur |
| Completion border | Uses editor text at 20% opacity |
| Fold text | Uses editor text at 40% opacity |
| Selected whitespace markers | Use editor text at 60% opacity |
| Preview-button icon | Tries semantic comment color, then editor text color, then the original theme icon color |
| Preview-button hover | Uses customized editor text at 12.5% opacity; otherwise retains the original theme tint |
| Built-in preview overlay and table preview | Follow explicit editor foreground/background overrides |

Dedicated controls in the preceding table take priority. Without the relevant editor overrides, existing theme defaults remain.

Selection, search, caret, ordinary gutter/whitespace colors, and other semantic states keep their own roles. Inline-code and folded-placeholder backgrounds also keep their palette defaults unless explicitly customized. Generic CodeMirror panels or information tooltips supplied by extensions may retain their own light/dark styling.

## Existing Themes and Extensions

### JavaScript Themes

[MarkEdit-theming](https://github.com/MarkEdit-app/MarkEdit-theming) continues to support themes built with `overrideThemes`, including their existing color settings. New CSS support does not require every existing theme to be rewritten.

Updated theme bundles can make the adapter's UI colors cooperate with semantic overrides. Theme authors must rebuild with a compatible MarkEdit-theming release; updating the app alone does not replace code bundled into an extension. Update all enabled theme extensions for consistent behavior.

Legacy heading, quote, marker, and third-party rules can still take precedence over semantic controls. Prefer a built-in base when developing a standalone CSS theme, and avoid enabling two competing theme providers for the same appearance.

### Preview and Interactive Tables

- **Built-in previews:** explicit editor foreground/background inputs also affect the built-in preview overlay and rendered table palette. Preview buttons retain their existing layout.
- **[MarkEdit-preview](https://github.com/MarkEdit-app/MarkEdit-preview):** compatible versions let Mixed-mode tables and HTML inherit editor foreground/background variables. Its separate preview pane, exports, and Quick Look retain their independently chosen preview theme. Editor syntax colors are not automatically translated into rendered HTML styles.
- **[Interactive Tables](https://github.com/MarkEdit-app/MarkEdit-interactive-tables):** compatible versions derive table colors from the editor, including a GitHub base with explicit editor color overrides. Idle handles use a foreground/background tint; active states use the caret accent. Explicit `--tbl-theme-*` customizations remain available.

An extension having UI does not mean that UI should follow the editor palette. Diagnostic colors, graph colors, diff viewers, and other self-contained interfaces can intentionally keep their own styling.

## Compatibility and Troubleshooting

### Color Formats and Refresh

Use **hex, `rgb()`, or `rgba()` for the editor background** when you want reliable synchronization with native window surfaces. WebKit can render other CSS color formats, but the native background bridge does not convert every color space. For example, a `color-mix()` expression may compute to `color(srgb ...)` and fail native synchronization.

Ordinary CSS rules update through the browser cascade. Some boundaries, including native window colors, SVG preview buttons, and sampled extension palettes, use specific refresh points rather than observing every possible stylesheet change.

- Native backgrounds refresh during setup, normal theme changes, editor-root class/style changes, native appearance changes, and completion/cancellation of the editor's own background-color transition.
- Built-in previews refresh on creation, existing editor-color notifications, and native appearance changes. Preview buttons also refresh when hovered.
- Extension-specific refresh behavior varies. Arbitrary CSSOM edits, ancestor class toggles, width-dependent queries, or animations are not a universal live-theme notification mechanism.

For file-based customization, **restart MarkEdit after editing the stylesheet**.

### Variable Scope and WebKit

Use `.cm-editor` declarations for portable semantic customization. Custom properties inherit through ordinary DOM and shadow hosts, but do not automatically cross iframe boundaries.

On WebKit versions supporting `revert-rule`, semantic syntax overrides can also be defined directly on a token. Other supported engines use ancestor style queries, so token-only declarations are not equivalent. The preferred editor-level examples avoid this distinction.

Only the documented inputs are author-facing controls. Internal fallback variables used by MarkEdit or extensions are implementation details.

### Checking a Theme

1. Confirm MarkEdit is **v1.38.0+**, and update any relevant extensions.
2. Start with one stylesheet and a built-in base theme.
3. Check both editor-window appearances, including headings containing links/bold text, quotes, fenced code, and frontmatter.
4. Check selection/search visibility, completion popups, folds, whitespace markers, and any preview/table extensions you use.
5. Remove your overrides and confirm the original appearance returns.
6. If a variable appears ineffective, inspect the winning property rule in Web Inspector. A legacy direct rule may override the rule consuming your variable.

## Reference Stylesheets

The repository includes [GitHub Light](https://github.com/MarkEdit-app/MarkEdit/blob/main/CoreEditor/test/fixtures/github-light.css), [Nord](https://github.com/MarkEdit-app/MarkEdit/blob/main/CoreEditor/test/fixtures/nord.css), and [Noctis Lilac](https://github.com/MarkEdit-app/MarkEdit/blob/main/CoreEditor/test/fixtures/noctis-lilac.css) CSS references.

These illustrate the controls and recorded theme appearances on their tested bases. They are examples, not a promise of lossless conversion from every JavaScript theme or identical rendering over every base theme. Add appearance queries before using a single-palette reference alongside another palette.

For distribution today, a theme author can provide a plain CSS file with instructions to place it in the `styles` folder. This does not require a MarkEdit-theming CSS wrapper. Registry-managed CSS theme installation is separate from the customization mechanism described here.
