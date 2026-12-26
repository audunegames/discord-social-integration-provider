# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).


## [0.2.1] - 2026-12-26

### Added

- Added `onActivityJoin` event to listen to accepting Discord activity invites.
- Added methods to register launch commands and Steam applications to support launching games through Discord activity invites.

### Fixed

- Removed setting rich presence to `null` when `ClearRichPresence` is called to avoid null reference exceptions.

## [0.2.0] - 2026-08-17

### Added

- Discord users now implement equality methods and can check if any game or the current game is being played.

## [0.1.0] - 2026-08-16

### Added

- A social provider component connecting the Discord Social SDK to Audune Social Integration.
- Get the current user for Discord.
- Set rich presence to Discord.