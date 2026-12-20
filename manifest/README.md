# Manifest

Base: `lineage-24.0` from `https://github.com/LineageOS/android.git`.

The Q25 device tree, kernel and vendor blobs are fetched by `breakfast Q25`
(roomservice) and `repo sync` after that. **Build #1 needs no forks:** the
face-unlock and keyboard changes are patches in `patches/`.

Fork a project only when it becomes a long-lived branch instead of a patch
series. Example:

```xml
<manifest>
  <remote name="bb10" fetch="git@github.com:YOUR_ORG" />
  <project name="android_frameworks_base"
           path="frameworks/base"
           remote="bb10"
           revision="bb10/lineage-24.0" />
</manifest>
```

Only that project comes from your remote; the rest stay on LineageOS. The file
is rsynced to `/srv/bb10/tools/manifest/` and copied into
`.repo/local_manifests/` by `source-init` and `build.sh`. See `docs/GIT.md` for
private-fork auth and patch-vs-fork guidance.

Never point a project at a branch that is not pinned by the manifest in the
snapshot you build. The manifest is the contract between the laptop and the
build server.
