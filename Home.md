# Wardogs Flight Eng

A force-feedback synthesiser for the helicopters in the video game **Wardogs**, for a Moza AB9 base (plus collective and pedals) on Windows. It reads your own controls, synthesises a cyclic feel (spring, friction, damper, inertia, trim, rotor buzz, weapon recoil) and plays it on the base. **Nothing reads the game**: no process, memory, screen or network access, ever.

Repository: https://github.com/owzo/wardogs-flight-eng · Releases: https://github.com/owzo/wardogs-flight-eng/releases · Licence: MIT

> ⚠️ **Every release so far is a pre-release that has never been run on real hardware.** The author's AB9, collective and pedals are still in transit. Every force path has been verified only against simulated SDL and DirectInput layers. If you run it on your base before a hardware pass is reported, keep a hand on the stick and the shipped `force_ceiling`, follow the [Hardware tuning pass](Hardware-tuning-pass) in order, and treat every feel value as a placeholder. You are the first test pilot.

## Pages

- [Getting started](Getting-started): install, identify devices, fill the profile, calibrate, check, run, stop.
- [Feel modes and trim styles](Feel-modes-and-trim-styles): `force_trim` vs `unboosted`, `tap` vs `hold`, the stopping band, the airspeed estimate.
- [Force backends](Force-backends): SDL2 (default) and DirectInput 8 (`--backend dinput8`), when to use which, what is unverified.
- [Hardware tuning pass](Hardware-tuning-pass): the eight-step first session with the base in front of you, and what to report.
- [Design specs](Design-specs): index of the design documents and implementation plans, with what each decided.

## Status

Current release: **v0.3.0** (pre-release). The README's "Status" section is authoritative; this is the summary.

| Area | State |
|---|---|
| Engine, profiles, constants, runtime loop, CLI, dry-run plots | Complete and tested (606 tests, CI on Windows and Linux) |
| Feel modes (`force_trim`, `unboosted`), friction / damper / inertia, airspeed estimate | Complete and tested against simulated devices |
| SDL2 force backend (default) | Built; SDL joystick enumeration works in the packaged exe; **no force yet played on an AB9** |
| DirectInput 8 force backend (`--backend dinput8`) | Built; vJoy on the author's machine accepted enumerate, open, format, range, cooperative level, gain, acquire, poll and effect enumeration; **effect creation, update and start await the AB9** |
| `make-preset` (Moza Cockpit division A / B presets), `record` (capture your controls to a replayable scenario) | Complete and tested |
| Collective or yaw force feedback, a GUI, Linux or macOS, reading any game state | Not built; the last one is an anti-goal |

## Roadmap

Everything that can be finished without the hardware has been finished; there is no code backlog. What remains is gated on the base arriving.

1. **Hardware pass** (owner, first session with the base): the eight steps in [Hardware tuning pass](Hardware-tuning-pass). Its open questions are listed there, chiefly whether the base's DirectInput driver applies a sine's phase on every in-place update (spec ruling 8), and whether DirectInput axis and button numbering matches SDL's.
2. **After the pass:** flip the pre-release flags on v0.2.0 and v0.3.0, commit the tuned profiles, set the clamp-hold creep tolerance the README currently leaves as "must not creep".
3. **If a game-state feed ever exists:** the `estimator.kind` seam in each profile and the `FlightState` type in the engine are where it plugs in. Today the only kind is `input` (your own stick). Any such feed must come from the game publisher's sanctioned path; the project will not read the process.
4. **Not planned:** collective or yaw force feedback, a GUI, non-Windows force output.

## Release history

| Version | Date | What it added |
|---|---|---|
| v0.1.0 | 2026-10-24 | Engine, SDL backend, tap-lock trim spring, rotor buzz, weapon recoil, dry-run, calibrate, check-device, packaged exe |
| v0.2.0 | 2026-10-25 | Feel modes, friction / damper / inertia, unboosted Littlebird with friction clamp, airspeed estimate, capability gating, profile handoff |
| v0.3.0 | 2026-10-26 | DirectInput 8 backend, `trim_style: hold`, `rotor.min_amplitude`, `run --refresh-every-tick`, `make-preset`, `record`, CI and tag-built exe |

## Ground rules the project keeps

- Nothing reads the game process, memory, screen or network. The game's anti-cheat is a reason, but the rule would hold without it.
- No game asset contents, keys or mappings in the repository. Every number in a profile is owner taste or a doctrine shape; the references document says which.
- Never two springs: Moza Cockpit and Flight Eng must not both centre the stick. See `make-preset`.
- Every force goes through the same fail-closed path: per-command clamp (NaN → 0), finite-length persistent effects re-armed on a half-life, engine and loop watchdogs, release on every exit including Ctrl+C and device loss.
