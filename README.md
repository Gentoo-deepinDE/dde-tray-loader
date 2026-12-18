# dde-tray-loader

Shared, distribution-neutral source snapshot for the two packaging targets:

- Gentoo overlay: https://github.com/Gentoo-deepinDE/dde-overlay
- Ubuntu 26.04 packaging: https://github.com/Gentoo-deepinDE/ubuntu-dde

The overlay is the source of truth for versions, patches and build
decisions.  This tree contains the build-ready source without Debian
packaging; the `debian/` directory lives in
`ubuntu-dde/packages/dde-tray-loader`.  Upstream README files are kept as
`README.upstream*.md`.

Upstream: https://github.com/linuxdeepin/dde-tray-loader
Snapshot: 6.3.1-r1 (load the eye-comfort-mode quick plugin on Wayland)
