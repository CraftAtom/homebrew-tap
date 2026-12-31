# CraftAtom Homebrew tap

Homebrew cask for [Meridian](https://gitmeridian.com/), a native Git client for the Mac from
[CraftAtom](https://craftatom.com). Meridian opens from the terminal, with one window per
worktree.

## Install Meridian

1. If you don't have Homebrew, install it from [the Homebrew website](https://brew.sh).
2. To install Meridian, run this command:

   ```sh
   brew install --cask craftatom/tap/meridian
   ```

3. Optional: To install the `mrd` terminal command, open Meridian and choose
   **Settings > Command line**.

Meridian updates itself. Homebrew records this with `auto_updates true`, so `brew upgrade`
leaves the installed copy alone unless the cask is newer.

## Remove Meridian

To remove the app and everything that it stored, including the license and trial state, run
this command:

```sh
brew uninstall --zap meridian
```

## Update the cask after a release

After a Meridian release is published, run the bump script from a checkout of this repository,
review the diff, and commit:

```sh
scripts/bump.sh
```

The script reads the current version from the release manifest at
`https://api.gitmeridian.com/latest.json`, downloads the disk image (DMG) for that version, and
rewrites the `version` and `sha256` lines in `Casks/meridian.rb`. To check which version
Homebrew finds, run this command:

```sh
brew livecheck --cask craftatom/tap/meridian
```

## License

The cask and the script in this repository are available under the MIT License. For details, see
[the license file](LICENSE). Meridian is commercial software.
