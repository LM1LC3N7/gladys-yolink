# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.2.2] - 2026-12-09

### Changed

- Trademark notice for YoLink completed (no logo: the official site is unreadable)

## [0.2.1] - 2026-12-04

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.2.0] - 2026-11-25

### Changed

- **Closing a water valve (shutting the water off) is never refused any more
  and needs no option**: it protects (Louis's rule of 2026-11-25). The
  shutoff leaves at once, without reading the valve first, even during a
  pause YoLink asked for (one request), and is kept, also across a restart,
  until the valve itself shows it closed after it was sent (its answer, a
  live event, or a state read with a newer report: the cloud's cache never
  confirms it). It is sent again if needed (read again 60 s after each send,
  15 s after a failed one; 3 times, then every 15 minutes), again when YoLink
  answers after an outage; the resends wait for the pause YoLink asks for. A
  LeakStop asleep (class A) is tried again the same way. It is given up 24
  hours after it first left, as the integration status says. Once seen
  closed, reopening the water in the YoLink app is never fought.
- Opening a valve stays off by default; when allowed, it must leave within
  3.5 seconds, is refused within 20 seconds of a shutoff of the same valve
  not yet seen closed, and an opening sent lets an older shutoff go.
- The integration starts from the configuration Gladys gave at the
  connection; if it is missing, it is asked again, spaced, with an exact
  status (never taken for refused credentials).
- Integration SDK 0.16.1 (no change for the devices).

### Added

- **Buttons "Shut the water off" and "Turn the water on"** on the water
  valves (opening behind its option), and "Valve open" (read only). A button
  is never reached by a "turn everything off" command or a scene acting on
  every switch.

### Removed

- The valve switch is no longer offered for a device added from now on. A
  device added before keeps it, even when saved again from Discovery: your
  scenes still close the valve, but a "turn everything off" could now shut
  the water off. **What to do**: in your scenes, replace the valve switch
  with the "Shut the water off" button. To get rid of the switch,
  delete the device in Gladys and add it again from Discovery.
- The option "Allow closing the water valves" (`allow_valve_close`): closing
  is always allowed. A configuration that still holds it keeps working, the
  value is ignored.

## [0.1.2] - 2026-10-23

## [0.1.1] - 2026-10-17

### Added

- YoLink account through a User Access Credential (UAID and secret key) of the
  official Open API v2: access token renewed before it expires, refused
  credentials reported without retrying.
- Door, motion, water leak, temperature and humidity, and vibration sensors,
  with their batteries.
- Plugs and switches (with the power of the Energy plugs), each socket of the
  power strips (the USB ports first on the YS6801), water valves, Lock M1 and
  M2 locks, sirens and garage doors (state from their paired door sensor),
  settable from Gladys.
- Unlocking, opening a garage door, opening a water valve and closing one are
  off by default, each behind its own option; stopping a siren has its own
  option too (on by default).
- Garage doors as a cover command (`shutter`/`state`: open 1, close -1; stop
  refused, the YoLink controller only toggles), never a switch, so a "turn
  everything on/off" cannot reach a door. External id unchanged
  (`…:yolink:<deviceId>:garage`), but its category and type changed from
  `switch`/`binary` during development: not released, no migration.
- Garage doors: one command at a time per door, the sensor read again just
  before a toggle (refused when that read fails, or the sensor is offline or
  without a state), refused before sending when not ready 3.5 s after it
  arrived (Gladys waits 5 s for the answer), and any new command within a
  minute of a toggle refused ("command ignored") until the sensor reports a
  state other than the one of departure (an unknown state never ends it). The
  deadline is checked again before the read and before any send or resend
  after a token renewal. The option and the docs say that a wrong sensor
  makes a "close" open the door, even with opening off.
- Live events over MQTT on the US and EU clouds, on by default, with an option
  to turn them off. YoLink's MQTT is not encrypted: the access token, the
  device ids and every device event travel in clear between Gladys and
  YoLink's broker; the docs, the README and the option say so, and how to turn
  it off. A full refresh every 30 minutes
  (10 to 1440); pauses after errors and when YoLink reports its limits
  reached (the Discovery scan and the test button wait too); badges for
  offline devices and paused live events.
- A clear message when a LeakStop in power-saving mode does not answer; the
  FlowSmart Meter, which has no valve, is skipped.
- "Test the connection" button with a summary of the account.
- Feature names in French or English.
- `LICENSE` (Apache-2.0) and `THIRD_PARTY_NOTICES.md` (yolink-api, MIT),
  copied into the image.

[Unreleased]: https://github.com/LM1LC3N7/gladys-yolink/compare/v0.2.2...HEAD
[0.2.2]: https://github.com/LM1LC3N7/gladys-yolink/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/LM1LC3N7/gladys-yolink/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/LM1LC3N7/gladys-yolink/compare/v0.1.2...v0.2.0
[0.1.2]: https://github.com/LM1LC3N7/gladys-yolink/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-yolink/releases/tag/v0.1.1
