# OminiPay Tester Downloads

This public repository hosts signed Android APK releases for OminiPay testers.

## Download

1. Open the [latest OminiPay Tester release](https://github.com/OminiCodes/OminiPay-Downloads/releases/latest).
2. Download `app-release.apk`.
3. On Android, open the downloaded APK and follow the installation prompts.

Only install APKs published through this repository. OminiPay's in-app update checker also verifies that update links use this repository's expected release path.

## Melvalint tester channel

The Melvalint app uses its own download page at https://ominicodes.github.io/OminiPay-Downloads/melvalint/. The page checks the `melvalint-latest` prerelease and activates the APK download only after a signed `Melvalint.apk` asset has been uploaded. The Codemagic signed tester-release workflow publishes to that fixed release tag; the existing OminiPay release channel remains separate.

## Notes

- These builds are for testing and feedback, not a guarantee of production readiness.
- The first signed build may require uninstalling an older debug/demo build before installation.
- Keep the app updated when a newer tester release is announced.
