# Testing & Results

This is the most substantive section of the wiki. The team executed **8 documented test sessions across 6 days** with **two simultaneously deployed nodes**, generating **49,885 sensor data payloads** that were exported from DynamoDB and analyzed in Python with phase-segmented statistics, rolling window analysis, and Mann-Whitney U tests.

What follows is the honest engineering story of what those tests showed.

---

## 1. Test Methodology

### 1.1 Test Rig

The test environment is a closed-loop pipe rig (~10ft × 5ft) powered by a circulation motor. Sensors were mounted to the exterior of the pipe via Clam fixtures (after April 22). Leak stimulus was provided by a small bleed valve releasing water from the pipe system into a contained bucket on the floor.

### 1.2 Sensor Mounting — Resolved (April 22)

For early testing, no fixed mounting solution existed. An engineer physically held the sensor package against the pipe for the duration of each test, introducing significant handling artifacts (body heat, hand movement, breathing, repositioning).

**Resolution:** Pipe clamps ("Clams") were fabricated and deployed on April 22. All subsequent tests used clamped, untouched sensor mounts.

**Impact on data quality — the single biggest improvement of the project:**

| Channel | Pre-Clam | Post-Clam |
|---|---|---|
| Acoustic | 11k–30k spread, no clear pattern | Tight ~280-unit band around 28k |
| Vibration | Clipped at 0–256 range | Structured ~200-unit band around 700 |
| Moisture | Wide variance from hand contact | Reproducible across sessions (50–53%) |
| Temperature | Affected by body heat | Reproducible across sessions (~24°C) |

### 1.3 Test Sessions

| Date | Window | Ground Truth | Notes |
|---|---|---|---|
| Apr 22 | 12:35–13:05 | NO LEAK | First post-Clam baseline |
| Apr 22 | 13:10–13:35 | NO LEAK | Second baseline (reproducibility check) |
| Apr 23 | ~13:03–13:45 | LEAK (untimed) | Operator did not log leak start/stop |
| Apr 27 | 12:35–13:50 | NO LEAK → LEAK → NO LEAK | First fully-timestamped test (leak 13:15–13:35) |
| Apr 28 | 12:44–13:06 | NO LEAK | Sensor-reposition baseline |
| Apr 28 | 15:43–17:20 | NO LEAK → LEAK → NO LEAK | Leak 16:27–17:01, recovery 17:02–17:20 |
| Apr 29 | 17:53–19:20 | NO LEAK → LEAK | Different pipes; node02 sensor anomaly |
| Apr 30 | 10:45–12:10 | NO LEAK → LEAK | Different pipes; **both nodes simultaneously** |
| Apr 30 | 16:40–17:50 | NO LEAK | Different pipes; both nodes — **false-lock event** |

---

## 2. Findings

### 2.1 Raw Sensor Baselines (post-clamp, node-01)

| Sensor | Apr 22 Test 1 (15-min) | Apr 22 Test 2 (15-min) | Apr 28 No-Leak (22-min) |
|---|---|---|---|
| Moisture (%) — avg | 51.4 | 50.4 | 52.2 |
| Moisture max | 53.6\* | 50.6 | 53.7 |
| Temperature (°C) — avg | 24.1 | 24.3 | 24.5 |
| Temperature max | 24.5 | 24.5 | 27.1\*\* |
| Acoustic (raw) — avg | 28,914 | 28,482 | 27,469 |
| Vibration (raw) — avg | 726 | 714 | 658 |

\* April 22 Test 1 max includes a known artifact at 12:57 (operator briefly touched sensor).
\*\* April 28 max temperature is from late in the session — by this point the rig had been running long enough that ambient drift exceeded earlier baselines.

**Findings:**
- **Reproducible baseline range across sessions.** Three independent no-leak windows agree on moisture (~50–53%), temperature (~24°C), acoustic (~27–29k raw), and vibration (~700 raw).
- **All four sensors functional.** None are clipped, pinned, or wildly noisy after the Clam deployment.
- **Acoustic and vibration are stable but motor-dominated.** Tight bands but the dominant signal source is the circulation motor, not pipe-internal events.
- **Long sessions show environmental drift.** Sessions over ~30 minutes show ambient temperature and humidity drift large enough to exceed thresholds set against shorter sessions.

### 2.2 Leak Test Outcomes — Raw Sensor Channels

Across **three timestamped leak tests** (Apr 27, Apr 28 PM, Apr 30 AM) on the four raw sensor channels, **no test produced an unambiguous inflection point at the known leak boundaries** that could not also be explained by room drift.

The clearest example is the April 30 AM test on both nodes:

| Channel | node01 No-Leak → Leak | node02 No-Leak → Leak | p-value |
|---|---|---|---|
| Moisture | 50.6% → 44.9% (**↓5.7%**) | 50.0% → 45.2% (**↓4.8%**) | < 0.000001 |
| Temperature | 24.2°C → 26.3°C (**↑2.0°C**) | 24.3°C → 26.1°C (**↑1.8°C**) | < 0.000001 |

Both nodes moved in the same direction by similar magnitudes during the leak window — and the changes are statistically significant. **However**, the *direction* (moisture down, temperature up) is the same as the room-drift pattern observed in long no-leak sessions. So the shifts cannot be unambiguously attributed to the leak rather than to time elapsed during the test.

**Stimulus methodology limitation (root cause):** The bleed-valve stimulus releases water cleanly from the pipe system into a contained bucket — it does not wet the pipe exterior, does not disrupt flow detectably, and does not change pipe surface temperature in the way a real escaping leak would. The sensors are positioned to detect (a) external water on the pipe, (b) flow disruption acoustic/vibration, or (c) surface thermal changes. **The stimulus exercises none of these.**

This is a stimulus methodology limitation, not a sensor or pipeline failure. Documented in [Challenges & Adaptations](Challenges-and-Adaptations).

### 2.3 ML Model Behavior — Per-Second Analysis

Per-second data from the on-device TFLite model was retrieved from DynamoDB and analyzed across all sessions.

**Within-session signal — the April 27 test:**
On April 27 the model showed a statistically significant within-session response:
- Pre-leak (12:35–13:14): `leak_level=3` rate ≈ 49%, mean confidence 0.082
- Leak window (13:15–13:34): `leak_level=3` rate ≈ 78%, mean confidence 0.205
- Post-leak (13:35–13:50): `leak_level=3` rate ≈ 58%, mean confidence 0.102

Mann-Whitney U (one-sided): leak window confidence > pre-leak with **p < 0.000001**. Model "locked on" approximately 2 minutes after the valve opened, "released" approximately 3 minutes after the valve closed.

**Within-session signal — the April 28 PM test (the strongest evidence the system produced):**

| Phase | Ground Truth | `leak_level=3` rate | Mean confidence |
|---|---|---|---|
| Pre-leak | NO LEAK | 23.6% | 0.028 |
| Leak | LEAK | 32.8% | 0.036 |
| Recovery | NO LEAK | 7.0% | 0.006 |

Statistical significance: p < 0.0001 for the rise during leak. The drop in recovery is the textbook three-phase signature of a working classifier — **the model was more confident there was no leak after the stimulus ended than before it started**.

**Cross-session inconsistency — the model is unstable:**

| Session | Ground Truth | `leak_level=3` rate | Mean confidence |
|---|---|---|---|
| Apr 22 No-Leak Test 1 | NO LEAK | 84.5% | 0.864 |
| Apr 22 No-Leak Test 2 | NO LEAK | 83.3% | 0.884 |
| Apr 27 Leak | LEAK | 78% | 0.205 |
| Apr 28 No-Leak (PM) | NO LEAK | 91.1% | 0.260 |
| Apr 28 No-Leak (afternoon) | NO LEAK | 23.6% | 0.028 |
| **Apr 28 Leak** | **LEAK** | **32.8%** | **0.036** |
| Apr 28 Recovery | NO LEAK | 7.0% | 0.006 |
| **Apr 30 PM No-Leak (false-lock)** | **NO LEAK** | **46.9%** | **0.448** |

On April 22 and April 28 morning the model fired `leak_level=3` over 80% of the time during *no-leak* conditions. On April 28 afternoon it fired only 33% during the *actual* leak. The April 30 PM session shows the most concerning behavior — see below.

### Composite Alarm Correctness Event (April 30 PM)

On the afternoon of April 30, during a confirmed **no-leak** test session with both nodes deployed on different pipes, the model on **both nodes simultaneously** transitioned from `confidence_score = 0` to `confidence_score > 0.9` at approximately minute 5 of the session, held that high state for ~50 minutes, then transitioned back to silence for the remainder of the session.

There was no environmental change, no operator action, and no sensor manipulation that explains this behavior. It appears to be a recurring failure mode of the model itself — an extended false-lock event.

**Critically, the composite alarm did not fire SNS.**

The composite alarm requires both:
1. A single-channel threshold breach
2. A confidence score breach

During the false-lock event, the confidence score breached its threshold, but no single-channel threshold breached. The **composite alarm correctly suppressed a false alert** — exactly the behavior the cross-validation design was built for.

This is one of the project's most important results. The design rationale ("either signal alone is unreliable, but agreement reduces false positives") was validated by an actual unexplained model failure.

### 2.4 Multi-Node Validation (April 30)

April 30 was the first day both nodes ran simultaneously, deployed on different pipes in the same room. Side-by-side comparison:

| Channel | Apr 30 AM No-Leak (node01 / node02) | Apr 30 AM Leak (node01 / node02) |
|---|---|---|
| Moisture mean | 50.61 / 50.04 (Δ 0.58) | 44.87 / 45.24 (Δ 0.37) |
| Temperature mean | 24.23 / 24.31 (Δ 0.07) | 26.25 / 26.14 (Δ 0.12) |
| Acoustic mean | 26,515 / 26,013 (Δ 502) | 26,705 / 26,120 (Δ 584) |
| Vibration mean | 257 / 178 (Δ 79) | 282 / 188 (Δ 94) |

**Findings:**
- **Moisture and temperature agree across nodes within ~0.6%** during both no-leak and leak windows. Independent sensor hardware on different pipes produces nearly identical environmental readings — evidence that firmware, sensor selection, and calibration are consistent across deployment instances.
- **Acoustic and vibration differ between nodes** by ~500 raw and ~80 raw respectively. Expected — these channels measure pipe-local mechanical signal, and the two pipes are physically different.
- **Both nodes detected the same direction and approximate magnitude of shift during the leak window** for moisture (both ↓~5%) and temperature (both ↑~2°C), with statistical significance p < 0.000001 on each channel.
- **Multi-node deployment works as designed.** The cloud layer's per-node CloudWatch metric routing (using `${device_id}` substitution) correctly handles multiple nodes without code duplication.

**Note:** Dr. Caglayan recommended a same-pipe inter-node test (both nodes clamped to the identical pipe) to isolate inter-node sensor variation from inter-pipe variation. That test was not run before stack teardown due to time constraints. Documented in [Future Work](Future-Work).

### 2.5 Known Data Quality Issues

- **April 29 node02 anomaly.** During the April 29 leak window, node02 moisture readings averaged 91.2% (max 100%) and temperature averaged 32.6°C (max 34°C) — wildly inconsistent with node01 in the same window (moisture ~48%, temp ~26.5°C). Most likely explanations: water contacted the BME680 directly, a wire connection became loose, or sensor failure. node02 data from this session was excluded from analysis. Cause not investigated before teardown.
- **April 23 untimed test.** Operator did not log leak start/stop times. Data exists but leak boundaries cannot be reliably identified. Used only for general baseline reference.

---

## 3. Threshold Decisions

### 3.1 Methodology

Thresholds were set as **baseline anomaly bounds**: each sits a small headroom above the highest observed value across the post-Clam no-leak baselines. The intent is to alarm when readings deviate meaningfully from established baseline — not to claim validated leak detection (which is not possible on this rig — see §2.2).

### 3.2 Final Threshold Values

| Channel | Baseline Max | Threshold | Headroom |
|---|---|---|---|
| Moisture | 53.6% | 55% | +1.4% |
| Temperature | 24.5°C | 26°C (later raised to 29°C) | +1.5°C → +4.5°C |
| Acoustic | 29,006 | 29,500 | +494 |
| Vibration | 831 | 900 | +69 |
| Confidence Score | n/a | 0.2 | (lowered from 0.5 based on per-second analysis) |

The temperature threshold was raised to 29°C after long sessions showed environmental drift exceeding 26°C without any leak present.

### 3.3 Evaluation Periods

All alarms remain at `evaluation_periods = 3`, requiring sustained signal across three consecutive 1-minute periods before firing. Filters out transient spikes (such as the hand-touch artifact in April 22 Test 1).

---

## 4. Architectural Implications

The composite alarm architecture (single-sensor breach AND ML confidence) is **sound**, but neither component alone is currently a validated leak detector on this rig:

- **Raw sensor channels** show statistically significant shifts during some leak windows, but the direction matches room-drift behavior so attribution to the leak specifically is uncertain.
- **The ML model** produces inconsistent behavior across sessions — works in some, silent in others, and exhibits unexplained false-lock events.

**The cloud pipeline itself is fully validated.** It correctly ingested 49,885 payloads across 6 days, routed all of them to DynamoDB and CloudWatch without loss, and the composite alarm correctly suppressed a false alert on April 30 PM. The architecture works; the gaps are at the data and model layer (stimulus methodology + model stability), not the infrastructure layer.

In a deployment with realistic stimulus and a locked, validated model, the composite-alarm cross-validation design would still be the correct approach.

---

## 5. How to Reproduce This Analysis

The full analysis was done in Python from the DynamoDB export:

```python
import pandas as pd
from scipy import stats

df = pd.read_csv('results.csv')
df['datetime_local'] = pd.to_datetime(df['timestamp'], unit='s', utc=True).dt.tz_convert('America/Chicago')

# Filter to a session
sub = df[(df['datetime_local'] >= start) & (df['datetime_local'] <= end)].copy()

# Phase-segment by ground truth
sub['phase'] = sub['datetime_local'].apply(lambda t: 'pre_leak' if t < leak_start else ('leak' if t < leak_stop else 'post_leak'))

# Per-phase stats
print(sub.groupby('phase')[['confidence_score', 'leak_level']].agg(['mean', 'std']))

# Statistical test
pre = sub[sub['phase']=='pre_leak']['confidence_score']
leak = sub[sub['phase']=='leak']['confidence_score']
u, p = stats.mannwhitneyu(leak, pre, alternative='greater')
print(f"Leak > pre-leak: p = {p}")
```

This kind of analysis is what surfaced the within-session signal that the CloudWatch dashboard (with 1-minute averaging) hid completely. **For any IoT analytics, preserve raw payloads even if you only graph aggregates.**
