# Roza Print Direct Releases

Public release-assets repo for Roza Print Direct.

This repo is intentionally small. Do not commit `RozaPrintDirect.exe` into Git.
Upload the executable as a GitHub Release asset instead, then point Firestore
`releases/{channel}` at the asset URL.

## Latest release asset

```text
https://github.com/Roialfassi/RozaPrintDirect-Releases/releases/download/v1.6.1/RozaPrintDirect.exe
```

The SHA256 checksum is intentionally kept in the updater manifest, not in this
README. The checksum is not a secret; it lets the agent reject a corrupted or
wrong executable before swapping versions.

## Manual GitHub release flow

1. Create a public GitHub repo for this folder.
2. Push only the metadata files from this repo.
3. On GitHub, create a release tagged `v1.6.1`.
4. Upload `dist/v1.6.1/RozaPrintDirect.exe` as the release asset.
5. Copy the asset URL.
6. Update Firestore `releases/stable` using the manifest template in `manifests/`.

Latest asset URL:

```text
https://github.com/Roialfassi/RozaPrintDirect-Releases/releases/download/v1.6.1/RozaPrintDirect.exe
```
