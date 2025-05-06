## [v1.23.0](https://github.com/MarkEdit-app/MarkEdit/releases/tag/v1.23.0) Release Notes

### New Features

- **AppleScript Support**: Added [AppleScript](https://github.com/MarkEdit-app/MarkEdit/wiki/Text-Processing#leveraging-applescript) integration for macOS users to automate tasks, thanks to [@SKaplanOfficial](https://github.com/SKaplanOfficial).
- **Configurable Invisible Characters**: Users can now customize the rendering of [invisible characters](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#editorvisiblewhitespacecharacter) for better document styling.
- **Search Enhancements**: Improved search bar behavior, including displaying the current index and adding support for custom [search normalizers](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#editorsearchnormalizers).
- **Diacritic Insensitive Search**: Introduced search functionality that [ignores diacritical marks](https://github.com/MarkEdit-app/MarkEdit/pull/886) for improved text matching.

### Improvements

- **Auto Save Behavior**: Enhanced auto-save functionality and added the [editor.autoSaveWhenIdle](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#editorautosavewhenidle) option.
- **Line Break Rendering**: Added support for rendering line breaks, with [configuration](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization#editorvisiblelinebreakcharacter) to change the character.
- **Statistics Behavior**: Including [comment parsing](https://github.com/MarkEdit-app/MarkEdit/issues/883) and showing [selection and full document](https://github.com/MarkEdit-app/MarkEdit/pull/896) at the same time.
- **Xcode Dark Theme**: Refined the Xcode dark theme for better visibility and user experience.
- **Selection and List Handling**: Optimized handling of list markers and selection preserving for list actions.

### Bug Fixes

- **Text Predictions**: Fixed issues with text predictions that affected document editing.
- **Backup File Handling**: Resolved the issue where `.sb` backups were not being properly removed.
