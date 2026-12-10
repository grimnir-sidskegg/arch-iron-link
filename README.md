# iron_link_pkg

Local packaging recipes for iron-link, kept out of the main repo.

- `arch/` — `iron-link-bin` from the release tarball: `cd arch && makepkg -si`.
  New release: bump `pkgver`, reset `pkgrel=1`, commit here.
