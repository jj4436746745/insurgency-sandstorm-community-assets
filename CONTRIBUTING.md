# Contributing

## Pull requests

Branch from `main` for one change, such as `little-bird/seat-fix`. Open a pull request against `main`, review and test the change, then merge and delete the branch.

Use the Sandstorm Mod Editor (UE 4.27.2). Coordinate edits to the same Unreal package since Git cannot merge those files. Preserve paths below `packs/little-bird-standalone/LittleBird/Content/` so references resolve at the `/LittleBird/` mount.

List changed packages, the SDK version, and checks performed in the pull request. Document any required SDK assets and credit third-party assets with their sources and reuse terms.

## Build the standalone editor ZIP

Install Git LFS, pull the Unreal packages, then build and check the archive.

```sh
git lfs pull
python3 scripts/build_pack.py little-bird-standalone
python3 -m zipfile -t dist/little-bird-standalone.zip
```

The archive contains the `LittleBird/` plugin, creator guides, preset pads, and license. Use [GitHub Releases](https://github.com/jj4436746745/insurgency-sandstorm-community-assets/releases) for versioned downloads.
