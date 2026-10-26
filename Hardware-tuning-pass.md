# Hardware tuning pass

The first session with the base, collective and pedals in front of you. It is not a code task. The README's "Hardware tuning pass" is the authoritative version; this page adds what to look for and what to report.

**Before anything:** stick released, hand near it, shipped `safety.force_ceiling` left alone, Moza Cockpit on the plain DirectInput preset of your chosen division (see [Getting started](Getting-started), step 2). Never two springs.

## The eight steps

1. **Seed the feel from presets.** Open Moza Cockpit's built-in Hind / UH-1H preset and the community AH-6J and R66 presets (Moza Discord, `flying-settings-sharing`; `docs/reference/community-ffb-references.md`). Note their spring, damper, friction and inertia percentages and seed `feel.*` and `rotor.base_amplitude` from them. These are starting points, not answers.
2. **Map and calibrate.** `list-devices --live`, record each guid, axis and button, fill `device_map` in each profile, then `calibrate --profile <your littlebird-miniguns copy>`.
3. **Check and measure.** `check-device`, then the measured SDL conformance test:

   ```
   WFE_HARDWARE=1 uv run pytest tests/test_sdl_hardware.py
   ```

   with `WFE_PITCH_AXIS`, `WFE_ROLL_AXIS`, `WFE_PITCH_INVERT`, `WFE_ROLL_INVERT` set to your bindings.

   - If `spring_center_moves` is `no` or the test fails, try DirectInput: `check-device --backend dinput8 --guid <guid>`, then

     ```
     WFE_HARDWARE=1 WFE_BACKEND=dinput8 uv run pytest tests/test_dinput_hardware.py -v --log-cli-level=INFO
     ```

     with the same bindings plus `WFE_SDL_GUID=<guid>`; `WFE_UNPLUG=1` adds an interactive unplug check. Read the two logged `measured ... Hz (expected ... Hz)` lines. **The magnitude ramp is the decisive check:** a 5 Hz sine that reads about 10 Hz means the driver applies the phase on every send (spec ruling 8) and the sine clock must change. Report it in an issue with the log. The 3 to 6 Hz sweep is only a sanity check at the 15 % tolerance.
   - If the SDL test passes, A/B the persistent-effect refresh: run it once as above and once with `WFE_REFRESH_EVERY_TICK=1`, and compare the spring hold and the logged sine range. The buzz should be smooth in both. If only the per-tick mode feels right, report it.
4. **Fly each profile** and adjust only the `taste` values. While `run` is active the base is held exclusively for force feedback; the game still reads the stick.
5. **Unplug the base mid-run.** Expect `stopped: device_lost`, exit code 2 and no residual force when it is plugged back in. If it still pushes, power-cycle it and open an issue.
6. **Clamp hold** (`unboosted` profiles). Fly off centre, tap `trim_lock`, let go. Over 10 s the stick must not creep (ADS-33E-PRF §3.6.6: no objectionable slippage of the trim position). If it creeps, raise `feel.clamp_friction`, keeping it at or below `safety.force_ceiling`.
7. **Release settle.** Tap `trim_reset`, let go. The stick must come back to within the stopping band (`friction / spring_coefficient` of travel) and stop without overshoot. Stops short: lower `feel.friction` or raise `feel.spring_coefficient`. Overshoots or oscillates: raise `feel.damper`.
8. **Commit the tuned profiles.**

## Open questions only the hardware can answer

| Question | Where it shows | What to do with the answer |
|---|---|---|
| Does the base's DirectInput driver apply the sine phase on every in-place update? | Magnitude-ramp sine check in `test_dinput_hardware.py` | Issue with the log; sine clock switches to hold phase between starts |
| Do DirectInput axis and button indices match SDL's numbering for the AB9? | `list-devices --backend dinput8 --live` vs `list-devices --live` | README note; `device_map` guidance if they differ |
| Does the AB9 accept effect creation, update and start through DirectInput at all? | `check-device --backend dinput8` | Confirms or retires the fallback |
| Does the base clear an envelope when `DIEP_ENVELOPE` is passed with a NULL envelope? | Any lingering attack/fade on held effects | Spec amendment |
| How does the base combine Cockpit's conditions with Flight Eng's under division A? | Step 3 feel, step 7 settle | `make-preset` A values, README |
| Is the half-life re-run of persistent effects smooth, or is per-tick refresh needed? | Step 3 A/B | Default refresh mode |
| What clamp-hold creep tolerance should the README state? | Step 6 | A number in the README, in place of "must not creep" |

## After the pass

Flip the pre-release flags on the releases, commit the tuned profiles, and record the answers above in the README and the relevant spec. The project then has its first real feel values, and everything the suite could not verify has a measured answer.
