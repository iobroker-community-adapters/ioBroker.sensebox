# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

`iobroker.sensebox` is an ioBroker adapter that polls the public openSenseMap API
(`https://api.opensensemap.org/boxes/<boxId>`) for a configured list of senseBoxes and writes the last
measurement of every sensor into ioBroker states. Read-only, cloud, poll, no `sendTo` API.

TypeScript (CommonJS output). Sources live in `src/`, the published/runnable code is the compiled `build/`
(`package.json` `main` is `build/main.js`). `build/` is gitignored — always run the build before starting the
adapter or the integration tests.

## Commands

```bash
npm run build                             # tsc -p tsconfig.build.json  -> build/
npm run watch                             # same in watch mode
npm run check                             # type check only (tsconfig.json, noEmit)
npm run lint                              # eslint (@iobroker/eslint-config, flat config)
npx eslint -c eslint.config.mjs --fix src # autofix + prettier formatting

npm run test:package                      # validates package.json / io-package.json / admin JSON (fast)
npm run test:integration                  # starts a real js-controller + adapter instance
npm run translate                         # translate-adapter, en.json is the reference
npm run release-patch                     # @alcalzone/release-script, moves README changelog into io-package news
```

There is deliberately **no `prepare` script** — `npm ci`/`npm install` does not build. Because `build/` is
neither committed nor built on install, `common.nogit` is `true` in `io-package.json`: the adapter can only be
installed from npm, not from GitHub. The integration test requires that **no** js-controller is running on the
machine, otherwise it aborts with "JS-Controller is already running!".

## Architecture

| Path | Content |
| --- | --- |
| `src/main.ts` | the whole adapter: one `Sensebox extends utils.Adapter` class |
| `src/lib/types.ts` | shapes of the openSenseMap API answer (`SenseBox`, `Sensor`) |
| `src/lib/utils.ts` | `computeDeviceId`, `computeSensorId`, `getStateRole`, `isObject` |
| `src/lib/adapter-config.d.ts` | augments `ioBroker.AdapterConfig` |
| `admin/jsonConfig.json` | the configuration dialog |

`src/lib/adapter-config.d.ts` is hand-maintained and must be kept in sync with `native` in `io-package.json`
**and** with `admin/jsonConfig.json` — nothing generates it.

### Polling

`onReady()` schedules `query()` immediately; `query()` fetches every box **sequentially** with `axios`
(60 s timeout, `User-Agent: ioBroker.sensebox <version>`) and reschedules itself with
`queryInterval * (0.85 … 1.15)` so the instances do not hit the API in lockstep. The timer is
`this.setTimeout` from adapter-core (cleared on unload). A failed box is logged and skipped; HTTP 5xx is
logged as `warn` (server side), everything else as `error`, with the API's `message` appended if present.

### Objects and states

- Device: `sensebox.<i>.<boxId>`, `native.exposure` / `native.model`.
- State per sensor: `sensebox.<i>.<boxId>.<title>_<sensorType>_<suffix>`, `common.type = number`, read-only,
  role from the sensor icon (`osem-thermometer` → `value.temperature`, `osem-humidity` → `value.humidity`,
  else `value`). The value is `parseFloat(lastMeasurement.value)`, `ts` is the measurement time.
- `<suffix>` is the tail of the sensor id that differs from the box id (at least 4 chars). The comparison in
  `computeSensorId()` starts at index 1 — do not "fix" that, it would change the IDs of existing states.
- Objects are created with `setObjectNotExistsAsync`, so renamed sensors keep their old object name.

### Admin configuration

`admin/jsonConfig.json` (`common.adminUI.config = "json"`). Translations are the flat
`admin/i18n/<lang>.json` files, selected by `"i18n": true`.

- `queryInterval` is stored in **milliseconds** (default 60000). The old HTML dialog displayed seconds and
  multiplied on save; JsonConfig has no transform, so the dialog now shows milliseconds (min 60000).
- `boxes` is stored as a **string array**; the `chips` control without `delimiter` stores exactly that.

## Release flow

Changelog lives in `README.md` under the `### **WORK IN PROGRESS**` placeholder comment; `release-script`
(config in `.releaseconfig.json`) moves it into `io-package.json` `common.news`. CI
(`.github/workflows/test-and-release.yml`) type-checks and lints (`ioBroker/testing-action-check`), then runs
the adapter tests on Node 22/24/26 × Linux/Windows. Pushing a `v*` tag (done by `npm run release-*`)
publishes to npm via trusted publishing.
