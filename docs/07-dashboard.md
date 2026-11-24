# Dashboard

[`homeassistant/dashboards/heating.yaml`](../homeassistant/dashboards/heating.yaml):
create a new dashboard → Edit → Raw configuration editor → paste it, then swap in
your entity IDs.

| Section | Shows |
|---|---|
| **Now** | Status line, for example `S1 \| LIVE \| period \| set 19.5 \| room 19.3 \| out 4.2 \| curve 52.6 \| target 52.6 (curve) \| demand ON`. Also stage, live/dry-run, floor, slope, offset, days to promotion, and the last decision with its reason. Tiles: room, set, outdoor, flow target, flow, return, demand, flame, modulation, burner minutes today, Comfort-mode button and timer |
| **Room and weather** | 48 h of room against set, and outdoor |
| **Boiler** | 24 h of flow target, the unclamped curve, actual flow and return; modulation; heating period, demand and flame |
| **Handover** | Heating season, stage, live switch, good days, comfort event today, Approve-promotion button, integral |
| **Tuning / Schedule** | All tunables, setpoints, preheat, hold, boost, schedule times, next phone alarm |
| **Boiler health** | Boiler alerts, water pressure (and a 7-day graph), status code (`S.4 heating: burner on`), fault codes, the flow target the boiler actually has, heating starts and hours, eBUS signal, room sensor battery |

**Boiler checks** (Node-RED tab 40, every 60 s) read `WaterPressure`, `Statenumber` and
`Currenterror` and compare `FlowTempDesired` with what the flows sent. Each alert goes to the
logbook and the phones once, again when it clears, and shows on the dashboard while active:

| Alert | When |
|---|---|
| Boiler not taking the flow target | SetMode writes are on but the boiler hasn't had the sent target for 10 min (panel knob below it, or writes not getting through) |
| Boiler stuck at minimum | Heating at minimum modulation for 30 min with the flow 8 °C or more under the boiler's target. This is what ebusd's stock `SetMode` caused here (see [results.md](results.md)). The target check alone would not have caught it, because the boiler *did* accept the target |
| Low water pressure | Under 1.0 bar for 5 min (clears at 1.1) |
| Boiler fault | Any fault code in `Currenterror` |

`MIN_MOD` (18 %) in the node is just above this boiler's 17 % minimum: set it for yours.
`ExtFlowTempDesiredMin` (d.09) looked like a way to see the accepted target, but here it
stays at 40 °C whatever is sent, so the checks use `FlowTempDesired`.

The values that come from Node-RED (flow target, curve, modulation, flame,
demand, period, burner minutes, failsafe mode, next heating block, boiler pressure, status,
faults and alerts) are helpers in
[`packages/heating.yaml`](../homeassistant/packages/heating.yaml), so they get
history like any sensor.
