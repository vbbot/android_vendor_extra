# Face unlock patch source

Originally copied from:

- Repository: https://github.com/vbbot/android_vendor_extra
- Branch: `lineage-23.2`
- Commit: `47d0171fb8d7ff1776c34554bb229916c20d0073`
- Path: `patches/`

## 24.0 port (2026-12-05)

The series is now carried against `lineage-24.0` and was validated by applying
all patches in order to fresh `lineage-24.0` checkouts of the four projects.
The port changed only what 24.0 required:

- `device_xelex_Q25/0001` — regenerated against the 24.0 Q25 device tree
  (`device.mk`, `system_ext.prop`, feature permission). The 24.0 tree has a
  different package/`system_ext.prop` layout than 23.2.
- `frameworks_base/0001` — added `vendor.aospa.biometrics.face` to
  `services/core/Android.bp`; adapted `KeyguardBypassController` to the
  24.0 `bypassEnabledBiometric` property; switched
  `BiometricUnlockController` to `getBypassEnabledBiometric()`.
- `frameworks_base/0005` — 24.0 keeps the lockout state in
  `DeviceEntryFaceAuthRepository`; the port sets it to `false`.
- `frameworks_base/0008` — 24.0 `KeyguardIndicationController` hides the face
  recognition message from `onDozingChanged`; the port adds the call there.
- `packages_apps_Settings/0001` and
  `hardware_lineage_compat/0001` applied unchanged.

Files:

- `device_xelex_Q25/0001-Q25-Add-face-unlock-support.patch`
- `device_xelex_Q25/0002-Q25-map-Alt-scancode-26-to-ALT_LEFT.patch` (ours)
- `frameworks_base/0001..0008-*.patch`
- `hardware_lineage_compat/0001-compat-Remove-libmegface-vendor-stub.patch`
- `packages_apps_Settings/0001-Settings-Add-Face-Unlock-with-ParanoidSense.patch`

Apply order is directory then filename. `scripts/apply-patches.sh` is
idempotent and was tested twice against the same tree.

## Dependencies

`vendorsetup.sh` from the original repo also clones `ParanoidSense` from
`PixelOS-AOSP/packages_apps_ParanoidSense` (branch `sixteen`). We do not reuse
that script; `scripts/build.sh`/`source-init.sh` clone the dependency, and
`publish.sh` handles release hosting.

## Licensing

ParanoidSense and the Megvii engine are proprietary. Do not publish a ROM
containing them without checking the redistribution terms. Personal builds are
fine for development.
