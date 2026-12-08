# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [1.1.4] - 2026-12-08

### Changed

- Trademark notice for Google Nest (unofficial, not affiliated)

## [1.1.3] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [1.1.2] - 2026-10-13

### Changed

- Shared tooling of the LM1LC3N7 Gladys integrations: CI on Node 22 and 24 with `npm audit`, Release workflow driven by this changelog, GitHub Releases from its sections, grouped Dependabot updates.
- Gladys integration SDK 0.15: poll-frequency and batch validation of the discovered devices, state heartbeat, the SDK fake Gladys for the tests.

## [1.1.1] - 2026-10-12

### Changed

- Configuration screen as a numbered checklist (1. before you start, 2. Cloud
  project with direct links to enable the APIs, the consent screen and the
  credentials, 3. Device Access project, 4. connect, 5. events), the local
  connection and the existing topic moved to a final "Advanced" section.

## [1.1.0] - 2026-10-12

### Added

- "Google account" button (`oauth2` field): the connection completes by
  itself through the Gladys redirect page (a free static page, no Gladys
  Plus) or your own HTTPS address; the local copy-and-paste connection stays
  available as "Google account (local)".
- "Google Cloud project ID" option: the integration creates the Pub/Sub topic
  `gladys-google-nest`, lets Google publish on it and creates its
  subscription; only the topic name is left to enter in the Device Access
  console, shown in the status until the first event arrives.
- Clearer hints: Pub/Sub API not enabled, account that cannot manage the
  Cloud project, invalid project ID; "Test the connection" sets the events
  up too and says what is left to do.

### Changed

- Setup guide reordered: connect first, events last, 15 minutes.

## [1.0.0] - 2026-10-12

### Added

- Local Google account connection through the official Smart Device
  Management API (your own Device Access project and Google Cloud OAuth
  client), never through Gladys Plus, a server of the author or a third-party
  redirect page: Google's own redirect page, and a copy and paste of its
  address into the "Finish the connection" action.
- Setup guide: Matter-compatible Nest thermostats (2020, Learning 4th gen)
  can be paired locally with the Gladys Matter integration instead.
- Thermostats: temperature, humidity, activity (heating, cooling, idle), mode
  (heat, cool, heat · cool, off), heating and cooling setpoints, Eco and fan
  timer.
- Cameras, doorbells and Nest Hub Max: picture (live for RTSP cameras, event
  picture or clip preview frame for WebRTC ones), motion, person and doorbell
  states.
- Real-time events from your own Pub/Sub topic (no Gladys Plus needed): the
  integration creates its subscription, updates the thermostats instantly and
  fires the scene triggers "doorbell pressed", "motion detected", "person
  detected" and "sound detected".
- Scene action "take a Nest snapshot", "Test the connection" button, and
  configurable refresh, snapshot and fan run time.

[Unreleased]: https://github.com/LM1LC3N7/gladys-google-nest/compare/v1.1.4...HEAD
[1.1.4]: https://github.com/LM1LC3N7/gladys-google-nest/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/LM1LC3N7/gladys-google-nest/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/LM1LC3N7/gladys-google-nest/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/LM1LC3N7/gladys-google-nest/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/LM1LC3N7/gladys-google-nest/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/LM1LC3N7/gladys-google-nest/releases/tag/v1.0.0
