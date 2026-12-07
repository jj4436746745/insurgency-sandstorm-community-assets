# Agent instructions

This repository ships editable asset packs for the Sandstorm Mod Editor (UE 4.27.2). Each pack documents installation, dependencies, and asset credits in its README.

## Editing assets

- Fetch editable assets with Git LFS. Upload changed LFS objects and verify they can be fetched before merging.
- Coordinate edits to the same Unreal package. Keep the standalone Little Bird plugin under `packs/little-bird-standalone/LittleBird/` and preserve its `/LittleBird/` package paths.
- For editor changes, compile affected Blueprints, check package dependencies, and save only the packages you changed. The user owns PIE playtests. Do not start or run PIE.

## Checks and publishing

For Little Bird asset or packaging changes, run the following commands.

```sh
python3 scripts/build_pack.py little-bird-standalone
python3 -m zipfile -t dist/little-bird-standalone.zip
```

Keep generated ZIPs in ignored `dist/`. Preserve existing links in `previews/`. Follow [CONTRIBUTING.md](CONTRIBUTING.md) for pull requests and release steps. Report the checks you ran.
