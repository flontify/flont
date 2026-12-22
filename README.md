# Flont

A browser for Windows and Android that blocks ads and trackers.

This repository holds only the finished programs. You find them under [Releases](https://github.com/flontify/flont/releases):

- **Windows:** `flont-…-windows.exe`. There is no installer: put the file where you want to keep it and start it. Windows may warn about an unknown publisher the first time.
- **Android 7 and newer:** `flont-…-android.apk`. Your phone asks you to allow the installation.

Versions with `beta` in their number are test versions.

## Updates

Flont looks here for a new version every day and installs it when you say so. In its settings you can choose between official and beta versions, or turn the search off.

`official.json` and `beta.json` name the newest version of each channel. They are signed with a key that is not on GitHub, and Flont refuses anything that does not match.

## Software by others

[THIRD-PARTY.txt](THIRD-PARTY.txt) lists it with its licences. The source of the parts under the Mozilla Public License 2.0 is at [brave/adblock-rust](https://github.com/brave/adblock-rust), [servo/rust-cssparser](https://github.com/servo/rust-cssparser), [servo/stylo](https://github.com/servo/stylo) and [upsuper/dtoa-short](https://github.com/upsuper/dtoa-short).

The filter lists and uBlock Origin's scriptlets (GPLv3) are not part of these programs. Each installation downloads them from their own sources.
