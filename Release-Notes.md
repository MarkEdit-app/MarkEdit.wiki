## [v1.27.0](https://github.com/MarkEdit-app/MarkEdit/releases/tag/v1.27.0) Release Notes

### Ready for macOS Tahoe

- Adopted the [Liquid Glass](https://www.apple.com/newsroom/2025/06/apple-introduces-a-delightful-and-elegant-new-software-design/) aesthetics, see [settings.json](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#generaluseclassicinterface) if you'd like to go back.
- Added icon variants for dark mode and clear/tinted mode.
- Dropped support for macOS Sonoma, see [macos-14](https://github.com/MarkEdit-app/MarkEdit/releases/tag/macos-14) for last compatible version.

<img src="https://raw.githubusercontent.com/MarkEdit-app/MarkEdit/main/Screenshots/01.png" width=720 alt="Liquid Glass">

### Foundation Models

On macOS Tahoe, Apple introduced an on-device AI capability called [Foundation Models](https://developer.apple.com/documentation/FoundationModels), MarkEdit now supports it via [MarkEdit-api](https://github.com/MarkEdit-app/MarkEdit-api).

Please refer to the sample extension [MarkEdit-ai-writer](https://github.com/MarkEdit-app/MarkEdit-ai-writer) to learn more.

<img src="https://raw.githubusercontent.com/MarkEdit-app/MarkEdit-ai-writer/main/screenshots/02.png" width=360 alt="MarkEdit-ai-writer">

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

## [v1.23.0](https://github.com/MarkEdit-app/MarkEdit/releases/tag/v1.23.0) Release Notes

### New Features

- **AppleScript Support**: Added [AppleScript](https://github.com/MarkEdit-app/MarkEdit/wiki/Text-Processing#leveraging-applescript) integration to automate tasks, thanks to [@SKaplanOfficial](https://github.com/SKaplanOfficial).
- **Configurable Invisible Characters**: We can now customize the rendering of [invisible characters](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#editorvisiblewhitespacecharacter) for better document styling.
- **Search Enhancements**: Improved search bar, including displaying the current index and adding support for custom [search normalizers](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#editorsearchnormalizers).
- **Diacritic Insensitive Search**: Introduced a search option that [ignores diacritical marks](https://github.com/MarkEdit-app/MarkEdit/pull/886) for improved text matching.

### Improvements

- **Auto Save Behavior**: Enhanced auto-save functionality by adding the [editor.autoSaveWhenIdle](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#editorautosavewhenidle) option.
- **Line Break Rendering**: Added support for rendering line breaks, with [configuration](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#editorvisiblelinebreakcharacter) to customize the character.
- **Statistics Behavior**: Added support for [comment parsing](https://github.com/MarkEdit-app/MarkEdit/issues/883) and showing [selection and full document](https://github.com/MarkEdit-app/MarkEdit/pull/896) at the same time.
- **Xcode Dark Theme**: Refined the Xcode dark theme for better readability and user experience.
- **Selection and List Handling**: Optimized handling of list markers and selection preserving for list actions.

### Bug Fixes

- **Text Predictions**: Fixed issues with text predictions that affected document editing.
- **Backup File Handling**: Resolved the issue where `*.sb` backups were not being properly removed.
