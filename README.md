<p align="center">
  <img src="https://raw.githubusercontent.com/the-homestead/TimberStat/main/assets/readme/hero.svg" width="100%" alt="TimberStat: see where your disk space went, then clean it up. A treemap of a real 1.2 TiB C: drive scan.">
</p>

<h1 align="center">TimberStat for Scoop</h1>

<p align="center">
  The official <a href="https://scoop.sh">Scoop</a> bucket for <a href="https://github.com/the-homestead/TimberStat">TimberStat</a>, a free, open-source disk analyzer and file manager for Windows.
</p>

<p align="center">
  <a href="https://github.com/the-homestead/TimberStat-scoop/actions/workflows/ci.yml"><img src="https://github.com/the-homestead/TimberStat-scoop/actions/workflows/ci.yml/badge.svg" alt="Tests"></a>
  <a href="https://github.com/the-homestead/TimberStat-scoop/actions/workflows/excavator.yml"><img src="https://github.com/the-homestead/TimberStat-scoop/actions/workflows/excavator.yml/badge.svg" alt="Excavator"></a>
  <a href="https://github.com/the-homestead/TimberStat/releases/latest"><img src="https://img.shields.io/github/v/release/the-homestead/TimberStat?label=TimberStat" alt="Latest TimberStat release"></a>
  <a href="https://github.com/the-homestead/TimberStat/blob/main/LICENSE"><img src="https://img.shields.io/badge/license-GPL--3.0--only-blue" alt="TimberStat license: GPL-3.0-only"></a>
</p>

## Install

```powershell
scoop bucket add homestead https://github.com/the-homestead/TimberStat-scoop
scoop install homestead/timberstat
```

Then open **TimberStat** from the Start menu (under *Scoop Apps*), or run `timberstat` in a terminal.

| Task | Command |
| --- | --- |
| Update | `scoop update timberstat` |
| Uninstall, keep settings | `scoop uninstall timberstat` |
| Uninstall and remove settings | `scoop uninstall timberstat --purge` |

## What is TimberStat?

Scan a drive and see what fills it as a folder tree, treemap, sunburst and pie chart. Find duplicate
files, and delete, move, copy or rename right from the results. Written in Rust with
[GPUI](https://www.gpui.rs/).

<a href="https://raw.githubusercontent.com/the-homestead/TimberStat/main/assets/readme/overview-dark.webp">
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/the-homestead/TimberStat/main/assets/readme/overview-dark.webp">
  <img src="https://raw.githubusercontent.com/the-homestead/TimberStat/main/assets/readme/overview-light.webp" width="100%" alt="TimberStat after a scan: the folder tree on the left, a summary, and a treemap colored by what each file is.">
</picture>
</a>

- **Two ways to scan.** *Walk* needs no special rights. *Fast NTFS* reads the drive's master file table directly, is much faster on large drives, and asks for administrator rights only when you pick it.
- **Workspaces for one question each.** Disk overview, Largest files, File types, Old files, Duplicates, Changes since an earlier scan, Folder explorer and Developer storage.
- **Knows what your files are.** The treemap colors code, build output, caches, toolchains, video, images and more, so a whole `node_modules` reads as one cache.
- **Safe by design.** Duplicates are only reported. Deletes go to the Recycle Bin after a preview. Folders that can't be read mark totals as *partial*.
- **Uninstall programs properly.** Remove a program, then choose which leftover files and settings go.
- **Saved and compared scans.** See what grew, shrank, appeared or disappeared since last time.
- **Checksums and archives.** CRC32 to BLAKE3 hashes, checksum manifests, and ZIP, 7z, RAR and TAR browsing.
- **Powerful search.** `ext:iso,zip size:>1gb` or `path:steam modified:>1y` finds what's taking space.
- **Twenty themes**, light and dark, plus a high-contrast mode.

See the [full feature list](https://github.com/the-homestead/TimberStat#features) and [screenshots](https://github.com/the-homestead/TimberStat#a-quick-look) in the main repo.

## About this package

- **Portable build.** Scoop installs the official `TimberStat-<version>-windows-x64-portable.zip` from [GitHub Releases](https://github.com/the-homestead/TimberStat/releases).
- **Your settings survive updates.** The portable build keeps settings, logs and Fast-scan helper files in a `data` folder beside the app. Scoop persists that folder, so `scoop update` keeps them.
- **Updates come from Scoop.** The portable build doesn't update itself. This bucket checks for new TimberStat releases every few hours, so `scoop update timberstat` gets them.
- **Verified downloads.** Scoop checks each download against the SHA-256 hash in the manifest, taken from the release's `SHA256SUMS.txt`. You can also check a file yourself with `gh attestation verify <file> --repo the-homestead/TimberStat`.
- **Command line tool.** This package puts `timberstat-cli` on your PATH from the first release after 0.6.0. Version 0.6.0 has the app only.
- **Early beta.** Windows 10 and 11 are supported. Builds are not code-signed, so if Windows SmartScreen warns, choose **More info**, then **Run anyway**.

## Links

- [TimberStat on GitHub](https://github.com/the-homestead/TimberStat): source, issues and releases
- [TimberStat on homestead.systems](https://homestead.systems/timberstat)
- [Report a problem with this package](https://github.com/the-homestead/TimberStat-scoop/issues)

## License

TimberStat is licensed under [GPL-3.0-only](https://github.com/the-homestead/TimberStat/blob/main/LICENSE). The manifests and scripts in this bucket are released under [The Unlicense](LICENSE).

<p align="center">Made by <a href="https://homestead.systems">Homestead Systems</a></p>
