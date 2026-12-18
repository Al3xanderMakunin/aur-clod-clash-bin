# clod-clash-bin

Source of the [`clod-clash-bin`](https://aur.archlinux.org/packages/clod-clash-bin) AUR package for [Clod Clash](https://github.com/Mrvibecodic/clod-clash).

`.github/workflows/update.yml` runs every 3 hours. When upstream publishes a new stable release (`clod-vX.Y.Z`; prereleases are skipped), it bumps `pkgver`, updates checksums, builds the package with `makepkg` in an Arch container and pushes `PKGBUILD` and `.SRCINFO` to the AUR. A push to `master` that changes `PKGBUILD` (for example a `pkgrel` bump or new dependencies) is synced to the AUR the same way.

The workflow needs the `AUR_SSH_PRIVATE_KEY` secret: a passphrase-less key used only by CI and registered in the AUR account.

Edit the package here, not in the AUR repository: the AUR rejects subdirectories such as `.github`, so this repository's history can no longer be pushed there directly.

## Install

```sh
yay -S clod-clash-bin
```
