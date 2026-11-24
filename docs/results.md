# Results

> Written during P7: stage history, comfort events, and the final learned curve.

## Stage 1: the boiler sat at minimum modulation (15-24 Nov 2026)

**What happened.** The first flow write actually went out on 15 Nov 2026 at 10:13. Ten
minutes later, nearly every heating run sat at `ModulationDesired` 17 % with the flow peaking
at about 45-50 °C, even though `FlowTempDesired` showed the 60 °C that was sent. The gas meter
confirmed it: a full heating hour used 5.7-7.5 kWh (about 7 kW), against 10-16 kWh (about
15 kW) before. Hot-water loads still got 60-90 % and 65 °C, so the burner itself was fine.
`Statenumber` read 4 (burner on, heating), so no fault was showing. d.00 (`PartloadHcKW`) read
30 kW, so the boiler wasn't capped there. A power cycle didn't help either.

**Cause.** The stock ebusd definition of `bai SetMode` has two whole bytes, `ign` and `ign_1`,
marked as ignored (`IGN:1`), and ebusd writes 0x00 for them. With 0 there, Vaillant boilers
heat at minimum modulation. A Vaillant controller leaves them at 0xFF. Other users found
the same thing (ebusd-configuration
[#170](https://github.com/john30/ebusd-configuration/issues/170),
[#242](https://github.com/john30/ebusd-configuration/issues/242),
[#537](https://github.com/john30/ebusd-configuration/issues/537)).

**How it was proven.** With the writes switched off (`ebusWriteEnabled: false`), the boiler
went back to its panel within about 15 minutes. Every burn overnight and the next day then ran
at 34-42 % and reached 61 °C. Warm-ups ran at about 1.3 °C/h, against about 0.5 °C/h under
the stock SetMode.

**Fix (24 Nov 2026).** In `08.bai.csv`, `setmode1`/`setmode2` became `UCH` (now done by
[`tools/pin-ebusd-config.py`](../tools/pin-ebusd-config.py)), and the flows send
`auto;<flow>;50;-;-;0;0;0;-;0;0;0`. Straight after, the boiler followed the 60 °C target at
23-27 % modulation, easing off as the return warmed. **Confirmed on the first cold start
(24 Nov 20:17):** 43 % modulation, flow 46.5 → 51 °C in 3 minutes towards the 60 °C target,
as good as panel control, with weather compensation kept.

**Knock-on effects worth knowing.**
- The 28 Oct SetMode checkpoint already showed 17 % and was marked a pass. (For comparison,
  the old tado controller had the boiler at 41 % and 60 °C flow when it was mapped in October.)
  [`tools/setmode-check.py`](../tools/setmode-check.py) now reports the modulation range and
  warns if it never moves.
- The Stage 1 nightly review only ever raises the curve. It read the slow warm-ups as "curve too
  low" and raised the slope from 1.8 to 2.2 and the offset from 5 to 9 in a week, which saturated
  the curve at 60 °C. Every short spell started exactly at a "warm by" time, so these were
  warm-up shortfalls, not a curve problem. The curve was reset to 1.8 / 5 after the fix. Since
  24 Nov the nightly review tells the two apart: cold minutes count against the curve only
  when a hotter curve could have helped, and the rest count as "late" and aren't learned from
  ([06-staged-handover.md](06-staged-handover.md#definitions)). Replayed, 23 Nov now gives no change.
- The learned warm-up rates dropped too (the 5-10 °C band from 1.09 to 0.65 °C/h), so optimum
  start ran into its 2-hour limit. They recover by themselves as normal warm-ups come in.
- Even at minimum modulation, the house held 20.5-21 °C at about 5 °C outside with about 45 °C
  flow. That suggests a much lower curve than the starting one will do once learning runs on
  good data.
