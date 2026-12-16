# Solar-aware EV charging

**Problem:** The house runs on solar and a ~40 kWh LiFePO4 bank with no automatic grid fallback. Charging the car from the home battery overnight can run the house out of power, but on sunny days a full battery means the inverters throttle solar that could have gone into the car.

**What it does**
- **Always start on plug-in.** Whether the car is drawing from the grid or the house battery is only knowable once it actually draws power, so charging starts and the guard decides.
- **Reserve guard.** Pauses charging only when the inverters are carrying the car *and* the house battery is at or below a configurable reserve (`input_number.home_battery_reserve`). Grid charging is never stopped. A manual override can allow charging below reserve.
- **Solar surplus start.** If the car is plugged in but waiting, it starts charging once the house battery has been ≥ 98% for 5 minutes in daylight.
- **Solar soak.** While charging with the battery ≥ 97%, raises the ChargePoint amp limit to absorb surplus solar (SolarAssistant's predicted PV minus the house load, with a 200 W margin at 240 V), and drops back to the saved base amps at 93%.

**Engineering choices**
- ChargePoint's cloud API is slow, so amp changes happen only in steps of 2 A or more and at most every 4 minutes.
- If OnStar stops reporting the car's charge level, it charges anyway and lets the reserve guard protect the house.
- Every piece has its own off switch (`input_boolean.lyriq_auto_charge_from_home_battery`, `input_boolean.lyriq_solar_soak`).

**Integrations:** Cadillac LYRIQ (OnStar), ChargePoint Home, MPP LV6548 inverters and JK BMS via SolarAssistant.

**Files:** [`automations.yaml`](automations.yaml)
