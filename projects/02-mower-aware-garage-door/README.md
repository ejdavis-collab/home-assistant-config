# Mower-aware garage door

**Problem:** Two robot mowers dock inside a climate-controlled garage. The door has to open for them, but every minute it's open wastes heating or cooling, and a door left open (or closed on a mower) is a real problem.

**What it does**
- **Garage-aware start.** A script sends the mower its start command, opens the door, pauses the mower if the door isn't up in time, and closes the door once the mower is out.
- **Departure.** If a mower starts on its own schedule, the door opens, then closes after a short delay, with an alert if it doesn't actually close.
- **Return.** The door opens only when a returning mower is inside an approach zone near the garage, and closes as soon as the mower is charging in its dock. If it hasn't docked in time, or the door doesn't close, I get an alert.

**Engineering choices**
- Door state comes from a separate contact sensor rather than the opener, so "closed" means closed.
- Failsafes ignore stale mower data that arrives late while the mower is already out in the yard.
- If the mower integration goes quiet, the script can't tell whether the mower left, so it closes the door and says so instead of guessing.
- A **Garage Door Hold** switch blocks any automatic opening, and a master toggle turns the whole behavior off.
- Every timing and the approach distance are helpers you tune from the UI, not hard-coded values.
- Fallbacks are chosen to fail safe: if a helper is unavailable, the door doesn't open for a returning mower, and closes sooner rather than later.

**Integrations:** Mammotion Luba (HACS), Shelly relay on the opener, Shelly BLU contact sensor, mobile app notifications.

**Helpers used**
| Helper | Controls |
|---|---|
| `zone.mower_approach` + `input_number.mower_approach_distance` (ft) | How close a returning mower must be before the door opens |
| `input_number.garage_mower_open_delay` | Wait between the start command and opening the door |
| `input_number.garage_mower_door_check_seconds` | How long the door has to get up before the mower is paused |
| `input_number.garage_mower_start_timeout_minutes` | How long to wait for the mower to start before closing up |
| `input_number.garage_mower_close_delay` | How long the door stays open after the mower leaves |
| `input_number.garage_mower_dock_alert_minutes` / `_dock_max_minutes` | When to alert, and the longest wait, for a returning mower to dock |
| `input_boolean.garage_door_hold`, `input_boolean.garage_auto_open_close_mower` | Hold switch and master toggle |

> **Published version:** device names are generalized. This is the same YAML that runs at home; the actual values live in the helpers, which are never published.

**Files:** [`automations.yaml`](automations.yaml), [`scripts.yaml`](scripts.yaml)
