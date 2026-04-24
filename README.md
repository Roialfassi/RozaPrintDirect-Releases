# Roza Print Direct Releases

Public release-assets repo for Roza Print Direct.

This repo is intentionally small. Do not commit `RozaPrintDirect.exe` into Git.
Upload the executable as a GitHub Release asset instead, then point Firestore
`releases/{channel}` at the asset URL.

## Current staged asset

Local file:

```text
dist/v1.6.0/RozaPrintDirect.exe
```

SHA256:

```text
f09b514dde4ba6e8d8f11fb5160c9e75016f686f2a065dc09a9451b920cb5f92
```

## Manual GitHub release flow

1. Create a public GitHub repo for this folder.
2. Push only the metadata files from this repo.
3. On GitHub, create a release tagged `v1.6.0`.
4. Upload `dist/v1.6.0/RozaPrintDirect.exe` as the release asset.
5. Copy the asset URL.
6. Update Firestore `releases/stable` using the manifest template in `manifests/`.

Expected asset URL shape:

```text
https://github.com/<owner>/<repo>/releases/download/v1.6.0/RozaPrintDirect.exe
```
