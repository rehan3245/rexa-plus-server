# Combined CloudStream repository feed

The root `repo.json` is the single CloudStream entrypoint. Its `pluginLists`
array includes these complete catalogs:

- `Phisher/plugins.json` - 92 entries, 91 locally hosted patched packages
- `Raghav/plugins.json` - 37 entries, 37 locally hosted patched packages
- `Desi/plugins.json` - 31 entries, 8 locally hosted patched packages
- `Desi/AllForU/plugins.json` - 45 entries, 44 locally hosted patched packages

All plugin entries remain in their catalogs. Untargeted plugins retain their
upstream package URLs. The AllForU files are nested under `Desi/AllForU/`; its
feed and all 44 locally hosted package URLs use that exact path and case.

The popup changes remain limited to the specific promotional/donation
entrypoints. Generic dialog handling and login/REXA+ flows were not modified.

## Repository URL

The configured base URL is:

`https://raw.githubusercontent.com/rehan3245/rexa-plus-server/main`

After the corrected files are pushed to `main`, add this one URL in CloudStream:

`https://raw.githubusercontent.com/rehan3245/rexa-plus-server/main/repo.json`

The master manifest points to:

- `https://raw.githubusercontent.com/rehan3245/rexa-plus-server/main/Phisher/plugins.json`
- `https://raw.githubusercontent.com/rehan3245/rexa-plus-server/main/Raghav/plugins.json`
- `https://raw.githubusercontent.com/rehan3245/rexa-plus-server/main/Desi/plugins.json`
- `https://raw.githubusercontent.com/rehan3245/rexa-plus-server/main/Desi/AllForU/plugins.json`

All package URLs hosted by this repository must match the same directory
layout. External `repositoryUrl` values remain unchanged; no local icon assets
are required by these feed files.

## Audit fixes

- The root `repo.json` and nested `Desi/AllForU/repo.json` now point to
  `Desi/AllForU/plugins.json`.
- All 44 locally hosted AllForU package URLs now use
  `Desi/AllForU/plugins/<filename>.cs3`; package filenames and contents are
  unchanged.
- Confirmed 404 icon URLs were cleared to `null`; the empty NetMovie icon URL
  was also set to `null`, and the invisible Unicode suffix was removed from
  Hdhub4u's icon URL.
- All 205 `.cs3` URLs returned successfully in the audit, with feed file sizes
  and SHA-256 values matching the downloaded packages.
- All ten local JSON files passed strict parsing. Seven other external icon
  hosts were blocked or unreachable during the check (403, 530, or a network
  error); they are not local package paths and were left unchanged.

## Apply the fixes to GitHub

The repository is already populated. From a machine with Git and access to the
GitHub repository, clone it and copy this staging tree over the checkout:

```powershell
git clone https://github.com/rehan3245/rexa-plus-server.git
Set-Location .\rexa-plus-server
Copy-Item -Path 'C:\Users\FTC\Downloads\apkeasytool\1-Decompiled APKs\plugin_popup_repo_feeds_2026-11-30\*' -Destination . -Recurse -Force
git add .
git commit -m "Fix nested AllForU feed URLs"
git push origin main
```

This updates the root manifest, nested AllForU metadata/feed, and build
manifest. The `.cs3` packages are retained; only incorrect feed paths are
changed. Verify the four plugin-list URLs above load before adding the master
URL to CloudStream.

## Adding feeds later

Append an additional absolute HTTPS `plugins.json` URL to the root `repo.json`'s
`pluginLists` array, then commit it. Current CloudStream code allows up to ten
plugin lists in that array. Keep all existing directories and URLs intact.
