# Force backends

`run`, `check-device` and `list-devices` take `--backend sdl` (the default) or `--backend dinput8`. The profile does not change between them. Both share the same force discipline: per-command clamp (NaN → 0), finite-length persistent effects re-armed on a half-life, engine and loop watchdogs, the `all_off` latch, and release on every exit path including Ctrl+C and device loss.

## `sdl` (default)

Opens every device through SDL2 and plays the forces through SDL2's haptic API. Everything in the README describes this path unless it says otherwise.

By default it uploads a spring or rotor sine only when it changes and re-runs it every half effect length (about twice a second), because on Windows every update or run restarts a playing effect. `run --refresh-every-tick` restores the earlier behaviour (update and re-run all four persistent effects every tick) for the A/B in the tuning pass.

## `dinput8` (fallback)

For a base whose driver does not accept what SDL sends. The force base is read **and** driven through one DirectInput 8 device object (`dinput8.dll`, part of Windows; nothing is installed). The collective, pedals and any separate grip are still read through SDL. Windows only: on any other platform it is a configuration error (exit 1).

**Matching.** The base keeps the SDL `guid` that `list-devices` showed; Flight Eng reads the vendor and product ids out of it and opens the attached DirectInput instance with the same ids, preferring one with force feedback. A base named only by `product` is refused under `dinput8`. If several instances match, the error names them; attach only one.

**Open sequence.** Create device → cooperative level exclusive + background on a message-only window → autocentre off → gain to maximum → acquire → reset effects → actuators on. `DIERR_UNSUPPORTED` on the autocentre and gain calls is tolerated with one WARNING each (some drivers refuse them); every other failure is fatal and the device is released.

**Held effects.** Spring, friction, damper, inertia and the rotor sine are created once and updated in place without restart; a driver that answers `DIERR_EFFECTPLAYING` gets a stop-update-start retry, latched per effect kind. The base is opened last of all devices and released first.

### Confirm axis and button numbers before flying

Under `dinput8` the base's axis numbers in `device_map` count its DirectInput axes in offset order. That is meant to match SDL's numbering **but has not been checked on a real base.**

```
wardogs-flight-eng list-devices --backend dinput8 --live
```

prints every DirectInput game controller, then the first force-feedback instance's axes live (index, offset name such as `DIJOFS_X`, axis name, whether it is an actuator, value) and a `buttons held:` line. Check that your `pitch` and `roll` numbers are the axes that move; both must be actuator axes or `run` refuses (exit 1). Press each mapped button and read its index from `buttons held:`.

### Probe

`check-device --backend dinput8` needs the base's SDL GUID (without `--guid` it exits 1 and says so):

```
wardogs-flight-eng check-device --backend dinput8 --guid <the base's guid>
```

Prints the matched instance, whether it was acquired, the gain it reports, the axis table, then the same primitive table and `PASS` / `WARN` / `FAIL` verdict as the SDL check. Nothing is played.

### Run

`run --backend dinput8 --profile ...` flies as usual. `--refresh-every-tick` is an SDL option and is a usage error here, reported before any device is opened.

## What is verified and what is not

| | `sdl` | `dinput8` |
|---|---|---|
| Tested against a fake layer in the suite | yes | yes |
| Joystick enumeration in the packaged exe | yes | — |
| Enumerate, open, data format, range, cooperative level, gain, acquire, poll, enumerate effects on a real driver | — | yes (vJoy, author's machine) |
| Effect create, update, start on a real base | **no** | **no** |
| Force played on a Moza AB9 | **no** | **no** |

**The one unverified design assumption** is spec ruling 8: Flight Eng re-anchors the sine clock on every send, so the uploaded effect carries the reached phase. If the base's driver applies the phase on every in-place update, the buzz would phase-jump each tick. The decisive test is the magnitude-ramp sine check in `tests/test_dinput_hardware.py`: a phase jump on every send reads about twice the commanded 5 Hz. See [Hardware tuning pass](Hardware-tuning-pass), step 3. If it reads far off, report it in an issue with the log; the fix is to hold the phase between starts.

## Which should you use?

Start with `sdl`. Move to `dinput8` only if `check-device` fails or `spring_center_moves` is `no` in the measured SDL test. Either way, while `run` is active the base's DirectInput device is held exclusively for force feedback: the game still reads the stick, but no other program can play force effects on the base until `run` exits.
