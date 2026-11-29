# ZimmPort installers

Signed and notarized macOS installers for ZimmPort, one per chip
(`-Intel.dmg`, `-AppleSilicon.dmg`), attached to each release.

`stable.json` and `latest.json` say which version each update channel
offers; ZimmPort reads them to offer an update, and checks every download
against its published fingerprint and Apple's notarization before it
installs anything.

There is no source code here.
