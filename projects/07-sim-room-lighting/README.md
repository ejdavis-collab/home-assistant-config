# Sim room lighting

**Problem:** Racing sims in VR work best in a dark room, and the gaming PC should tell the house when something's wrong.

**What it does**
- **Game start:** when any racing sim starts, saves the room's lighting and sets it to dark orange at 5%, and makes sure the PC is on the Balanced power plan.
- **Game closed:** when every sim is closed, restores the saved lighting.
- **Critical temperature:** if any PC temperature stays critical for 10 seconds, the room's bulbs flash red until it clears, then restore.

**Engineering choices**
- Only dims on a fresh game start, so a sensor reconnect mid-session doesn't override lighting I changed during the game.
- Several game sensors (a combined racing-game sensor plus per-game backups) so one dropping out doesn't break it.

**Integrations:** HASS.Agent on the Windows sim PC, LibreHardwareMonitor sensors, Tuya/Govee bulbs.

**Files:** [`automations.yaml`](automations.yaml), [`scripts.yaml`](scripts.yaml)
