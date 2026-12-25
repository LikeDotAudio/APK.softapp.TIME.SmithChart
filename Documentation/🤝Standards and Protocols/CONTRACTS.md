# Contracts — Smith Chart Clock

← [Wiki home](../README.md)

The page has no network interface of its own: no MQTT topic, no HTTP route and no stored setting in its eight scripts. These are the contracts it does keep.

## Host contract: `display.json`

The APK.audio OS reads [`display.json`](../../display.json).

| Key | Value |
|---|---|
| `id` | `TIME-SMITHCHART` |
| `entry` | `smith_chart_clock.html` |
| `kind` / `class` | `web` / `artifact` |
| `group` / `subGroup` | `Big Picture` / `Clock Faces` |
| `topic` | `APK.audio/Gui/Display/SmithChartClock` |
| `autostart` | `false` |

The Clock window frames the page by path: `OS.SMITH_CLOCK_PAGE` in `PODS/POD.THIN/OS/Clock/mount-clock/mount-clock.js:26`.

## App description (inputs, outputs, controls)

`window.APKSoftapp.describe({...})`, `js/frame.js:476`.

| Kind | Name | From / to |
|---|---|---|
| Input | The time | Browser clock while LIVE; else sliders, preset or time lapse |
| Input | Wheel assignment | The angle and length pickers beside each slider |
| Output | The chart | Canvas, parameter strip and day-history readouts |
| Output | Snapshot PNG | `smith-chart-clock-<ms>.png` download |
| Output | Audio Tick | A short tone each second |
| Control | LIVE / CUSTOM, time lapse, presets, zoom and pan, plot pair, trail, layers, colour engine | |

Declared problem codes: `unsupported_browser`, `script_error`. `unsupported_browser` is raised when Web Audio is absent (`js/canvas-view.js:152`).

## Vendored shared contracts

| File | Loaded at |
|---|---|
| `vendor/apk-contracts/apk-contracts.global.js` | `smith_chart_clock.html:408` |
| `vendor/apk-softapp/apk-softapp.js` | `smith_chart_clock.html:409` |

Both are generated copies from the monorepo. Do not edit them here.

## Script load order

`smith_chart_clock.html:410`–`417` loads `rf-math`, `state-controls`, `canvas-view`, `render-chart`, `render-loci`, `render-pivot`, `lapse-corners`, `frame`. They are classic scripts that share one global scope, so the order is part of the contract.

## Data tables in the code

| Table | What it fixes | Kept at |
|---|---|---|
| `PALETTE` | Every recolourable colour, with its label | `js/rf-math.js:10` |
| `HAND_MAGS` | Default radius of each wheel: minute 0.95, second 0.85, hour 0.60, date 0.45, month 0.30, year 0.18. The year hand does not use 0.18: its radius is always the two-digit year / 100 (`js/rf-math.js:281`, `:305`); 0.18 draws only its VSWR ring (`js/render-loci.js:173`) | `js/rf-math.js:37` |
| `GRID_MAJOR` / `GRID_MINOR` | Resistance and reactance gradations; no value in both | `js/rf-math.js:53` |
| `PLOT_PAIRS` | Seven wheel pairs that make a locus | `js/rf-math.js:85` |
| `RADIAL_SCALES` | Eleven rulers, each with `rhoOf` and `valueOf` | `js/rf-math.js:429` |
| `LAPSE_SPANS` | `day`, `week` (starts Sunday), `year` | `js/lapse-corners.js:10` |

## RF conventions (the external standard)

| Relation | Kept at |
|---|---|
| `z = (1 + Γ) / (1 − Γ)`, reference `Z0 = 50 Ω` | `SmithMath.gammaToImpedance`, `js/rf-math.js:192` |
| `y = 1/z` | `SmithMath.gammaToAdmittance`, `js/rf-math.js:207` |
| `SWR = (1 + |Γ|) / (1 − |Γ|)` | `swrFromRho`, `js/rf-math.js:427` |
| Return loss `−20 log10 |Γ|` | `SmithMath.buildDayPath`, `js/rf-math.js:344` |

The composite of two wheels is their vector sum divided by the sum of their lengths, so it stays in the unit circle (`SmithMath.compositePolar`, `js/rf-math.js:326`).

## Test contract

`npm test` runs `test/smith.test.mjs` with Node and no dependencies. It runs the page script headless and checks SWR, the rulers, the grid, the hands and the plot pairs.

## Page globals called from markup

| Global | Called by | Kept at |
|---|---|---|
| `startLapse(span, ms)`, `stopLapse()` | the time-lapse buttons; `span` is `day`, `week` or `year` | `js/lapse-corners.js:29` |
| `applyPreset(type)` | `now`, `smith1939`, `radar1944`, `apollo1969`, `tech1999`, `y2k` | `js/canvas-view.js:209` |
| `nudgeZoom(f)`, `resetZoom()` | `− Out`, `+ In`, `Fit` | `js/state-controls.js` |
| `exportSnapshot()` | `Snapshot PNG` | `js/canvas-view.js:241` |
| `toggleAudioTick()` | `Audio Tick` | `js/canvas-view.js:139` |

## Settings and control values

| Item | Value | Kept at |
|---|---|---|
| `config` | `z0` 50, layer switches, `plotPair` `hour+minute`, `loggedPairs`, `trailMinutes` 240, `dayPathSampleMinutes` 2, `colorEngine` `rf-phasor`/`date-dna`/`mood`, spiral years 1900 to 2050. Held in memory only | `js/state-controls.js:16` |
| Zoom | 1 to 24 (`MAX_ZOOM`) | `js/canvas-view.js:23` |
| Sliders | year 1900-2100, month 1-12, day 1-31, hour 0-23, minute 0-59, trail 15-1440 step 15 | `smith_chart_clock.html` |
| Layer names | `hour`, `minute`, `second`, `calendar`, `composite`, `dayPath`, `admittance`, `pivotTrace`, `triangle`, `vswr`, `resistance`, `reactance`, `landmarks`, `regions`, `rimScales`, `radialScales`, `spiral` | `js/state-controls.js:216` |
| Layer weight and style | `0.5`, `1`, `2`, `3.5`; `drawn`, `solid`, `long`, `short`, `dotted` | `js/state-controls.js:241` |

## Wheel routing

Fields `second`, `minute`, `hour`, `day`, `month`, `year` each drive one angle target and one length target. A later field in this order wins (`js/rf-math.js:106`).

| Target | Meaning |
|---|---|
| `none`, `second`, `minute`, `hour`, `date`, `month`, `year` | a wheel |
| `corner:hour`, `corner:second`, `corner:date` | a triangle corner (length only) |
| `arm:hour`, `arm:minute`, `arm:second`, `arm:date`, `arm:month`, `arm:year`, `arm:sigma` | an arm, pivot to rim (length only) |
| `side:hour-second`, `side:hour-date`, `side:second-date`, `pivot` | triangle side or pivot distance (length only) |

## Derived formulas (decorative, not RF)

| Formula | Value | Kept at |
|---|---|---|
| Date DNA colour | `R = 200 + month`, `G = 100 + day`, `B = year mod 100`, each at most 255 | `js/rf-math.js:379` |
| Solar mood | hue from day of year, lightness from hour of day | `js/rf-math.js:393` |

## Further page input and test details

- Length targets for a time field are kept at `js/rf-math.js:128`-`144` and `js/state-controls.js:118`-`137`.
- Mouse wheel zooms about the cursor, drag pans, double-click resets, hover reads `|Γ|`, Z and VSWR (`js/canvas-view.js:250`-`307`).
- The hidden spans `liveDateStr` and `liveTimeStr` hold `YYYY-MM-DD` and `HH:MM:SS` (`smith_chart_clock.html:11`-`13`, `js/frame.js:243`-`244`).
- `package.json` is `@apkaudio/time-smithchart` 2.0.0, private; `npm test` is `node --test test/*.test.mjs` (`package.json:6`-`7`). The test takes the scripts from the `<script src="./js/...">` tags of the page (`test/smith.test.mjs:27`).

## Audit coverage

Line-by-line audit. Read: `README.md`, `.gitignore`, `display.json`, `package.json`, `smith_chart_clock.html`, the eight files in `js/`, `test/smith.test.mjs`, `style.css`, `URGENT SMITH CHART.md` (design notes; it keeps no contract; two very long lines were cut). Not read: `vendor/` (copies).
