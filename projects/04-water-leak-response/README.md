# Water leak response

**Problem:** Flood sensors sit next to the sump pump and over a floor drain in the basement. A push notification alone is easy to miss.

**What it does**
- **Detect:** either flood sensor going wet triggers the response.
- **Alert:** a critical push notification (breaks through Do Not Disturb) with an **Acknowledge** button.
- **Escalate:** every color light in the house flashes red, and Sonos announces where the water is.
- **Acknowledge / clear:** tapping Acknowledge stops the flashing; when every sensor reads dry again, the lights are restored to how they were and I get an all-clear.

**Engineering choices**
- `mode: parallel` so a second sensor going wet isn't dropped while the first alert is running.
- The lights' previous state is saved first and restored afterward, so the house goes back to normal on its own.
- A separate test script exercises the whole flow without water.

**Integrations:** Ring flood sensors, Sonos, mobile app actionable notifications, Hue/Govee/Tuya color lights.

**Files:** [`automations.yaml`](automations.yaml), [`scripts.yaml`](scripts.yaml)
