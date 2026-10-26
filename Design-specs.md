# Design specs

Every feature was designed before it was built: a design document (intent, goals, non-goals, anti-goals, constraints, decided architecture, builder-check rulings, what is left to the builder, acceptance) and an implementation plan broken into reviewed tasks. All of them live in the repository under `docs/superpowers/`. When the README and a spec disagree, the README describes the shipped behaviour and the spec records why; both are kept current.

| Date | Spec | Plan | What it decided | Shipped in |
|---|---|---|---|---|
| 2026-10-22 | [wardogs-flight-eng-design](https://github.com/owzo/wardogs-flight-eng/blob/main/docs/superpowers/specs/2026-10-22-wardogs-flight-eng-design.md) | [plan](https://github.com/owzo/wardogs-flight-eng/blob/main/docs/superpowers/plans/2026-10-22-wardogs-flight-eng.md) | The program's shape: input-only synthesis (nothing reads the game), the profile format, the engine as pure functions over a tick, the SDL2 backend, the fail-closed force path (clamp, watchdogs, finite persistent effects, release on every exit), tap-lock trim, rotor buzz, weapon recoil, dry-run with plots, the packaged exe | v0.1.0 |
| 2026-10-24 | [feel-conditions-design](https://github.com/owzo/wardogs-flight-eng/blob/main/docs/superpowers/specs/2026-10-24-feel-conditions-design.md) | [plan](https://github.com/owzo/wardogs-flight-eng/blob/main/docs/superpowers/plans/2026-10-24-feel-conditions.md) | Friction, damper and inertia as condition effects; `feel.mode` `force_trim` vs `unboosted`; the Littlebird's friction clamp as trim (clamped holds, released returns to centre); the `FlightState` seam and input-only airspeed estimator with a `kind` hook for a future feed; capability gating; profile handoff; the `friction <= spring / 4` rule and the stopping band | v0.2.0 |
| 2026-10-25 | [pre-hardware-backlog-design](https://github.com/owzo/wardogs-flight-eng/blob/main/docs/superpowers/specs/2026-10-25-pre-hardware-backlog-design.md) | [plan](https://github.com/owzo/wardogs-flight-eng/blob/main/docs/superpowers/plans/2026-10-25-pre-hardware-backlog.md) | Everything finishable without the base: `trim_style: hold` with snap-on-release, `rotor.min_amplitude`, `run --refresh-every-tick`, CI on both OSes and a tag-built exe, `make-preset` for Moza Cockpit divisions A and B, `record` with hysteresis and a partial file on loss | v0.3.0 |
| 2026-10-25 | [dinput8-backend-design](https://github.com/owzo/wardogs-flight-eng/blob/main/docs/superpowers/specs/2026-10-25-dinput8-backend-design.md) | [plan](https://github.com/owzo/wardogs-flight-eng/blob/main/docs/superpowers/plans/2026-10-25-dinput8-backend.md) | A DirectInput 8 fallback that reads and drives the base through one device object, with a seam (`DirectInputApi`) and a fake for the suite; held effects updated in place; eight builder-check rulings, including ruling 8 on the sine clock, which only the hardware can confirm | v0.3.0 |

## Reference documents

- [real-cyclic-feel-references](https://github.com/owzo/wardogs-flight-eng/blob/main/docs/reference/real-cyclic-feel-references.md): FAA Helicopter Flying Handbook (force trim), ADS-33E-PRF §3.6 (control feel tables), NASA damping findings. **Ratios and shapes only; no number is copied into a profile.**
- [community-ffb-references](https://github.com/owzo/wardogs-flight-eng/blob/main/docs/reference/community-ffb-references.md): Moza Cockpit presets and the two valid divisions of labour between Cockpit and Flight Eng.

## How the specs were built

Each spec went through a builder check (a fresh reader asked what a builder would need answered) before approval, and each plan was executed task by task with a fresh implementer and a fresh reviewer per task, a final whole-branch review, and one fix wave. Rulings made along the way are recorded in the spec's "Builder-check rulings" section. Procedure or convention numbers live in code constants with the spec cited; no weapon or game value is ever inferred.

## Anti-goals that bind every future spec

- Nothing reads the game process, memory, screen or network.
- No game asset contents, keys or mappings in the repository.
- Never two springs.
- No force outside the fail-closed path.
- The model could yield sight data or other game-advantaging output; it deliberately does not.
