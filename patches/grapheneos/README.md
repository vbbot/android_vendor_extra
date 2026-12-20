# GrapheneOS feature series

Upstream: **GrapheneOS** platform manifest tag `2026113000`, AOSP
`android-17.0.0_r1`. Ported onto LineageOS 24.0 (`lineage-24.0`) at the
revisions in the local source checkout.

## Why this series is more than a few patches

GrapheneOS's privacy features are not standalone patches. They are built on a
framework layer that Lineage does not have:

- special runtime permissions (`SrtPermissions`, `SpecialRuntimePermUtils`,
  `SpecialRuntimePermAppUtils`)
- per-app GrapheneOS state (`GosPackageState`, `PackageHooks`, `PackageExt`)
- ExtSettings (`android.ext.settings`)
- app-process bind arguments and framework hooks (`AppBindArgs`,
  `ActivityThreadHooks`, `PackageManagerHooks`, `SystemServerExt`)

This series ports that layer plus the first two features, per-app **INTERNET**
(network) and per-app **OTHER_SENSORS** (sensors) special runtime permissions.
The PermissionController provides the special-permission UI; the
ConnectivityManager reports the network as down to INTERNET-unaware apps;
PackageInstaller offers the pre-grant skip; JobStatus and Geocoder honour the
permission.

It also ports the **sandboxed Google Play** layer (GmsCompat): the framework
compatibility code, the GmsCompat app, GmsCompatConfig and the GrapheneOS App
Store. The GmsCompatLib certificate is switched to the build test key because
upstream's dedicated key is not available for test-key images.

The **network location and geocoder** feature is the GrapheneOS
`packages/apps/NetworkLocation` system app. It registers the `network` location
provider (Apple Wi-Fi positioning through the GrapheneOS proxy or Apple
direct/China) and the Nominatim geocoder (GrapheneOS server or OpenStreetMap).
The framework adds `NetworkLocationSettings` and the package in
`config_locationProviderPackageNames`; Settings adds the Network location and
Geocoder entries in Location services.

## Layout and patch order

| Directory | Project | Patches |
|---|---|---|
| `art` | `art` | 1 |
| `frameworks_base` | `frameworks/base` | 63 |
| `libcore` | `libcore` | 1 |
| `packages_apps_GmsCompat` | `packages/apps/GmsCompat` | 1 |
| `packages_apps_Settings` | `packages/apps/Settings` | 6 |
| `packages_modules_AppSearch` | `packages/modules/AppSearch` | 1 |
| `packages_modules_Bluetooth` | `packages/modules/Bluetooth` | 3 |
| `packages_modules_Connectivity` | `packages/modules/Connectivity` | 1 |
| `packages_modules_Permission` | `packages/modules/Permission` | 3 |
| `system_tools_aidl` | `system/tools/aidl` | 1 |

The projects the series needs but Lineage does not carry are pinned in
`manifest/local_manifests/zz-q25-grapheneos.xml`: `packages/apps/AppCompatConfig`
(the `app_compat_config_proto-src` filegroup), `external/AppCompatConfig` (the
`AppCompatConfig` module required by `services/Android.bp`),
`packages/apps/GmsCompat`, `external/GmsCompatConfig`, `external/AppStore` and
`packages/apps/NetworkLocation` (the network location and geocoder provider,
pinned to the `2026113000` tag commit).

Apply after the device patch series:

```bash
# on the build server, after repo sync and before breakfast
bash scripts/apply-patches.sh --series grapheneos
```

or set `GRAPHENEOS_PATCHES=1` in `config/project.env` and use the normal build.

`art` marks `GmsCompatLib`'s dex files as platform domain. Without it the
library runs with the GMS app's app-domain hidden API policy, so its first
`ActivityManager.clearCachedService()` call dies with `NoSuchMethodError`.
The patch is GrapheneOS's `131dd0fe4e` ("allow GmsCompatLibrary code to access
platform APIs"); it also recognizes the `/data/app/~~…/app.grapheneos.gmscompat.lib-`
update path.

The patches are `git format-patch` output from the port branch. They keep the
original GrapheneOS authors and the `(cherry picked from commit …)` lines; the
upstream tag is recorded here.

`frameworks_base/0060-aauto-grant-MANAGE_USB-and-allowlist-Gearhead-for-CDM.patch`
is a local Q25 build-10 fix, not an upstream GrapheneOS commit. It grants
`MANAGE_USB` to Gearhead through `AndroidAutoHooks` and adds the Gearhead
package and signing certificate to the companion-device allowlist. The
`SYSTEM_AUTOMOTIVE_PROJECTION` role is intentionally not used: it is
`systemOnly` and Gearhead is installed as a user app.

`frameworks_base/0061-gmscompat-call-package-permission-overrides.patch`
is a local Q25 build-11 fix. It wires `PackageHooks.overridePermissionState`
into `PermissionManagerService.checkPermission`/`checkUidPermission` and makes
`NO_PERMISSION_OVERRIDE` public. Without this call the build-10
`AndroidAutoHooks` `MANAGE_USB` branch is dead code.

`frameworks_base/0063-gmscompat-sync-INTERNET-permission-with-network-policy.patch`
is a local Q25 fix. It bridges the GrapheneOS effective INTERNET permission
into the CalyxOS per-UID firewall in `NetworkPolicyManagerService`: the
GmsCompat Android Auto wireless toggle and the Settings Network toggle now
remove `POLICY_REJECT_ALL` when the effective permission is granted, instead
of requiring a manual `netpolicy` clear.

## Not in this series (yet)

- the Settings auto-grant toggle for `OTHER_SENSORS` (Settings app UI; the
  ExtSettings default is already ported)
- the App Switch app-list pages and the remaining app-info toggles used for
  exploit protection (the Play Integrity app-info toggle is ported)
- exploit protection toggles and exec spawning (later milestone)

## Verification done for this series

- all 81 patches apply to clean `lineage-24.0` worktrees at the local base
  revisions (`git am -3`, 1 art + 63 frameworks/base + 1 libcore + 1 GmsCompat
  + 6 Settings + 1 AppSearch + 3 Bluetooth + 1 Connectivity + 3 Permission
  + 1 system/tools/aidl commits)
- `system-current.txt` / `public-ext.xml` conflicts resolved by keeping the
  Lineage entries and adding the GrapheneOS entries
- build/device validation is tracked in `docs/GRAPHENEOS.md`
