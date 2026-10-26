# Getting started

The README's "Install" and "First run" sections hold the full detail; this page is the short path. Commands are written `wardogs-flight-eng`; with the exe type `wardogs-flight-eng.exe`, and in a checkout prefix `uv run`.

## 1. Install

**Exe:** download `wardogs-flight-eng.exe` from the latest release and verify it against the attached `SHA256SUMS`. Put it in a folder of your own. Also download the repository ZIP: the shipped profiles live in `src/wardogs_flight_eng/profiles/` and the scenarios in `tests/scenarios/`, and the exe cannot edit the copies it carries inside itself.

**Checkout:** install [uv](https://docs.astral.sh/uv/), then

```
git clone https://github.com/owzo/wardogs-flight-eng.git
cd wardogs-flight-eng
uv sync
uv run wardogs-flight-eng --help
```

## 2. Settle the Moza Cockpit question first

Moza Cockpit and Flight Eng must never both drive the spring. Pick a division of labour before the first run:

- **A** (recommended to start): Flight Eng owns spring, friction, damper, inertia and trim. Cockpit's spring and hardware balancing are 0 / off and its conditions low.
- **B**: Cockpit owns the spring and hardware trim. The Flight Eng profile sets `feel.spring_coefficient` to 0 (which forces `feel.friction` to 0) and supplies damper, inertia, buzz and recoil. Only valid for a `force_trim` profile.

`make-preset` writes the Cockpit side from your own Cockpit export, changing only the named keys:

```
wardogs-flight-eng make-preset --profile my-bird.json --template my-export.preset --division A --out my-bird-A.preset
```

## 3. Identify your devices

```
wardogs-flight-eng list-devices --live
```

Note each device's `guid`, which axis number moves for each control (and its direction), and each grip button's number. Numbers start at 0. The base is the device with `haptic` = `yes`.

## 4. Copy and fill a profile

Copy the shipped profile for your airframe (`littlebird-miniguns`, `littlebird-rockets`, `lakota`, `havoc`) out of `src/wardogs_flight_eng/profiles/` and fill its `device_map`: the base's `guid`, the pitch and roll axes, the collective and pedal devices and axes, and the buttons (`trim_lock`, `trim_reset`, `fire`, `all_off`, `profile_cycle`). Leave the `feel`, `rotor` and `safety` values alone until the [Hardware tuning pass](Hardware-tuning-pass).

## 5. Calibrate

```
wardogs-flight-eng calibrate --profile my-bird.json
```

Three prompts: collective fully down, collective fully up, pedals centred. Only `device_map.calibration` is rewritten, atomically.

## 6. Check the base

```
wardogs-flight-eng check-device
```

Asks the base to create (never play) a spring, a moving spring centre, a sine, a constant force, and friction, damper and inertia conditions. `PASS`, `WARN: not accepted: ...` (only conditions refused; `unboosted` profiles need friction) or `FAIL`. Under DirectInput see [Force backends](Force-backends).

## 7. Run

```
wardogs-flight-eng run --profile my-bird.json
```

Options: `--rate HZ` (default 200), `--log forces.jsonl`, `--backend dinput8`, `--verbose` (after the subcommand). Several `--profile` flags let `profile_cycle` switch airframes in flight; they must share an identical `device_map`.

**Stopping:** Ctrl+C once. The loop finishes its tick, zeroes every force, releases the base and prints `stopped: ...`. Further presses within 3 seconds are ignored so they cannot cut the release short. If the final line says the base did not confirm its release, power-cycle it.

**Exit codes:** `0` stopped normally; `1` usage, profile, scenario or configuration error (the message names the file and field); `2` a device was missing or lost, or the release was not confirmed.

Logs: `%LOCALAPPDATA%\WardogsFlightEng\logs\wardogs-flight-eng.log` and stderr.

## Try it without hardware

```
wardogs-flight-eng dry-run --profile src/wardogs_flight_eng/profiles/littlebird-miniguns.json --scenario tests/scenarios/takeoff-trim-fire.json
```

Needs no devices. Writes `forces.jsonl` (every command) and `forces.html` (a scriptless plot of spring centre, rotor sine, recoil, shake and the gain rows) to `%LOCALAPPDATA%\WardogsFlightEng\dry-runs\<timestamp>\` or `--out DIR`. A second scenario, `littlebird-clamp-cruise.json`, shows the clamp and the airspeed texture.

To replay a flight of your own, `record` it first. It plays no force and never opens the haptic side of the base:

```
wardogs-flight-eng record --profile my-bird.json --out my-flight.json --duration 60
wardogs-flight-eng dry-run --profile my-bird.json --scenario my-flight.json
```

## Profiles from older versions

Profiles from 0.2.0 load unchanged in 0.3.0. Profiles copied from 0.1.0 must be re-copied: the 0.2.0 fields are required and the loader's error lists the missing ones.
