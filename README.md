# Firmware releases

The public files of every product's firmware releases, one folder per product, served by GitHub
Pages at https://coprod-inc.github.io/firmware-releases/.

```
<release_name>-0x<product code>/   (the product code: 8 lowercase hex digits)
  index.json                        the signed list of the product's releases
  index.json.minisig
  vX.Y.Z/                           one folder per release
    manifest.json                   the release's files, with their SHA-256
    manifest.json.minisig
    ...                             the encrypted images, the SII and the ESI
```

Each product's release and withdrawal workflows write only that product's folder, one commit at a
time, and a release's folder is never changed once published. Nothing here is edited by hand.

Every `index.json` and `manifest.json` is signed with the product's minisign key: verify them
before using any file.
