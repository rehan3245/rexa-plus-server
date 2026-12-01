# Combined CloudStream repository feed

The root `repo.json` is the single CloudStream entrypoint. Its `pluginLists`
array includes the four complete catalogs:

- `Phisher/plugins.json` - 92 entries, 91 locally patched packages
- `Raghav/plugins.json` - 37 entries, 37 locally patched packages
- `Desi/plugins.json` - 31 entries, 8 locally patched packages
- `AllForU/plugins.json` - 45 entries, 44 locally patched packages

Every catalog retains all upstream entries. Untargeted plugins keep their
upstream URLs; only popup-targeted packages are served from each folder's
`plugins/` directory. The patched package and feed versions were both
incremented by one and their hashes/sizes recalculated.

The changes remain limited to the specific promotional/donation entrypoints.
Generic dialog handling and login/REXA+ flows were not modified.

## Repository URL

The configured base URL is:

`https://raw.githubusercontent.com/rehan3245/rexa-plus-server/main`

After uploading the files, add this one URL in CloudStream:

`https://raw.githubusercontent.com/rehan3245/rexa-plus-server/main/repo.json`

The root manifest points to the four plugin lists at:

- `https://raw.githubusercontent.com/rehan3245/rexa-plus-server/main/Phisher/plugins.json`
- `https://raw.githubusercontent.com/rehan3245/rexa-plus-server/main/Raghav/plugins.json`
- `https://raw.githubusercontent.com/rehan3245/rexa-plus-server/main/Desi/plugins.json`
- `https://raw.githubusercontent.com/rehan3245/rexa-plus-server/main/AllForU/plugins.json`

All placeholder base URLs have been replaced in the JSON files. Keep the
directory layout intact so these URLs continue to resolve.

## Upload to GitHub

The target repository was empty when checked. From PowerShell, clone it and
copy the *contents* of this staging folder into the clone:

```powershell
git clone https://github.com/rehan3245/rexa-plus-server.git
Set-Location .\rexa-plus-server
Copy-Item -Path 'C:\Users\FTC\Downloads\apkeasytool\1-Decompiled APKs\plugin_popup_repo_feeds_2026-11-30\*' -Destination . -Recurse -Force
git add .
git commit -m "Add combined CloudStream repository feed"
git push -u origin main
```

This uploads the root `repo.json`, build manifest, hosting notes, all four
subdirectories, their feed JSON files, and the patched `.cs3` files. Do not
upload just the original ZIP bundles: the feed URLs address the unpacked files.

## Adding feeds later

To include another external plugin catalog, append its absolute HTTPS
`plugins.json` URL to the root `repo.json`'s `pluginLists` array, then commit the
updated file. Current CloudStream code limits this array to ten plugin lists.
Leave each existing subdirectory and feed intact.

No upstream repository or plugin binary is changed by this staging process.
Normal, untargeted plugins continue to download from their original feeds.
