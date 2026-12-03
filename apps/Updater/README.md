# MikuUI Updater prebuilt (uwuAOSP)

Current system updater for MikuUI until MikuUI upstream provides its own
Updater. It provides the `android.settings.SYSTEM_UPDATE_SETTINGS` activity so
the Settings "System update" entry is functional.

- Source: uwuAOSP `packages/apps/Updater` @ `248b21451ce4e689e459ebf17be30208a42f6a67` (17.0.183)
- APK SHA256: `91baa533a9e3f7289c24e5aa5e0902f9b559cc54298bf9b30e987b79c8e27b22`
- Server configuration is intentionally empty until a MikuUI OTA endpoint exists.
- Installed as a privileged system app and re-signed with the release key.

## Local update integration

The Updater hardcodes its local OTA staging directory to
`/data/uwuaosp_updates`. MikuUI integration therefore needs:

- `device/miku/sepolicy/common/private/seapp_contexts`:
  `org.uwuaosp.updater` mapped to the `updater_app` domain.
- `device/miku/sepolicy/common/private/file_contexts`:
  `/data/uwuaosp_updates` labeled `ota_package_file`.
- `device/miku/sepolicy/common/private/updater_app.te`:
  permission to set `recovery_update_prop`.
- `device/xiaomi/marble/rootdir/etc/init.marble.rc`:
  create `/data/uwuaosp_updates` with mode `0770`, owner `system`, group `cache`.

Without these, "Install local update" fails with
`/data/uwuaosp_updates/localUpdate.zip: ENOENT`.

When MikuUI upstream ships a proper Updater, replace this prebuilt and its
uwu-specific path/domain integration.
