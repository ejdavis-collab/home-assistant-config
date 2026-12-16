# Off-grid battery monitoring

**Problem:** With no automatic grid fallback, an empty battery means the house loses power. Battery problems need to be caught early.

**What it does**
- **Health alerts:** cell imbalance, cell voltage limits, BMS, pack and inverter temperatures, and low state of charge.
- **Overnight forecast:** after 9 PM, projects the battery level at 7:30 AM from the current draw and warns once per night if it would fall below 10%, or if it's already that low at a 9:30 PM check.

**Engineering choices**
- Warn once per night; a flag resets at sunset so alerts don't repeat.
- `mode: queued` so simultaneous alerts all get through.

**Hardware:** 2× MPP LV6548 in parallel, two 16-cell 280 Ah LiFePO4 banks with JK BMS plus server-rack batteries (~40 kWh total), SolarAssistant on a Raspberry Pi.

**Next:** track capacity and degradation for every battery over time.

**Files:** [`automations.yaml`](automations.yaml)
