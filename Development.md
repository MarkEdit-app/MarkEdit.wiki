> [!NOTE]
>
> This page is for those looking to make changes to MarkEdit (as a developer). To customize its appearance and behavior with your own scripts and style sheets (as a user), refer to [Customization Guide](https://github.com/MarkEdit-app/MarkEdit/wiki/Customization).

## Building MarkEdit

### Building CoreEditor

After checking out the project, go to the root folder of the repository and run:

```
cd CoreEditor
yarn install
yarn build
```

> [!TIP]
>
> To test the editor in a development environment, run `yarn dev` instead. Web interfaces are exposed through `window.webModules`.

### Building MarkEditMac

After successfully building `CoreEditor`, open `MarkEdit.xcodeproj` and build the `MarkEditMac` target.

We recommend overriding build settings by adding a `Local.xcconfig` file to the root folder. You can use it to specify the code-signing identity, development team, and other local settings.

> [!NOTE]
>
> Use Xcode 27 or later. If multiple versions are installed, set `DEVELOPER_DIR` to the appropriate Xcode's `Contents/Developer` directory.

### Swift Concurrency

Native targets use Swift 5 with targeted concurrency checking; packages adopt Swift 6 incrementally. Prefer accurate `@MainActor` and checked `Sendable` annotations without changing runtime behavior or adding compatibility workarounds.

See the [Swift Concurrency Agent Skill](https://github.com/AvdLee/Swift-Concurrency-Agent-Skill) for migration guidance.

## Testing MarkEdit Locally

Unit tests run automatically through [GitHub Actions](https://github.com/MarkEdit-app/MarkEdit/actions), but you can also run them on your machine.

### Testing CoreEditor

Make sure dependencies are installed and run:

```
cd CoreEditor
yarn test
```

### Testing MarkEditMac

Run native tests through the Xcode project using these schemes: `MarkEditMac`, `MarkEditCoreTests`, `MarkEditKitTests`, `ModulesTests`, and `UpdaterCoreTests`. For example, to run the app-hosted document tests:

```sh
xcodebuild test -project MarkEdit.xcodeproj -scheme MarkEditMac \
  -only-testing:MarkEditMacTests -destination 'platform=macOS' \
  CODE_SIGN_IDENTITY="" CODE_SIGNING_ALLOWED=NO CODE_SIGNING_REQUIRED=NO
```

For package tests, replace the scheme name and omit `-only-testing:MarkEditMacTests`.

Coverage is off by default. To enable it, append `-enableCodeCoverage YES ENABLE_CODE_COVERAGE=YES` and use a separate `-derivedDataPath`.

Hosted tests use isolated preferences and temporary files, run headlessly, and skip app services, restoration, and recent-document updates.

## Updating Dependencies

- NPM packages: `CoreEditor/package.json`
- Other 3rd-party code: `CoreEditor/src/@vendor`
- JavaScript libraries:
  - `CoreEditor/src/modules/preview/renderers`
  - `MarkEditMac/Modules/Sources/DiffKit/Resources`
- SwiftLint: `MarkEditTools/Plugins/SwiftLint`

## Building Installer (MarkEdit.dmg)

1. Archive and export a signed distribution (*.app), e.g., Developer ID distribution.
2. Create an installer (*.dmg) with the [create-dmg](https://github.com/sindresorhus/create-dmg) tool.
3. Notarize the installer (*.dmg) with `notarytool` as below.

```
xcrun notarytool submit MarkEdit.dmg --keychain-profile "notarytool-password" --wait

xcrun notarytool log <request-id> --keychain-profile "notarytool-password" notarization-log.json

xcrun stapler staple MarkEdit.dmg
```

## Building Update Archive (UpdateArchive.zip)

```
ditto -c -k --keepParent MarkEdit.app notarize.zip

xcrun notarytool submit notarize.zip --keychain-profile "notarytool-password" --wait

xcrun stapler staple MarkEdit.app

ditto -c -k --keepParent --sequesterRsrc MarkEdit.app UpdateArchive.zip
```

Beforehand, configure the credentials with `xcrun notarytool store-credentials`.

For more information, see [Customizing the notarization workflow](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution/customizing_the_notarization_workflow).

## GitHub Release Checklist

- [ ] Bump [version number](https://github.com/MarkEdit-app/MarkEdit/blob/main/Build.xcconfig) to something like `1.20.0`
- [ ] Tag the main branch with name `v1.20.0` (w/ `v`)
- [ ] Name the release `1.20.0` (w/o `v`)
- [ ] Upload `MarkEdit-1.20.0.dmg` and `ReleaseInfo.json` to assets
- [ ] Upload `UpdateArchive.zip` for in-app updater
- [ ] Provide a concise description, avoid using bullets
- [ ] Publish and test upgrading from an old build

## Submitting Cask Updates

(no longer needed as casks are now [auto-bumped](https://docs.brew.sh/Autobump))

```
brew bump-cask-pr markedit --version <version>
```

For more information, see [#447](https://github.com/MarkEdit-app/MarkEdit/issues/447).
