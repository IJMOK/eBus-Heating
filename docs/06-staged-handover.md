# Staged handover

The curve takes over from "60 °C on demand" in four stages
(`input_select.heating_stage`). A nightly review at 03:00 learns and checks for
promotion. **It never promotes by itself**: you get a notification with an
**Approve** button, and there's a matching dashboard button. Any comfort event
demotes one stage straight away.

| Stage | Flow | stage_floor | Learning | Exit |
|---|---|---|---|---|
| **0 Shadow** | Fixed 60 °C (panel). Relay on/off by room temperature. Curve logged only | — | none | Live control on **and** 7 heating days logged |
| **1 Capped** | Curve, floor 50 °C, so it barely differs from 60 | 50 | **raise-only** | 7 good days **and** a cold snap passed: ≥ 2 consecutive days with mean outdoor ≤ 2 °C and no comfort events |
| **2 Assisted** | Curve | 45 → 40 → 35, one step per promotion | asymmetric | 7 good days per step. At 35, the next promotion goes to Stage 3 |
| **3 Auto** | Curve | 30 | asymmetric, slope clamped 0.8–2.0 | — |

## Definitions

| Term | Meaning |
|---|---|
| Heating day | Heat demand on for ≥ 60 min that day, and not an away day |
| Short minute | An occupied minute more than 0.5 °C below set **while a hotter curve could have helped**: the curve set the flow below the panel ceiling, the boiler was delivering it (not 5 °C or more under while firing), and the warm-up had had its chance (the room already reached the band in this period, or it is over 60 minutes past the "warm by" time) |
| Late minute | Any other occupied minute more than 0.5 °C below set: still warming up, or the flow already at its maximum (warm-up boost, comfort guard, saturated curve, eBUS down, or a boiler not reaching its target). Not the curve's fault, so never learned from |
| Good day | A heating day with no comfort event, room between 0.5 °C below and 1.0 °C above set for ≥ 90 % of the occupied minutes the curve answered for (late minutes left out), and < 30 short minutes. Occupied minutes exclude boosts and hot-water draws |
| Short day | A heating day with a comfort event, or ≥ 30 short minutes |
| Late day | A heating day with no comfort event, < 30 short minutes and ≥ 30 late minutes. Nothing is learned and the good-day counter stays as it is; the nightly decision suggests more lead time (`heating_preheat_max`, or `heating_preheat_minutes` without optimum start) |
| Good-day counter | Stage 0: live heating days. Stage 1+: **consecutive** good heating days. A short day resets it; a late or non-heating day leaves it alone |

## Learning (nightly)

| Stage | After a short day | After a good day |
|---|---|---|
| 1 | raise | — |
| 2, 3 | raise | lower |

- **Raise:** if the day's mean outdoor temperature was below 5 °C, **slope +0.1**;
  otherwise **offset +2 °C**.
- **Lower:** **offset −1 °C** until it reaches 0, then **slope −0.05**, the slope only
  if the day's mean outdoor temperature was below 5 °C. A mild day can't show that a
  flatter curve will hold the house in a cold snap. The floor only comes down through
  promotions.
- **Only days that tested the curve lower it:** at least 60 heating minutes with the curve
  in charge, the stage floor setting the flow for no more than half of them, and the integral
  adding less than 2 °C on average (more means the curve is already too low and is being
  propped up). The nightly summary shows both (`at floor N/M min`, `integral`).

Every decision and its reason goes to `input_text.heating_last_decision` and the
logbook.

**Why short and late are separate (since 24 Nov 2026).** Before, every cold minute counted
against the curve. While the boiler was stuck at minimum modulation, warm-ups ran late every
day, and Stage 1 raised slope 1.8 → 2.2 and offset 5 → 9 in a week, though a hotter curve
couldn't help a warm-up already running at 60 °C. Every one of those spells began exactly at a
"warm by" time ([results.md](results.md)). Replayed through the new rules, those days count as
late and change nothing. The nightly summary shows both counts (`short N min, late N min`).
If late days keep coming, give the warm-up more time, or look for a boiler that isn't
delivering (the dashboard's "stuck at minimum" alert).

## Lowest floor and short cycling

A boiler has a lowest output. When the radiators can't take that much at a low flow
temperature, the flow overshoots, the burner stops, waits out its anti-cycle time and starts
again. `minFloor` in the **Heating config** node (40 °C) is the lowest stage floor the review
will offer, so by default the handover ends at Stage 2, floor 40. Set it to 30 to allow every
step, if your boiler turns down far enough. The last step stops at `minFloor` (with 42: 45 → 42).
If you change it, change the 40 in the dashboard's "Final stage" line to match.

Here the boiler's minimum is about 7 kW. On mild days (10-12 °C) a 35 °C floor gave 19-32
burns a day of about 10 minutes; a 40 °C floor on a similar day gave 3, typically 27 minutes.

The nightly note shows the day's burns under the curve and their typical (median) length. When
8 burns, and more than half of the day's, end in under 12 minutes with heat still wanted, the
owner gets one notification that day and the note says `SHORT CYCLING`.

## Demotion

A comfort event:
- drops one stage (Stage 0 is the bottom), with the floor for that stage
  (Stage 1: 50, Stage 2: 35, never under `minFloor`)
- resets the good-day counter
- marks the day and notifies you.

The comfort guard keeps the flow at 60 °C until the room recovers.

## Manual control

- **Comfort mode** button: 60 °C for 4 hours.
- **Heating season** off (summer): no heat demand at all except comfort mode, and
  the Shelly failsafe keeps the relay off too.
- **Before the first Stage 1 write**, check `SetMode` on your boiler with
  [`tools/setmode-check.py`](../tools/setmode-check.py) (about 20 minutes, someone at
  the boiler). It sends a flow target below the panel setting, checks the boiler takes
  it and fires at it, asks you to run a hot tap, then stops and times how long the
  boiler keeps the target before going back to its own. Pass: the target is taken, the
  burner modulates above its minimum while the flow climbs, hot water is normal at the
  tap, and the boiler reverts by itself. Modulation stuck at the minimum means
  setmode1/setmode2 aren't going out as `-` (see
  [03-ebusd-setup.md](03-ebusd-setup.md#the-flow-setpoint-write-setmode-b5-10-00)). Then set
  `ebusWriteEnabled: true` in the Heating config node. See
  [testing.md](testing.md#stage-1-checkpoint-setmode) for what a pass looked like here.
- You can set `heating_stage`, the floor and the tunables by hand at any time.
- **Set starting values** (Node-RED tab 42) resets everything to Stage 0 with the
  starting tunables.
