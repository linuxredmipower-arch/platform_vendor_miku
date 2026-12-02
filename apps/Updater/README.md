# MikuUI Updater prebuilt

Temporary prebuilt of the uwuAOSP Updater, used to provide the
`android.settings.SYSTEM_UPDATE_SETTINGS` activity so MikuUI Settings'
existing "System update" entry becomes clickable.

- Source: uwuAOSP `packages/apps/Updater` @ `248b21451ce4e689e459ebf17be30208a42f6a67` (17.0.183)
- APK SHA256: `91baa533a9e3f7289c24e5aa5e0902f9b559cc54298bf9b30e987b79c8e27b22`
- Server configuration is intentionally empty for now.
- The app is prebuilt with the uwu Compose settings library bundled; it is
  installed as a privileged system app and re-signed with the platform key.
