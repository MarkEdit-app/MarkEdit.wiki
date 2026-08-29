## [v1.34.0](https://github.com/MarkEdit-app/MarkEdit/releases/tag/v1.34.0) Release Notes

### Extensions Manager

You can now install, update, and manage extensions directly from within the app.

<img src="https://github.com/MarkEdit-app/MarkEdit/raw/main/Screenshots/extensions.png" width="800" alt="MarkEdit Extensions">

As part of this change, the built-in [language-data](https://github.com/MarkEdit-app/MarkEdit-language-data) package has been converted into an extension. This reduces the app's bundle size while allowing the package to support many more programming languages. If you use fenced code blocks and want syntax highlighting, simply install the [Language Data](https://markedit-app.github.io/extensions/#markedit-language-data) extension from the extensions manager.

> [!TIP]
>
> See [#1287](https://github.com/MarkEdit-app/MarkEdit/issues/1287) to learn more.
>
> You are welcome to [submit extensions](https://github.com/MarkEdit-app/extensions#contributing) to the registry.

### In-App Updates

MarkEdit can now update itself directly from GitHub releases, eliminating the need to manually download and replace the app.

You can customize this behavior with [general.updateBehavior](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#generalupdatebehavior).

### Feature Deprecation

The [Finder Extension](https://github.com/MarkEdit-app/MarkEdit/wiki/Manual#finder-extension) has been removed. See [#1627](https://github.com/MarkEdit-app/MarkEdit/issues/1627) for the rationale behind this change.

### Performance and Quality

This release also includes a wide range of performance and quality improvements. Editor scrolling is smoother, startup is faster, and typing responsiveness has been improved.

Despite introducing major features such as the extensions manager and in-app updates, the app bundle is now even smaller thanks to extensive optimizations.

<br>

## [v1.27.0](https://github.com/MarkEdit-app/MarkEdit/releases/tag/v1.27.0) Release Notes

### Ready for macOS Tahoe

- Adopted the [Liquid Glass](https://www.apple.com/newsroom/2025/06/apple-introduces-a-delightful-and-elegant-new-software-design/) design. See [settings.json](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#generaluseclassicinterface) if you'd like to switch back.
- Added icon variants for dark mode and clear/tinted mode.
- Dropped support for macOS Sonoma. See [macos-14](https://github.com/MarkEdit-app/MarkEdit/releases/tag/macos-14) for the last compatible version.

<img src="https://raw.githubusercontent.com/MarkEdit-app/MarkEdit/main/Screenshots/01.png" width=720 alt="Liquid Glass">

### Foundation Models

Apple introduced an on-device AI capability called [Foundation Models](https://developer.apple.com/documentation/FoundationModels) in macOS Tahoe. MarkEdit now supports it through [MarkEdit-api](https://github.com/MarkEdit-app/MarkEdit-api).

Please refer to the sample extension [MarkEdit-ai-writer](https://github.com/MarkEdit-app/MarkEdit-ai-writer) to learn more.

<img src="https://raw.githubusercontent.com/MarkEdit-app/MarkEdit-ai-writer/main/screenshots/02.png" width=360 alt="MarkEdit-ai-writer"><br>

<br>

## [v1.25.0](https://github.com/MarkEdit-app/MarkEdit/releases/tag/v1.25.0) Release Notes

### New Design (Liquid Glass)

[macOS Tahoe](https://www.apple.com/os/macos/) is currently in beta, and MarkEdit includes some initial design updates to support it.

To try out the new design, run the following command in your terminal and restart the app:

```sh
defaults write app.cyan.markedit com.apple.SwiftUI.IgnoreSolariumLinkedOnCheck -bool true
```

> [!NOTE]
>
> This is not needed once macOS Tahoe is officially released.

<br>

## [v1.23.0](https://github.com/MarkEdit-app/MarkEdit/releases/tag/v1.23.0) Release Notes

### New Features

- **AppleScript Support**: Added [AppleScript](https://github.com/MarkEdit-app/MarkEdit/wiki/Text-Processing#leveraging-applescript) integration to automate tasks, thanks to [@SKaplanOfficial](https://github.com/SKaplanOfficial).
- **Configurable Invisible Characters**: You can now customize the rendering of [invisible characters](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#editorvisiblewhitespacecharacter) for better document styling.
- **Search Enhancements**: Improved the search bar by displaying the current index and adding support for custom [search normalizers](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#editorsearchnormalizers).
- **Diacritic Insensitive Search**: Introduced a search option that [ignores diacritical marks](https://github.com/MarkEdit-app/MarkEdit/pull/886) for improved text matching.

### Improvements

- **Auto Save Behavior**: Enhanced auto-save functionality by adding the [editor.autoSaveWhenIdle](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#editorautosavewhenidle) option.
- **Line Break Rendering**: Added support for rendering line breaks, with [configuration](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#editorvisiblelinebreakcharacter) to customize the character.
- **Statistics Behavior**: Added support for [comment parsing](https://github.com/MarkEdit-app/MarkEdit/issues/883) and showing [the selection and full document](https://github.com/MarkEdit-app/MarkEdit/pull/896) at the same time.
- **Xcode Dark Theme**: Refined the Xcode dark theme for better readability and user experience.
- **Selection and List Handling**: Optimized list-marker handling and selection preservation for list actions.

### Bug Fixes

- **Text Predictions**: Fixed issues with text predictions that affected document editing.
- **Backup File Handling**: Resolved the issue where `*.sb` backups were not being properly removed.
