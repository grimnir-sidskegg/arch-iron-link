# arch-iron-link

Arch Linux packaging for [iron-link](https://github.com/grimnir-sidskegg/iron-link).

- `arch/` — `iron-link-bin`, built from the release tarball (no Go or
  Flutter toolchain needed): `cd arch && makepkg -si`.
  New release: bump `pkgver`, reset `pkgrel=1`, commit.
