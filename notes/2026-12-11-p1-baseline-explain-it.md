# P1 · Baseline: "Explain it" answers (corrected)

- **Date:** 2026-12-11
- **Project:** [oil-well-event-early-warning](https://github.com/naufalmaa/oil-well-event-early-warning)
- **Stage:** 5 · Baseline
- **Code:** `data/resample.py`, `models/baseline.py`, `evaluation/events.py`

My own answers first, then the corrected version after mentor review. Scores show where my understanding was thin.

## `data/resample.py`

### 1. The label of a minute is taken from its last second. Why not the first, or the majority? (3/10)
- **Mine:** the phase is easier to see from the last second.
- **Corrected:** we predict at the **end** of each minute, so the label should describe the state at that moment. If an event starts mid-minute, the last second is already abnormal and the minute counts as abnormal right away. The first second would still say "normal", so the label would lag by one minute. A majority vote can also lag and is ambiguous when the minute is split 50/50.

### 2. `test_minute_features_use_only_past_and_present` puts a spike in minute 2 and checks minute 1 doesn't change. What bug would it catch? (3/10)
- **Mine:** a sensor bug when the phase changes from normal to abnormal.
- **Corrected:** a **look-ahead** bug: code that accidentally lets minute 1 see data from minute 2. Typical causes are `resample` with the wrong `closed`/`label`, a centred rolling window (`center=True`), or back-filling (`bfill`).

### 3. Why mean, std and last, and what does each tell you about a sensor in one minute? (6/10)
- **Mine:** mean = average value, std = spread, last = final value; important for the z-score.
- **Corrected:** **mean** is the level. **std** is how much the sensor shakes inside the minute, which matters for events 3 and 4 (slugging, flow instability) where the mean can stay flat while the std rises. **last** is the freshest value at prediction time and catches a step in the final seconds. The baseline only uses the mean; std and last are features for the ML models.

## `models/baseline.py` and `evaluation/events.py`

### 1. Why is `.shift(1)` before `.rolling(60)` essential? (7/10)
- **Mine:** to prevent leakage and to stop an anomaly from hiding itself in the z-score.
- **Corrected:** right. Without `shift(1)`, minute t is part of its own mean and std, so a spike pulls the reference towards itself and its z-value shrinks (self-masking).

### 2. Why is k chosen on train wells and then frozen before looking at test? (5/10)
- **Mine:** so train and test use the same k, avoiding leakage and optimistic bias.
- **Corrected:** k is a hyperparameter. Choosing or adjusting it after seeing test results means the test labels were used for tuning, which makes the score too optimistic. Freezing k first keeps the test an honest estimate for a new well.

### 3. Draw the timeline of one event and mark the lead time. (7/10)
- **Corrected:**
  ```
  normal ──► event start ──► first alert ──► steady start
            (first abnormal   (≥ event start,  (first label 1–9)
             minute)           3 min above k)
                              |◄── lead time ──►|
  ```
  Lead time = steady start − first alert. Positive means the warning came early. A negative value (event 6 in train: −9) means the alert came after the event was fully developed.

### 4. Why are the CIs computed by resampling wells, not events? (9/10)
- **Mine:** events in the same well are not independent; resampling events ignores that and gives overconfident CIs.
- **Corrected:** correct as written.

## What I take away
- Every design choice here protects one thing: the score must reflect what happens on a **new well, at prediction time**.
- My weak spots were the "why" behind the label rule and the leakage test. Revisit in the Week 2 recap.
