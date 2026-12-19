# Proposed release strategy for Lurker

Publish one versioned release per tag across all 11 platforms. Use GitHub
and distribution-run services where we can create and update our own
packages without waiting for a reviewer. Skip any route that requires a
sponsor, an individual exception or a server we have to run.

## What goes where

- `lurker-security/lurker` owns the source tags and GitHub Releases. Attach
  a tested binary for each supported OS version and architecture, along
  with checksums and signatures. Keep older releases available.
- `lurker-security/lurker-packaging` holds the build recipes and install
  instructions for all 11 platforms. Tag the matching recipes for each
  release so users can build a specific version. Packaging fixes can ship
  independently with a new package revision.
- AUR needs a separate Git repository for each package base. Keep the
  Arch recipes here and publish each directory to its own AUR repository.
  The Homebrew tap and Gentoo overlay can live in this GitHub repository.

There is no rolling release. On Arch, `lurker-git` builds the latest
`main` when the user runs the recipe.

## Publishing routes

Every platform gets a source recipe here and a prebuilt download on
GitHub Releases. A local recipe plays the same role as a source
`PKGBUILD` on Arch. Users can inspect it and build the package themselves.

| Platform | Source recipe | Prebuilt package and updates |
| --- | --- | --- |
| Arch Linux | Keep `lurker` for tagged source and `lurker-git` for `main` | Add `lurker-bin` on AUR to install the tagged GitHub binary. |
| macOS | Build script for the tagged source | Publish a Homebrew cask in our own tap pointing to the signed GitHub DMG. |
| Gentoo | Source ebuild in our GitHub overlay | Add a binary ebuild that fetches the tagged GitHub build. |
| Debian | Debian source package with `debian/` | GitHub `.deb`. Optional personal openSUSE Build Service (OBS) project for APT updates. |
| Ubuntu | Debian source package for the target Ubuntu series | GitHub `.deb`. Optional personal Launchpad PPA for APT updates. |
| Fedora | RPM spec and source RPM | Install the GitHub `.rpm` with DNF. |
| openSUSE Leap | RPM spec with Leap dependencies | GitHub `.rpm`. Optional personal OBS project for Zypper updates. |
| FreeBSD | Local FreeBSD port | Install the GitHub `.pkg` with `pkg add`. |
| NetBSD | Local pkgsrc recipe | Install the GitHub `.tgz` with `pkg_add`. |
| OpenBSD | Local port under `mystuff` | Verify the signing key and install the signed GitHub `.tgz` with `pkg_add`. |
| DragonFly BSD | Local DPorts recipe | Install the GitHub `.pkg` with `pkg add`. |

For all four BSDs, publish the recipe and binary on GitHub only. A local
port is a directory of build instructions that we can publish ourselves.
Users who install a file directly from GitHub need to download the next
version themselves.

## When to add a hosted package feed

Start with GitHub and our existing AUR access. Add OBS or a PPA only if
the full source bundle, including bundled third-party code, qualifies
without manual approval. One personal OBS project can target both Debian
and Leap. Launchpad takes a signed source package and builds the Ubuntu
`.deb` itself. Test each service's builds separately before recommending
its feed to users.
