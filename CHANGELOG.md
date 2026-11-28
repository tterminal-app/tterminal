# Changelog

Notable changes in each tterminal release. Desktop builds are on the
[releases page](https://github.com/tterminal-app/tterminal/releases); the iOS version is on the App Store.

## 1.0.1 (2026-11-28)

### Fixed

- An idle terminal kept redrawing about 60 times a second, so tterminal used CPU all the time even when nothing was being printed. It now redraws only when the screen changes (new output, scrolling or a resize).
- iPhone Duo: opening tterminal on the unfolded inner screen left it stuck on the launch screen.
- iPhone and iPad: opening a link, for example Cmd-clicking a URL in the terminal, did nothing. Links now open in the browser.

### Added

- Settings: the Sync section links to [tterminal-sync](https://github.com/tterminal-app/tterminal-sync), for running your own sync server.

## 1.0.0 (2026-11-10)

First release.
