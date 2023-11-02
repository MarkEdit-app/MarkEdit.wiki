## Notarization

1. Archive and export a signed distribution (*.app), e.g., Developer ID distribution.
2. Create an installer (*.dmg) with the [create-dmg](https://github.com/sindresorhus/create-dmg) tool.
3. Notarize the installer (*.dmg) with `notarytool` as below.

```
xcrun notarytool store-credentials "notarytool-password" --apple-id "<apple-id>" --team-id <team-id> --password <app-specific-password>

xcrun notarytool submit MarkEdit.dmg --keychain-profile "notarytool-password" --wait

xcrun notarytool log <request-id> --keychain-profile "notarytool-password" notarization-log.json

xcrun stapler staple MarkEdit.dmg
```

For more information, see [Customizing the notarization workflow](https://developer.apple.com/documentation/security/notarizing_macos_software_before_distribution/customizing_the_notarization_workflow).