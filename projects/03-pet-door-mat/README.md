# Pet door from a doormat

**Problem:** Our dog needs to get back inside through a motorized patio door, without the door opening for anything else or more than once.

**What it does**
- **Let out:** a script opens the door through its smart bridge and re-sends the command until the door's contact sensor confirms it opened, then alerts if it never does.
- **Arming:** opening the door arms the mat for exactly one automatic let-in.
- **Let in:** once the dog has been on the mat for a hold time and the door has been shut for a minimum time, the door opens once. It disarms after the door closes behind him.

**Hardware I built:** a pressure doormat wired to a Shelly Plus Uni, in a weather-sealed enclosure I designed and 3D printed.

**Engineering choices**
- **One let-in per arming,** so a dog lying on the mat can't cycle the door.
- **Both timers are helpers**, and the templates have no fallback values. If a helper is unavailable, the automation doesn't fire, so it fails closed.
- **Verify, don't assume:** each open is confirmed by a contact sensor that's independent of the door's controller.
- **Master switch:** `input_boolean.dog_auto_let_in`.

**Helpers used**
| Helper | Controls |
|---|---|
| `input_number.pet_mat_hold_seconds` | How long the dog must stay on the mat |
| `input_number.pet_mat_door_closed_seconds` | How long the door must be shut before the mat can open it |
| `input_boolean.dog_let_in_armed` | One-shot arming flag |
| `input_boolean.dog_auto_let_in` | Master switch |

> **Published version:** device names, physical-trigger timings and presence-based arming are generalized for home security. The core logic is unchanged.

**Files:** [`automations.yaml`](automations.yaml), [`scripts.yaml`](scripts.yaml)
