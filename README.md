# Home Assistant Config — Off-Grid Smart Home

Selected automations and scripts from my Home Assistant install. The house runs on a solar + LiFePO4 battery system with no automatic grid fallback, so a lot of this is about **energy-aware decisions, equipment protection, and failing safe** — the same habits I bring to corporate IT automation.

> These are real, running configs exported from Home Assistant's UI editor. Personal identifiers (phones, people, emails) have been replaced with generic names, secrets, location data, and `.storage/` are never committed, and automations that open doors are published in generalized form.

## The setup
| Layer | What runs it |
|---|---|
| Energy | 2× MPP LV6548 inverters in parallel, ~40 kWh LiFePO4 (JK BMS), 12 × 410 W solar array, monitored by SolarAssistant |
| EV | Cadillac LYRIQ + ChargePoint Home |
| Hub | Home Assistant on a Raspberry Pi, remote access via Nabu Casa |
| Devices | Shelly relays and sensors, Bond, Broadlink IR, Ring sensors, Sonos, Mammotion Luba mowers, Hue/Govee/Tuya lighting |
| AI | Claude connected to Home Assistant through an MCP server for building and maintaining automations |

## Projects
| # | Project | What it shows |
|---|---|---|
| 01 | [Solar-aware EV charging](projects/01-solar-aware-ev-charging) | Multi-system orchestration, guard rails, rate limiting a slow cloud API |
| 02 | [Mower-aware garage door](projects/02-mower-aware-garage-door) | Safe physical automation with verification and timeouts |
| 03 | [Pet door from a doormat](projects/03-pet-door-mat) | Custom hardware (Shelly + pressure mat + 3D-printed enclosure), arming logic, fail-closed design |
| 04 | [Water leak response](projects/04-water-leak-response) | Incident response: alert, escalate, acknowledge, restore |
| 05 | [Garage HVAC smart auto over IR](projects/05-garage-hvac-ir-smart-auto) | Replacing a device's built-in logic; controlling a no-feedback device |
| 06 | [Off-grid battery monitoring](projects/06-off-grid-battery-monitoring) | Health alerting and forecasting before something goes wrong |
| 07 | [Sim room lighting](projects/07-sim-room-lighting) | PC-to-home integration with state snapshot and restore |

## Patterns I use throughout
- **Verify, don't assume:** commands are re-sent until a sensor confirms the result, and anything that can fail has a timeout and an alert.
- **Master switches and overrides:** every automation that moves hardware or spends energy has an `input_boolean` off switch.
- **Snapshot and restore:** temporary changes (alerts, game sessions) save the previous state and put it back afterward.
- **Right automation mode:** `single`, `restart`, `queued`, or `parallel` picked per job, not left at the default.
- **Explainable configs:** every automation carries a description of why it behaves the way it does.

## Using these
Entity IDs are specific to my house. To reuse something, import the YAML in the automation editor (**Edit in YAML**) and swap in your own entities.

## License
MIT
