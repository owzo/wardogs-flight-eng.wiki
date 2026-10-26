# Feel modes and trim styles

Each profile declares `feel.mode`. The shapes (breakout a fraction of the spring, roll lighter than pitch, a damped stick that does not ring) follow `docs/reference/real-cyclic-feel-references.md`, which summarises the FAA Helicopter Flying Handbook, ADS-33E-PRF and a NASA force-feel study. **Only ratios and shapes are taken from it, never a number.** Every value in `feel`, the buzz gains and the estimator is owner taste, listed in each profile's `taste` field, and is a placeholder until the hardware pass.

## The five effects

1. **Feel spring** on pitch and roll (roll is `spring_coefficient * roll_scale`), with a deadband. Its centre is the trim anchor in `force_trim` and the mechanical centre in `unboosted`.
2. **Friction, damper, inertia.** Friction (`feel.friction`) resists any motion with a constant force: it is the breakout. The damper resists speed, the inertia resists acceleration. Roll friction is scaled by `roll_scale`; damper and inertia are the same on both axes.
3. **Trim.** `trim_lock` and `trim_reset` move the spring centre (`force_trim`) or engage and release a friction clamp (`unboosted`), always slewed over `trim_slew_s` so the force never steps. Nothing else ever moves the spring centre.
4. **Rotor buzz.** A sine at the airframe's main-rotor frequency, scaled by collective, a little by cyclic deflection and by the airspeed estimate, with a spool-up at start. `rotor.min_amplitude` (default 0) is a floor for bases that cannot render a very weak sine.
5. **Weapon recoil.** While `fire` is held, after the wind-up, one pulse per round at the fire rate, stepping through the recoil pattern, plus shake. One pilot weapon per profile; the Havoc profile has none.

## `force_trim` (Lakota, Havoc)

Models a hydraulically boosted cyclic with a force-trim system. The spring pulls toward a trim anchor. `trim_lock` moves the anchor to where the stick is; `trim_reset` returns it to origin. Friction, damper and inertia are constant.

## `unboosted` (Littlebird)

Models a light helicopter whose stick is linked straight to the rotor. A weak spring pulls toward the mechanical centre against light friction, so a released stick eases back toward centre. `trim_lock` engages a **clamp**: over `trim_slew_s` the spring fades to 0 while friction rises to `feel.clamp_friction`, so the stick holds wherever you leave it and re-holds if you push it somewhere else. `trim_reset` releases the clamp the same way; the stick then returns toward centre. A lock while clamped, or a reset while free, does nothing.

A base that reports no friction primitive cannot hold the clamp, so `run` refuses the whole run (exit 1) when any loaded profile is `unboosted`, and names the remedy: set that profile's `feel.mode` to `force_trim`, or use a base with friction.

## Trim styles: `tap` and `hold`

`feel.trim_style` (optional, default `tap`) picks how the `trim_lock` button acts. The shipped profiles use `tap`.

| | `tap` | `hold` |
|---|---|---|
| `force_trim` | Each press moves the anchor to the stick. | While held the spring goes slack (fades to 0 over `trim_slew_s`; the anchor stays). On release the anchor is set where the stick is **at that instant**, like a real force-trim brake, and the spring stiffens back about it over `trim_slew_s`, so the stick is not pulled anywhere. |
| `unboosted` | Each press clamps; `trim_reset` releases. | The clamp is momentary: engaged while held, released when let go, each over `trim_slew_s`. `trim_reset` does nothing, since nothing stays latched. |

A `trim_lock` held through a profile switch is ignored until released once, so the incoming profile never starts slack or clamped.

## The stopping band

Friction has no centre: it resists motion everywhere. A released stick stops wherever the spring's pull has fallen to the friction level, which is anywhere within `friction / spring_coefficient` of travel from the spring's centre. The loader refuses a profile whose `feel.friction` exceeds `spring_coefficient / 4`, so the band is never wider than a quarter of the travel; the shipped profiles keep it to a fifth or less. That is why the Littlebird's free friction is small and the clamp supplies the hold. Raising `feel.damper` never narrows the band; it only stops overshoot.

## Rules the loader enforces

- `feel.mode` is `force_trim` or `unboosted`.
- `feel.clamp_friction` is required in `unboosted`, rejected in `force_trim`, and must be at least `feel.friction`. It is exempt from the quarter rule because a fully clamped stick has no spring.
- `friction`, `clamp_friction`, `damper`, `inertia` and the other gains must each be at or below `safety.force_ceiling`.
- The 0.2.0 fields are required with no defaults; the 0.3.0 fields (`trim_style`, `rotor.min_amplitude`) default to the 0.2.0 behaviour.

## The airspeed estimate

Real light-helicopter sticks carry more rotor in the hand at speed, so the buzz grows by `1 + rotor.airspeed_factor * airspeed`. The Littlebird ships a large factor, the boosted Lakota and Havoc a small one. The profile's `estimator` block says where the estimate comes from:

```json
"estimator": {"kind": "input", "forward_threshold": 0.15, "tau_s": 4.0}
```

Today the only kind is `input`: sustained forward stick beyond `forward_threshold` sets a target between 0 and 1, and the estimate follows it with time constant `tau_s`. **The `kind` field is the seam where a future game-state feed would plug in on day one**; the engine consumes a `FlightState`, and the estimator is just the first thing that produces one. Nothing reads the game today, and no future kind will read the process.

## When the base lacks a condition

At start, `run` asks the base which of friction, damper and inertia it supports. A missing damper or inertia (or, in a `force_trim` profile, a missing friction) is dropped and logged once as a WARNING. Springs and rotor buzz are never gated. `check-device` shows the same support up front.
