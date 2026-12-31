# Local fork notes — waterfurnace_aurora 1.7.3

Fork of [ccutrer/waterfurnace_aurora](https://github.com/ccutrer/waterfurnace_aurora),
based on tag **v1.7.0** (commit a5587ee — exactly what ran in production on
workhorse). Branch `local-1.7.1` = patches A–F, version **1.7.1** (unit 2,
deployed 2026-12-11). Branch `local-1.7.2` = refrigerant pressures
(1115/1116), version **1.7.2** (both units, 2026-12-30). Branch
`local-1.7.3` = the full ABC refrigeration set, version **1.7.3**. The
version is bumped every release so the patched bridge is identifiable via HA
discovery `origin.sw_version` and `$homie` metadata.

Nothing here is posted upstream; this is an internal experiment to see how
well targeted fixes work before deciding whether to contribute anything.

## Why: the failure modes

Both units (ABC fw 4.03, FTDI USB serial) suffered repeated incidents where
the bridge's published MQTT tree silently degraded or the bridge stopped
responding, requiring container restarts. Full incident analysis lives in
the home-ops repo: `ops/WF_BRIDGE_ANALYSIS.md`. Root causes, mapped to
patches:

### Patch A — serial resync after repeated Modbus timeouts

**Symptom:** bridge logs `Timeout refreshing ABC; retrying...` forever;
`$state` stays `lost`; only a restart helps.

**Cause:** rmodbus's RTU client reads exact byte counts with no resync and
never flushes the kernel's tty input buffer (`clean_input_buff` falls back
to `File#flush`, which is output-only). One truncated/bad-CRC frame leaves
`read_pdu` in an infinite `sleep(0.1)` loop that only `Timeout.timeout`
(2 × 15 s + 5 s ≈ 35 s per failed query) can break. Every subsequent read
times out forever because the stale bytes are still in the buffer.

**Fix:** `ABCClient#reopen_modbus_slave` closes the old fd and opens a fresh
one (closing the last owner of a tty discards its input buffer — the bridge
is the sole port owner). The join loop counts consecutive `ModBusTimeout`s
and reopens at 3 (`REOPEN_AFTER_CONSECUTIVE_TIMEOUTS`), resetting on success.
Reopen failures (e.g. adapter gone) are logged and retried every cycle; the
external watchdog escalates to a physical check. `ReadWriteProxy` has no
caching, so all reads are automatically live against the new fd; the startup
logger is carried over to the fresh slave.

### Patch B — config-register validation + gate-suppression warnings

**Symptom:** tree missing entities (outdoor temp, zone controls, humidistat)
with no log explaining why.

**Cause:** the capability predicates (`thermostat?`, `axb?`, `iz2?`, `awl?`,
…) are generated with `class_eval` and **memoize their first Modbus read
forever** (the `instance_variable_defined?` trap). A garbage response at init
time permanently misreports capabilities, and `publish_basic_attributes`
runs exactly once — the tree is built from whatever the first read said.

**Fix:** `ABCClient#stable_init_read` reads the init block, the seven config
register pairs (800/801, 806/807, 812/813, 815/816, 818/819, 824/825,
827/828), and the fault registers until **two consecutive passes agree**
(max 4 passes, 0.5 s apart; warns and proceeds with the last read if the
bus never stabilizes). `prime_config_predicates` then seeds the memoized
ivars with the validated values, so the predicates never re-read the bus.
Additionally, every gate suppression in `publish_basic_attributes`
(entering-air, outdoor, air-coil, humidistat relative-humidity, zone
controls) and the humidistat node suppression in `ABCClient#initialize` now
logs a warning stating which condition failed.

### Patch C — init retry with backoff

**Symptom:** bridge dies at boot when the serial adapter or control board
isn't ready yet (USB re-enumeration, board boot); recovery depends entirely
on container restarts.

**Fix:** `Aurora::ABCClient.new` is retried 5 times with 2/4/6/8 s backoff
before the process gives up (same terminal behavior as stock, just slower
and self-healing). Reported via `warn` because the logger is normally
wired from the client itself.

### Patch D — fault-history read stability at init

**Symptom:** phantom fault entities (E-props for unallocated fault slots)
in the MQTT tree; real units show exactly 22 allocated slots in regs
601..699 (all zero), garbage reads show ~66.

**Cause:** same one-shot tree build as patch B — and mqtt-homie has **no
runtime property removal**, so phantom entities can't be cleaned up without
a restart.

**Fix:** `MQTTBridge#initialize` requires two consecutive identical
`@abc.faults` reads (max 3 attempts, warns) before `publish_basic_attributes`
builds the tree. Fault counters are monotonic, so a clean bus returns
identical values; garbage does not.

### Patch E — nil fault-count guard in the join loop

**Symptom (found in E2E testing):** a short or garbage Modbus response
yields `nil` entries in `@abc.faults` (the address/value zip pads with
nil); stock code hits `fault_count.zero?` on nil → NoMethodError →
`got garbage` → the bridge exits.

**Fix:** warn and skip nil entries instead of crashing. Consistent with
the existing "no property for it" garbage handling.

### Patch F — force `$stdout`/`$stderr` sync

**Symptom (found in E2E testing):** docker pipes give ruby a
block-buffered `$stdout` (`sync=false`), and Logger relies on IO sync —
log lines sit in the process buffer until it fills or the process exits.
The stock production container (up 23 h, quiet) had written **nothing**
to `docker logs` the whole time; timeout warnings only surfaced after a
crash flushed the buffer. Incident warnings would be invisible exactly
when someone is watching.

**Fix:** `$stdout.sync = true; $stderr.sync = true` at the top of the
exe. The bridge logs minimally at `:info`, so per-line writes are
negligible. (Note: the 309 MB / 1.9 M-line stock log file on workhorse
is from earlier runs; consider docker log rotation separately.)

## 1.7.2 — refrigerant pressures (2026-12-30)

**Finding that started it:** a tech's AID tool showed live refrigerant
pressures, but the bridge published none — and the 2026-12-11 analysis had
concluded the units have no pressure sensors at all
(`homeassistant/ops/WF_BRIDGE_ANALYSIS.md`). That conclusion was wrong: it
probed only registers 3322/3323, the *VS-drive* pressure block, which always
reads 0.0 on these `ABCSTD` two-stage units (no VS drive). A read-only
`$modbus` probe on 2026-12-30 found the ABC's own pressure registers live on
both units:

- **1115 Discharge Pressure / 1116 Suction Pressure** (psig × 10). Unit 1
  running in heating: 283.2 / 101.1 psi; unit 2 idle: 156.1 / 154.6 psi
  (equalized static, head ≈ suction — what real transducers read when off).
  Unit 1's values are internally consistent with the rest of the refrigeration
  block: 101.1 psig → R-410A saturation ≈ 37.5 °F = reg 1124; superheat
  47.3 − 37.5 ≈ 9.6 °F = reg 1125. This is almost certainly what the AID tool
  displays (the AID-capture register list in `doc/registers.md` includes
  1113/1115/1116/1124/1125).
- 901 Suction Pressure mirrors 1116 (AWL block); 903/908/1124/1125 also live.
- **Not usable** (learned the hard way): 1119 "Loop Pressure" reads 5553.7 psi
  on both units (gem docs: valid only < 1000 psi — no loop-pressure sensor
  fitted); 201/203 are NAK'd ("illegal data address") by FW 4.03; 909 has no
  decoder registered (prints raw garbage).

**Why the gem missed them:** the decoders (names, ÷10, `%0.1f psi`) were always
in `registers.rb` — but the bridge only *reads* pressures in
`Compressor::VSDrive` (3322/3323). `GenericCompressor#registers_to_read`, the
path these units take, contained no pressure registers at all.

**Change (small, additive):**

- `compressor.rb`: `GenericCompressor` reads `1115..1116` under the existing
  `refrigeration_monitoring?` gate (register 412 — "Energy Monitor" kit,
  fitted on both units) and exposes `discharge_pressure`/`suction_pressure`.
  `VSDrive#refresh` calls `super` first, then overwrites both from its drive
  registers (3322/3323), so VS-drive units are behaviorally unchanged.
- `exe/aurora_mqtt_bridge`: the compressor node publishes
  `discharge-pressure`/`suction-pressure` (psi, HA `device_class: pressure`,
  diagnostic) when `refrigeration_monitoring?` and the compressor is *not* a
  VSDrive (VSDrive units already publish the same ids from 3322/3323 — the
  guard prevents duplicate property ids). Gate-suppression warning follows
  patch B's pattern for non-VS units without the kit.
- Version → 1.7.2.

Register-read safety: the refresh "A"-function query gains one more
(addr,len) pair in the same transaction as the already-proven 1109/1134/
1154..1157 pairs from the same 1090..1165 block; the probe confirmed both
units answer 1115/1116. Register 412 is inside the patch-B stability-verified
init block, so a garbage read can't silently suppress the new properties.

**Deploy record (2026-12-30):** unit 2 ~22:13 EST, unit 1 ~22:22 EST (unit 1
went stock 1.7.0 → 1.7.2 directly). Both verified: gem 1.7.2 in container,
`$state ready`, clean logs, watchdog silent through both restarts. HA
entities — unit 2: `sensor.basement_waterfurnace_compressor_{discharge,suction}_pressure`;
unit 1: same with `_2` suffix (HA 2026.12 area-prefixes newly-created
entity_ids; registration order inverted the usual suffix convention — see
WF_BRIDGE_ANALYSIS.md §2026-12-30). Binding proven on running unit 1
(heating: 284.6 / 101.1 psi). Orphan detector after deploy: 132 configs,
0 orphans. Rollback: unit 2 `sudo cp Dockerfile.1.7.1 Dockerfile`, unit 1
`sudo cp Dockerfile.orig Dockerfile`, rebuild.

## 1.7.3 — full ABC refrigeration set (2026-12-30)

**Ask:** "get all the other data that the AID tool displays." Probe-first,
same discipline as 1.7.2 — read-only `$modbus` queries on both units, add
only what's live and internally consistent.

**Added** (all under the `refrigeration_monitoring?` gate, non-VSDrive only,
in `GenericCompressor`):

| Reg | Meaning | Probe evidence (unit 1 heating / unit 2 idle) |
|---|---|---|
| 1113 | Suction Temperature °F | 71.2 / 71.5 |
| 1124 | Saturated Evaporator Temperature °F | 58.4 / 60.5 |
| 1125 | Superheat °F | 12.8 / 11.0 — **== 1113 − 1124 exactly** both units |
| 1135/1136 | Subcooling (heating/cooling) °F | 13.8 / 10.1 — ≈ 1109 − 1134; published mode-selected via the `:rv` output bit (same selection VSDrive#refresh makes) |
| 908 | EEV Open % (900 block) | 50 / 50 |

Property ids reuse the VSDrive names where semantics match
(`suction-temperature`, `superheat-temperature`, `subcool-temperature`,
`eev-open-percentage`) so HA entity naming is consistent across unit types;
1124 gets its own accurate id (`saturated-evaporator-temperature`).
`VSDrive#refresh` calls `super` then overwrites every shared name from its
drive registers — VS-drive units behaviorally unchanged. The duplicate
1135..1136 pair for VSDrive units (super + its own list) follows the
existing duplicate-19 pattern in the refresh "A" query — zip last-wins,
identical values, harmless.

**Probed and deliberately NOT published** (so nobody re-litigates them):

- 903 SuperHeat Temperature — near-duplicate of 1125 (10.2 vs 9.6 / 13.6 vs
  13.8); skipped to avoid two superheat sensors.
- 909 SubCooling (Cooling) — no decoder registered in the gem; prints raw
  garbage (65494 once, 0 another time).
- 1119 Loop Pressure — 5553.7 psi on both units (docs: valid < 1000 psi; no
  loop-pressure sensor fitted).
- 201/203 Discharge/Suction Pressure (legacy block) — NAK'd ("illegal data
  address") by FW 4.03.
- 280 EEV2 Ctl — NAK'd by FW 4.03 (this was the register that poisoned a
  combined batch query; single-register probes isolate it).
- 501/502 "Set Point"/"Ambient Temperature" — respond (70.0/70.0, 70.0/69.2
  °F) but duplicate 745–747 (already published via zone) with unclear
  semantics per the gem's own register comments.
- 1126 Vapour Injector Open % — constant 50% on both units, identical to the
  EEV reading; almost certainly a mirror/default, not an independent sensor.
- 1105–1108 Amps (blower 0.3/0.7 A live; aux + compressor 0.0 A) — left out
  of this release: compressor amps couldn't be verified (units cycled off;
  not going to run the HVAC to check), and they'd touch three component
  classes. Watts are already published for everything. Candidate for a
  follow-up release if wanted.

**Deploy record (2026-12-30):** unit 2 22:44 EST, unit 1 22:47 EST (unit 2
canary first, fully verified before unit 1). Both verified: gem 1.7.3 in
container, `$state ready`, zero warnings, watchdog silent, restarts=0. HA
created 14 entities (7 per unit) — unit 2 unsuffixed, unit 1 `_2` (same
inverted registration order as the 1.7.2 pressures):
`sensor.basement_waterfurnace_compressor_{discharge_pressure,suction_pressure,suction_temperature,saturated_evaporator_temperature,superheat,subcooling,eev_open_percentage}`.
Binding math exact on both at verify time (superheat == suction temp − sat
evap to 0.1 °F: unit 1 78.1−57.0=21.1, unit 2 71.0−60.5=10.5). Note: the
`entity_category: :diagnostic` in the bridge hass hash does not reach HA
(dropped in the gem's discovery layer) — entities are plain sensors;
cosmetic only. Dashboard: per-unit "Refrigerant pressures" sections renamed
"Refrigeration", 7 tiles each (hvac.yaml). Orphan detector after deploy:
**142 configs** (132 + 10 new), 0 orphans — Sunday 05:00/05:10 re-verify
must show exactly 142. Rollback: `sudo cp Dockerfile.1.7.2 Dockerfile` in
either unit dir + rebuild (unit 1 also keeps `Dockerfile.orig` = stock).

## Deliberately not done

- **Runtime dynamic property creation** — mqtt-homie has no property-removal
  support; init-time stability checks (B, D) plus the watchdog cover every
  observed failure.
- **Upstream issue / PR** — not posted, per decision on 2026-12-11. The
  draft lives in the home-ops repo (`ops/ISSUE-waterfurnace_aurora.md`).

## Known limitations

- `--web-aid-tool` mode caches `abc.modbus_slave` at startup; after a patch-A
  reopen the web tool would hold the closed slave. Not used in production
  (the docker CMD runs the plain bridge).
- If the bus is dead for the entire init window, patch D proceeds with an
  empty fault list after warning: the tree gets no `e*` properties and the
  join loop logs `Got N faults at index i; no property for it` until restart.
  Same tradeoff as stock (which would build a garbage tree instead), but
  noted.

## Build & deploy

Built with docker `ruby:3.3` (production image ruby):

```sh
docker run --rm -v "$PWD":/src -w /src ruby:3.3 \
  sh -c 'gem build waterfurnace_aurora.gemspec'
```

Deploy (per unit, unit 2 first): copy the `.gem` into
`/data/docker-data/waterfurnace_aurora_N/` on workhorse, change the
Dockerfile's `gem install waterfurnace_aurora` to
`COPY waterfurnace_aurora-1.7.2.gem .` + `gem install ./waterfurnace_aurora-1.7.2.gem`
(keep the previous Dockerfile for rollback: unit 2 `Dockerfile.1.7.1`, unit 1
`Dockerfile.orig` = stock 1.7.0), then
`docker compose build --no-cache && docker compose up -d`. Verify:
`gem list` dep parity with the other unit's running container (rmodbus
2.1.3, homie-mqtt ≥1.8.2, mqtt-homie-homeassistant 1.2.2, ccutrer-serialport
1.2.0, mqtt-ccutrer 1.1.2), `$state ready`, full tree, discovery configs =
expected set (+2 pressure sensors per unit since 1.7.2),
`origin.sw_version` = 1.7.2.

**Rollback:** `docker compose build --no-cache` with the saved
`Dockerfile.orig` and `up -d` — stock 1.7.0 image, watchdog continues to
guard the bridge either way.

## E2E test record (2026-12-11/12, workhorse)

Full-stack test on workhorse: isolated `wf-e2e` docker network, dedicated
`eclipse-mosquitto` broker (production `mqtt5` untouched), ruby:3.3 image
with deps pinned to the exact production set, a standalone RTU-over-TCP
unit simulator (`mock_server.rb`) prepopulated with 192 real registers
captured from unit 2 via the bridge's `$modbus/getregs` interface, and the
patched bridge against it.

**Startup equivalence:** `$state ready`, zero warnings, and all **64 HA
discovery configs byte-identical to production unit 2** (modulo
`sw_version` 1.7.0→1.7.1). Init sequence observed on the wire: 2 agreeing
stability passes (block + config pairs + faults), 2 agreeing fault reads
before tree build, then 5 s cycles.

**Timeout injection (patch A):** blackhole flag makes the mock drain
requests but swallow responses (a faithful "unit stops responding" model —
a SIGSTOP'd process instead lets requests pile up and, on resume, answers
stale requests, shifting the response stream; an artifact the real unit
cannot produce). Observed: timeout warnings at ~35 s intervals with
consecutive counters 1→2→3, then `modbus slave reopened after repeated
timeouts` and a fresh connection; counter reset; retries continued while
the "unit" stayed dead; on recovery the bridge returned to `ready` with
**no restart, no crash, discovery tree intact**.

**Lesson recorded:** the first injection attempt (SIGSTOP) exposed stock
behavior — garbage/short fault reads crash the join loop on nil
(`fault_count.zero?`) → patch E. The stream-shift itself was a test
artifact, but the nil crash was real stock code.

**Patch F validation:** warnings appeared in `docker logs` within seconds
of occurring (previously: never until process exit).
