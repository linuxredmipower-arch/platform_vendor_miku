# MikuUI Updater prebuilt (uwuAOSP)

Current system updater for MikuUI until MikuUI upstream provides its own
Updater. It provides the `android.settings.SYSTEM_UPDATE_SETTINGS` activity so
the Settings "System update" entry is functional.

- Source: uwuAOSP `packages/apps/Updater` @ `248b21451ce4e689e459ebf17be30208a42f6a67` (17.0.183)
- APK SHA256: `91baa533a9e3f7289c24e5aa5e0902f9b559cc54298bf9b30e987b79c8e27b22`
- Server configuration is intentionally empty until a MikuUI OTA endpoint exists.
- Installed as a privileged system app and re-signed with the release key.

## Local update integration

The Updater normally stages local OTA files in `/data/ota_package`, the
standard AOSP OTA directory already created by init with owner `system:cache`
and mode `0770`. MikuUI integration therefore uses:

- `MikuUpdaterOverlay`: override `download_path` to `/data/ota_package/`.
- `device/miku/sepolicy/common/private/seapp_contexts`:
  map `org.uwuaosp.updater` to the `updater_app` domain (the app is
  releasekey-signed, so the mapping must not require `seinfo=platform`).
- `device/miku/sepolicy/common/private/updater_app.te`:
  permission to set `recovery_update_prop`.

No custom `/data/uwuaosp_updates` directory or vendor-init rule is needed.
Without the overlay/seapp mapping, "Install local update" fails while opening
`localUpdate.zip`.

When MikuUI upstream ships a proper Updater, replace this prebuilt and its
uwu-specific path/domain integration.
