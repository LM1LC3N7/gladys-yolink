# gladys-yolink

[Gladys Assistant](https://gladysassistant.com) external integration for
**YoLink** (YoSmart), through the official **YoLink Open API v2**: door,
motion, water leak, temperature and humidity, and vibration sensors, plugs,
switches and power strips, water valves, locks, sirens and garage doors, with
live events over MQTT. Unlocking, opening a garage door and opening a water
valve are off until the user allows them; closing a water valve (shutting the
water off) is never refused and is kept until YoLink shows it closed.
Unofficial, not
affiliated with YoSmart.

User documentation: [docs/en.md](docs/en.md) · [docs/fr.md](docs/fr.md).

> **Work in progress (milestone 1).** Tested with simulated answers only, not
> yet with real YoLink devices.

## How it works

```
Gladys ⇄ SDK ⇄ src/handlers.js ⇄ src/app.js (YoLinkApp) ⇄ src/client.js ⇄ src/yolink.js ⇄ api.yosmart.com / api-eu.yosmart.com
                                   ├─ src/live.js       MQTT (MQTT.js) yl-home/<home>/+/report, US and EU brokers
                                   ├─ src/inventory.js  device lists and readings (pure)
                                   ├─ src/devices.js    -> Gladys devices and states (pure)
                                   └─ src/publisher.js  300 states/min, moments queued
```

- **Account**: a User Access Credential (UAID + secret key, `secret` field)
  made in the YoLink app. `POST https://api.yosmart.com/open/yolink/token`
  (`client_credentials`) gives a 2-hour access token, renewed 5 minutes before
  it expires with the refresh token (the credentials again if that fails), and
  once when the API answers a token error (000103, 010103, 010104). Refused
  credentials are never retried by themselves. Nothing is written to `/data`.
- **Reading**: `Home.getGeneralInfo` (home id), `Home.getDeviceList` on the US
  cloud and, when the home has EU devices, on the EU cloud (their tokens), then
  `<type>.fetchState` per device (`getState` when unsupported), at start and
  every 30 minutes (10 to 1440). Errors back off 1, 2, 5, 10 then 15 minutes;
  "limits reached" (010301) pauses 15 minutes; a device that does not answer
  (000201…) is marked offline and the refresh goes on.
- **Live events**: one MQTT connection per cloud in use (TCP 8003, the access
  token as user name, no password, a random client id), `reconnectPeriod: 0`
  and our own reconnection (30 s up to 5 min, at most 8 new connections per 5
  minutes: YoLink allows 10). The events yolink-api keeps (`*.Report`,
  `*.Alert`, `*.StatusChange`, `*.getState`, `*.setState`, `*.DevEvent`,
  `THSensor.DataRecord`). Refused credentials while reconnecting stop
  everything, like a refused refresh.
- **Live events are unencrypted (on by default, Louis's decision of
  2026-10-17)**: YoLink's MQTT has no TLS (8003 TCP, 8004 WebSocket; a TLS
  handshake fails on both). Between the Gladys host and
  `mqtt.api.yosmart.com:8003` (and `api-eu.yosmart.com:8003` for EU devices),
  the access token (MQTT user name, valid about 2 h, enough to command every
  device of the account), the home id, the device ids and every device event
  (doors, motions, leaks, temperatures, lock/valve/siren/plug states,
  batteries, command answers) travel in clear. The secret key, the UAID and
  the commands never use MQTT (HTTPS only). Without TLS, someone on the path
  can also forge events (and trigger scenes); YoSmart offers no TLS port. To turn it off: untick the
  `live_events` option ("Live events (unencrypted MQTT)") in the
  configuration and save; the connections close at once and only the HTTPS
  full refresh remains. See "Privacy" in [docs/en.md](docs/en.md).
- **Devices**: `ext:<selector>:yolink:<deviceId>`; the garage controller takes
  its state from the door sensor paired with it (`parentDeviceId`). YS6801
  channel 0 is the USB ports.
- **Commands**: `<type>.setState` (plugs, switches, sockets with `chs`, valves,
  locks, sirens) and `<type>.toggle` (garage doors), behind the safety options
  (`allow_unlock`, `allow_garage_open`, `allow_valve_open`,
  `allow_siren_stop`). Valves: buttons `water_close` / `water_open` and
  `valve_open` (read only); the `valve` switch of 0.1.0-0.1.2 is still
  understood, offered only to a device that already has it. Closing a valve behind no option (src/shutoff.js):
  sent at once, kept in memory and in `/data/yolink-shutoffs.json` until a
  state read started after the send, or a live report received after it,
  shows the valve closed (device online) — the state read only with a report
  newer than the send, the answer of the valve to its setState confirms too;
  read again 60 s after each send
  and sent again (3 times, then every 15 min), sent again at a restart and
  when YoLink answers after a failure, waits for a rate-limit pause, given up
  24 h after its first send (monotonic, in the status). An opening is refused
  within 20 s of a shutoff and lets an older shutoff go. The garage door is a `shutter`/`state` feature (open 1,
  close -1; stop 0 refused, the controller only toggles), never a switch, so
  a "turn everything on/off" cannot reach it. A garage command reads the
  sensor again first (refused when offline, unknown or not answered within
  the 3.5 s deadline kept under Gladys's 5 s ack), runs one at a time, and
  after a toggle any new command is ignored for 60 s unless the sensor
  reports a state other than the one of departure.

## Development

```bash
npm install
npm test                                        # node --test, no network
npm run lint && npm run format:check
npm run audit
npx github:GladysAssistant/integration-store .  # store admission checks
```

`test/fixtures/yolink.js` holds device lists and states shaped like the
documentation (made-up values); `test/helpers/fakeYoLink.js` serves them
behind the transport (token endpoint, US and EU APIs) and fakes the MQTT
brokers.

## Credits

- [YoSmart-Inc/yolink-api](https://github.com/YoSmart-Inc/yolink-api) (MIT),
  YoSmart's official Python library (the one of Home Assistant): endpoints,
  the US/EU split and the EU tokens, device types, accepted MQTT events, paired
  devices, battery levels. Read as the reference and ported to JavaScript (no
  Python runs here).
- The [YoLink Open API documentation](https://doc.yosmart.com) (Open API V2,
  error codes, device methods).
- [MQTT.js](https://github.com/mqttjs/MQTT.js) (MIT), the MQTT client, a runtime
  dependency.

## Releasing

**Actions → Release → Run workflow** (patch / minor / major): bumps the
version in `package.json` and the manifest, rolls `CHANGELOG.md`, tags, builds
the multi-arch image to GHCR and publishes the GitHub Release. The
`gladys-assistant-integration` topic lists the repository in the Gladys store
(added at the first real release).

## License

Apache-2.0 (see [LICENSE](LICENSE)); the logic ported from yolink-api (MIT)
is listed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md). YoLink and its logo are trademarks of YoSmart Inc. This integration is unofficial and is not affiliated with, endorsed or sponsored by YoSmart Inc.
