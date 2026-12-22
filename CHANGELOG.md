# Changelog

All notable changes to this integration are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[semantic versioning](https://semver.org/), bumped by the Release workflow.

Describe each change under `## [Unreleased]` as you make it. The Release workflow
moves that section under the version it ships, and the section becomes the notes of
the version's GitHub Release.

## [Unreleased]

## [1.3.5] - 2026-12-22

- Maintenance release, no functional change.

## [1.3.4] - 2026-11-23

### Fixed

- Devices were never created when a movie name (or a device name) began or ended with a
  space: Gladys refused the whole list (`supported_options ... must not have leading or
trailing whitespace`). Names are now trimmed.

## [1.3.3] - 2026-11-16

- Maintenance release, no functional change.

## [1.3.2] - 2026-11-16

- Update `@gladysassistant/integration-sdk` to 0.16.1 (security update).

## [1.3.1] - 2026-11-16

- Maintenance release, no functional change.

## [1.3.0] - 2026-10-25

### Added

- Search keywords for the Gladys catalog (Christmas lights, Christmas tree, string
  lights, LED strip, xled…).

### Changed

- Gladys 5.3.0 or later is now required (catalog keywords).
- Gladys integration SDK 0.16.
- A poll only sends Gladys the values that changed, plus every value every 30
  minutes; the read that follows a Gladys order is still sent whole.
- The Release workflow runs the full store admission checks once the image is
  published.

## [1.2.1] - 2026-10-23

- Maintenance release, no functional change.

## [1.2.0] - 2026-10-13

### Added

- German and Spanish translations (configuration screen, messages, widgets, documentation).

### Fixed

- The English documentation names the Gladys screens as the Gladys interface does.

## [1.1.0] - 2026-10-12

### Changed

- `@gladysassistant/integration-sdk` updated to 0.15.0.
- Requires Gladys 5.2.0: the "Modes" buttons of the Twinkly widget now carry a "Play…"
  form — any mode, movie or effect of that Twinkly in one list, plus an optional
  brightness — next to on/off and two mode buttons (it had three).

### Fixed

- The release script no longer takes the mention of the Unreleased heading in the changelog intro for the section itself, which had left the previous release notes inside the intro.

## [1.0.1] - 2026-10-11

### Added

- Twinkly devices driven over the local network (`/xled/v1` API, no cloud): on/off,
  brightness, solid color (firmware 2.7.1+) and a scene list with the movies, the
  playlist and the built-in effects.
- Discovery by network scan (UDP broadcast on port 5555, sent by the Gladys core)
  and by IP addresses typed in the configuration; a device that changed IP is found
  again.
- Per-device `local` / `unreachable` transport badge and connection status.
- "Test the connection" and "Identify a Twinkly" in the Configuration screen.
- Gladys 5.1 scene triggers (a Twinkly changed mode, is unreachable, answers again),
  scene actions (play a movie, play an effect, change the mode) and a Twinkly
  dashboard widget with "All on" / "All off" buttons.
- CI on Node 22 and 24, store admission checks and Docker build on pull requests,
  Release workflow, GitHub releases, Dependabot.
- `SECURITY.md`, `CHANGELOG.md` and `CLAUDE.md`.
- The Twinkly widget can show one chosen Twinkly: live brightness, state, scene,
  color, IP, LEDs, firmware, and a set of buttons picked in its settings (on/off,
  previous/next scene, identify; brightness −/+/max; modes; solid colors).

[Unreleased]: https://github.com/prohand/gladys-twinkly/compare/v1.3.5...HEAD
[1.3.5]: https://github.com/prohand/gladys-twinkly/compare/v1.3.4...v1.3.5
[1.3.4]: https://github.com/prohand/gladys-twinkly/compare/v1.3.3...v1.3.4
[1.3.3]: https://github.com/prohand/gladys-twinkly/compare/v1.3.2...v1.3.3
[1.3.2]: https://github.com/prohand/gladys-twinkly/compare/v1.3.1...v1.3.2
[1.3.1]: https://github.com/prohand/gladys-twinkly/compare/v1.3.0...v1.3.1
[1.3.0]: https://github.com/prohand/gladys-twinkly/compare/v1.2.1...v1.3.0
[1.2.1]: https://github.com/prohand/gladys-twinkly/compare/v1.2.0...v1.2.1
[1.2.0]: https://github.com/prohand/gladys-twinkly/compare/v1.1.0...v1.2.0
[1.1.0]: https://github.com/prohand/gladys-twinkly/compare/v1.0.1...v1.1.0
[1.0.1]: https://github.com/prohand/gladys-twinkly/releases/tag/v1.0.1
