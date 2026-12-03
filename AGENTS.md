# AGENTS.md

Working notes for AI agents on DashMax. `DASHMAX.md` is the full
project history and status; this file is what you need to work
safely.

## Working with the owner

- **Ask before writing code.** Propose the change, wait for a go-ahead,
  then build it. A question or "push back if you disagree" is not
  approval. Docs the owner asks for are fine to write.
- Explain in plain terms. The owner tests on a Mac (Garmin SDK and
  simulator) and a physical Edge 840; agents usually cannot compile
  Monkey C, so say clearly what is uncompiled or untested.
- Give exact commands to run, and say what output to expect.
- Do not substitute guesses for physiological data (see Zones).

## What DashMax is

A full-page Connect IQ **data field** for the Garmin Edge 840, plus a
web designer. The rider builds a screen in the browser; the field
downloads the design as JSON over HTTPS (via the paired phone) and
draws it natively. No rebuild is needed to change a design.

## Layout

| Path | What |
| --- | --- |
| `garmin/source/` | Monkey C field. `DashMaxField.mc` draws; `DesignSync.mc` validates and fetches designs; `GarminZones.mc`, `ZoneColors.mc` zones; `ActivityRide.mc` reads activity data; `DashMath.mc` formatting |
| `garmin/test/` | Native `(:test)` functions (sixteen expected) |
| `shared/design.mjs` | Design format: metrics, presets, validation, layout maths, upgrades. Used by web and server |
| `server/design-server.mjs` | Node API + static designer. Designs in ignored `.dashmax-designs/` |
| `src/Designer.tsx` | Web row-builder designer and preview |
| `src/main.tsx` | Original browser dashboard concept |
| `scripts/garmin.mjs` | SDK launcher: build, simulator, tests |

The design format is defined twice: `shared/design.mjs` and natively
in `DesignSync.mc`. **Change both together**, and keep the layout
maths identical (tests on both sides check the same boxes).

## Commands

    npm test                      # web, server, shared, scripts
    npm run build                 # type-check and build the web app
    npm run designer              # designer + API on localhost:4175
    npm run garmin:test           # native tests (owner's Mac)
    npm run garmin:sim            # original mock dashboard
    npm run garmin:colors         # colour test screen build
    npm run garmin:design -- --server=https://URL --design=ID [--fit] [--cadence-divisor=2]

- `--fit` means real activity data (FIT playback or real sensors).
  Use it for any build that goes on the Edge.
- `--cadence-divisor=2` is **simulator FIT playback only** (it doubles
  cadence). Never on an Edge build: it halves real cadence.
- The server URL is baked into the build. A Cloudflare Quick Tunnel
  URL changes on every restart, which silently breaks device sync
  until the build is redone and recopied to `GARMIN/APPS`.

## Design format (version 2)

- One to six rows; size 1, 2 or 3 (small, medium, large); one or two
  cells per row. The shortest row must be at least 40 px.
- Cell keys: `metric`, optional `zone`, `stats`, `graph` (booleans).
- Design keys: `rows`, `background`, `foreground`, optional
  `powerZones` (six watt limits), optional `align: "center"`,
  `revision`, `savedAt`.
- Metrics: power, wkg, avgPower, heartRate, avgHeartRate, cadence,
  speed, avgSpeed, distance, elapsed, clock, grade, ascent, heading.
- Size thresholds: avg/max column in full cells from 70 px; avg/max in
  split cells from 80 px; graph layout from 75 px; graph with avg/max
  from 110 px.
- The server upgrades stored designs on load (v1 to v2; drops the
  removed stand-alone `graph` metric). A device build that does not
  know a metric rejects the design and keeps its cached one.

## Device constraints learned the hard way

- **Stack is small.** Two overflows so far. Stack use grows with call
  depth, argument count, and the number of locals each running
  function declares. Keep drawing functions short, pass shared state
  through fields (`_boxLeft`, `_data`, `_stats`, draw-mode fields),
  compute values before the call that uses them, and avoid helper
  calls inside `fit()`.
- Crash details from a sideloaded build: `GARMIN/APPS/LOGS/CIQ_LOG.YML`.
  The app's own log file (`DashMax-design.TXT`) stayed empty on the
  Edge; use server-side logging instead.
- Monkey C quirks: no `Math.abs`; no float modulo; compare decoded
  strings with `.equals()`; `Test.assertEqual(x, null)` crashes (use
  `Test.assert(x == null)`); Float and Number literals never compare
  equal; web-request callbacks need the SDK's exact type union.
- Data fields cannot read the temperature sensor (documented crash) or
  grade. Grade is computed from altitude over distance in about the
  last eight seconds. Temperature was deliberately skipped.

## Sync behaviour

- Cached design shows at once; fetch on start; every 10 s before a
  ride; every 5 s for three minutes after a change.
- Nothing syncs once the activity timer has started (paused counts),
  and late responses are dropped. A design must never change mid-ride.
- Requests carry `schema`, `have` (shown revision) and `pz` (power
  zone diagnostics). Server logs `Design fetched`, `Device showing ...
  N s after save`, and `Device power zones:`.

## Zones

- Power zone source order: Garmin's zones, then Garmin's FTP with
  fixed percentages (55.5, 73.6, 90.7, 104.0, 122.0, 150.7 % for the
  tops of zones 1-6), then the designer's `powerZones`.
- On the Edge 840, `getPowerZones()` returns null (Garmin's error
  case) although zones are set; `getFunctionalThresholdPower()` works.
- HR zones come from `getHeartRateZones2`. Exact upper bounds stay in
  the lower zone.
- Grade colour uses ClimbPro bands (1-3 green, 6 yellow, 9 orange,
  12 red, steeper dark red); under 1 % is uncoloured.
- Never substitute generic thresholds without the owner agreeing.

## Open issues

- Zone colours are too dark on the Edge screen (Garmin's on-device
  colours are lighter). Owner is choosing replacements with the
  colour test screen; do not change colours until they send codes.
- A one-off glitch: part of an old power digit appeared over the new
  number. Cause unknown; code clears the screen every redraw. Gather
  evidence before changing anything.
- Label and avg/max size increase is new and unverified on device.
- Needed before wider release: stable hosted backend, accounts and
  design ownership, more devices, store review, and renaming the
  "Wahoo style" preset.
