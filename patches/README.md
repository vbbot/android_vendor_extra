# Patches

Applied by `scripts/apply-patches.sh` after `repo sync` and before `breakfast`.

Directory names map to project paths by replacing `_` with `/`:

| Directory | Project |
|---|---|
| `device_xelex_Q25` | `device/xelex/Q25` |
| `frameworks_base` | `frameworks/base` |
| `hardware_lineage_compat` | `hardware/lineage/compat` |
| `packages_apps_Settings` | `packages/apps/Settings` |

Order: directory name, then patch filename. Every patch must be idempotent:
the apply script skips a patch if `git apply --reverse --check` succeeds.

## Series

- `device_xelex_Q25/0001-...` — face unlock support (feature permission,
  `ParanoidSense`, `ro.face.sense_service=true`, OTA placeholder).
- `device_xelex_Q25/0002-...` — keyboard Alt scancode fix (issue #491).
- `device_xelex_Q25/0003-...` — GmsCompat and the GrapheneOS App Store in
  `PRODUCT_PACKAGES`.
- `device_xelex_Q25/0004-...` — the GrapheneOS NetworkLocation provider
  (privileged network location + geocoder, with default runtime permissions).
- `frameworks_base/0001..0008` — SenseProvider, FaceService, SystemUI/keyguard.
- `packages_apps_Settings/0001` — face unlock enrollment UI.
- `packages_apps_Settings/0002` — skip the Fast Pair nearby-devices slice that
  makes Settings depend on GMS.
- `external_GmsCompatConfig/0001` — enable Gearhead wireless projection and
  disable the Fast Pair slice providers in GMS's own view (rebuilt APK).
- `hardware_lineage_compat/0001` — remove the `libmegface` vendor stub.

The Q25 touchscreen One Euro filter (issue #1215) is no longer carried here:
LineageOS restored it upstream in `android_kernel_xelex_mt6789` commit
`f8573ccc77d5`, on top of the P26 import. See `TOUCH_JITTER_SOURCE.md`.

The face-unlock series originated on `lineage-23.2`, was ported to
`lineage-24.0`, and was validated by applying all patches in order to fresh
24.0 checkouts. See `FACE_UNLOCK_SOURCE.md` for the port notes.

## GrapheneOS series

`patches/grapheneos/` is a separate, opt-in series for the GrapheneOS
special-runtime-permission layer, the per-app network/sensors permissions and
sandboxed Google Play (GmsCompat). It is applied after the device series when
`GRAPHENEOS_PATCHES=1` is set in `config/project.env`, or manually with
`scripts/apply-patches.sh --series grapheneos`. See
`patches/grapheneos/README.md` and `docs/GRAPHENEOS.md`.

Build 11 adds `frameworks_base/0061`, which wires the package permission
overrides into `PermissionManagerService`.

Build 12 aligns the Android Auto path with GrapheneOS upstream:
`frameworks_base/0060` skips the automotive-projection role holder check and
role grant via `AndroidAutoHooks.isAndroidAutoWithGrantedBasePrivPerms()`;
`frameworks_base/0062` disables the package parser cache so `PackageExtInit`
package IDs survive reboot. The build 10 CDM package/cert allowlist and the
broad `MANAGE_USB` grant are removed; the USB service already accepts
`MANAGE_USB_ANDROID_AUTO` for the AA accessory.

Build 12 also carries the GrapheneOS Bluetooth stack changes in
`packages_modules_Bluetooth/0001..0003`: Bluetooth service methods accept the
restricted `BLUETOOTH_PRIVILEGED_ANDROID_AUTO` permission that `AndroidAutoHooks`
grants, instead of requiring the full `BLUETOOTH_PRIVILEGED`. Without this,
Gearhead’s `:car` process crash-loops on `BluetoothDevice.setMetadata()` against
a real head unit. Build 12 was verified on the Q25 real head unit in both wired
and wireless modes; a local binder call as Gearhead’s UID 10165 also returns
`true` from `setMetadata()`.

The next build adds `frameworks_base/0063`, which syncs the CalyxOS per-UID
INTERNET firewall with the GrapheneOS special runtime permission changes
(GmsCompat Android Auto wireless toggle, Settings Network toggle, and package
updates).

## Adding a patch

```bash
cd <project>
git checkout -b q25/<topic>
# edit
git commit
git format-patch -1 --stdout > ../../patches/<project_dir>/<number>-<name>.patch
```

Then run `scripts/apply-patches.sh --check` on a clean tree and
`make verify` in the tooling repo.

## Applying by hand

```bash
cd device/xelex/Q25
git am -3 /path/to/patches/device_xelex_Q25/*.patch
```

If `git am` stops, resolve, `git am --continue`, and regenerate the patch.
