# Garage HVAC "smart auto" over IR

**Problem:** The garage holds the inverters and batteries, so its temperature matters. The mini-split's built-in Auto mode forces the fan to auto, and its Wi-Fi module is cloud-only.

**What it does**
- Replaces the unit's Auto mode: **Heat** below a heat threshold, **Cool** above a cool threshold, with the fan always on High.
- **Turbo** when the garage is far off target, or when inverter or battery temperatures reach safety limits.
- **Holds** while the garage door is open, except for equipment safety.
- A **20-minute minimum** between Heat↔Cool flips to avoid short cycling.
- When the car is charging (over 1 kW), the cool threshold drops 2°F to get ahead of the extra heat.

**Engineering choices**
- IR has no feedback, so the send script records each scene it sends as the assumed state.
- `mode: queued` so overlapping triggers run in order instead of fighting.
- Master switch: "Garage HVAC smart auto".

**Hardware:** Broadlink RM4 Mini (learned IR scenes: off, heat, heat turbo, cool, cool turbo), Cooper & Hunter mini-split.

**Files:** [`automations.yaml`](automations.yaml), [`scripts.yaml`](scripts.yaml)
