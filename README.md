# dde-tray-loader packaging source snapshot

This repository is not the upstream `dde-tray-loader` project.  It is the
build-ready source snapshot shared by the Gentoo DDE overlay and the Ubuntu
`ubuntu-deepinde` PPA.

- Upstream: https://github.com/linuxdeepin/dde-tray-loader
- Version: 6.2.2 (kept because its tray/datetime/system-tray plugins work
  with the DDE 6.3 shell)
- The overlay's applet-size fallback patch is already merged.

Patches are maintained in
https://github.com/Gentoo-deepinDE/dde-overlay
(`dde-base/dde-tray-loader/files/`).  The overlay ebuild and the Ubuntu
package pull this repository's tag directly; they do not apply patches at
build time.

Ubuntu packaging: https://github.com/Gentoo-deepinDE/ubuntu-dde
