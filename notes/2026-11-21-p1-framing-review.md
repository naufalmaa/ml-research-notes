# P1 framing review (v0 → v1), 2026-11-21

**Source:** grilling session on `oil-well-event-early-warning/docs/01-problem-framing.md`
**Project / stage it serves:** P1 · stage 1 (problem framing)

## In one sentence
My first draft framed 3W with Proview's lens (onshore visits, day horizons); the final version frames it as an offshore control-room early warning measured in minutes.

## My v0 draft (kept for the record)

| Question | v0 answer |
|---|---|
| Who uses the prediction? | Engineer of Production Operation |
| What decision does it change? | Decision of where the team should go to prevent further cost of production issue (like failure, shut down, etc) |
| What happens today without it? | The decision comes from the manual procedure checking and analysis on the available data |
| Business metric | Safety & Risk KPI (TRIR, LTIFR, PSE), Operational Continuity (NPT, unplanned downtime reduction), Cost Impact (maintenance cost savings, avoided loss, ROI) |
| ML metric | F1, recall, precision, FPR, FNR, RMSE, inference latency, early warning lead time |
| Cost of FP | Minor: alert fatigue, wasted time. Major: unnecessary intervention/shutdown leading to production loss |
| Cost of FN | Significant: actual failure/shutdown, safety risks, production loss, equipment damage |
| Horizon | Real-time, horizons of 1, 7 and 30 days |
| Is ML needed? | Yes, since there are many platforms and wells and millions of data points |
| Non-goals | To create possible scenarios of equipment failure |
| Success | Focus on recall (FN costs more), precision not too low; 0.85 recall |

## What changed and why

1. **User & decision:** production engineer on duty decides to *investigate now*; operators execute. 3W wells are subsea; no crew dispatch.
2. **Horizon:** days → minutes. 3W instances last hours at 1 Hz. One model; horizons live in evaluation as recall@lead ≥ H (1, 5, 15, 30, 60 min). Rules of ML #4: keep the first model simple.
3. **Metrics:** 3 headline metrics at event level (event recall, median lead time, false alarms per well-day). RMSE is a regression metric and was dropped.
4. **Is ML needed:** "lots of data" argues for automation, not ML. Now a hypothesis to test against a threshold baseline.
5. **Business metric:** TRIR/ROI can't be measured from 3W. Goal stays qualitative; proxies are warning minutes per event and alarm load per shift.
6. **Alarm budget:** 0.85 was a recall target, not a false-alarm rate. Budget: ≤ 0.1 false alarms per well-day (ISA-18.2 / EEMUA 191 context).
7. **Success:** comparative (beat baseline with non-overlapping 95% CIs, or longer lead time at similar recall); 0.85 recall kept as an aspiration.
8. **Alert rule:** 3-minute persistence, 60-minute cooldown, same for baseline and model.

## New terms → glossary
- transient phase, steady state, 3W event types, lead time (corrected), detection delay, recall@lead ≥ H, alarm budget, persistence & cooldown, 95% CI (added ✅)
