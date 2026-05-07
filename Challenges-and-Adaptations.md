# Challenges & Adaptations

Real engineering projects don't follow the original plan. Here are the major challenges Project Enki encountered, how the team adapted, and what the team learned in the process.

---

## 1. Sensor Mounting

### Challenge
For the first several weeks of testing, no fixed mounting solution existed for attaching sensors to pipes. An engineer physically held the sensor package against the pipe for the duration of each test session — typically 15–20 minutes per test.

This produced significant data quality problems:
- Body heat near the BME680 inflated temperature readings
- Hand movement on the ADXL335 produced spurious vibration signal
- Breath on the BME680 inflated humidity readings
- Repositioning between tests made baselines non-comparable
- Sessions were physically tiring and limited test duration

### Adaptation
The team designed and 3D-printed a custom pipe-clamp fixture, named the **Clam**, that securely attaches the full sensor package to a pipe of typical diameter without permanent modification.

Clams were fabricated and deployed on **April 22, 2026**.

### Outcome
This was the **single biggest data-quality improvement of the project**. Compare pre-Clam vs post-Clam channel behavior:

| Channel | Pre-Clam | Post-Clam |
|---|---|---|
| Acoustic | 11k–30k spread, no clear pattern | Tight ~280-unit band around 28k |
| Vibration | Clipped at 0–256 range | Structured ~200-unit band around 700 |
| Moisture | Wide variance from hand contact | Reproducible across sessions |
| Temperature | Affected by body heat | Reproducible across sessions |

After the Clams, three independent no-leak baseline sessions agreed within ~1% on moisture and ~0.2°C on temperature, providing a defensible reference baseline.

### Lesson
**Test methodology determines what your data can tell you.** The system was capable of producing clean, reproducible measurements all along — it just couldn't until the human variable was removed from the mounting.

---

## 2. Test Environment — Motor-Dominated Acoustic & Vibration

### Challenge
The test rig is a closed-loop pipe system (~10ft × 5ft) powered by a circulation motor. The motor is the loudest mechanical and acoustic source in the environment by a wide margin, and the rig is small enough that no sensor mounting position can isolate pipe-internal signals from motor signature.

This means the acoustic and vibration channels — two of the four sensor modalities — are dominated by motor noise rather than pipe behavior on this specific test rig.

### Adaptation
- **Documented the limitation explicitly** rather than working around it
- **Set thresholds for these channels as anomaly bounds** above the observed motor-dominated baseline rather than claiming leak detection on these channels
- **Proposed (not adopted) baseline subtraction** of motor signature in firmware as a future work item
- **Relied on cross-validation** in the composite alarm rather than depending on these channels individually

### Outcome
On this rig, acoustic and vibration are stable and bounded but not useful for leak discrimination. In a realistic deployment (building plumbing with longer pipe runs and no co-located circulation motor), these modalities would function as designed.

### Lesson
**The test environment is part of the system.** A test rig that doesn't reflect production conditions will produce results that don't predict production behavior. This is a limitation specific to the rig, not the architecture.

---

## 3. Leak Stimulus Methodology

### Challenge
The leak simulation method on this rig is a small bleed valve (~1/4 to 1/3 inch stream) that releases water from the pipe system into a contained bucket on the floor.

Across **three timestamped leak tests** (April 27, April 28 PM, April 30 AM), no raw sensor channel showed an unambiguous inflection point at the known leak boundaries. The dominant signals during leak windows were smooth monotonic drift consistent with closed-room thermal/humidity drift over time.

### Why This Stimulus Doesn't Exercise the Sensors

Sensors are clamped to the **exterior** of the pipe and respond to:
- Water on or near the pipe surface
- Thermal change in the pipe wall from interrupted or altered flow
- Acoustic or vibration changes from flow disruption

The bleed valve produces **none of these**. Water exits cleanly into a contained bucket without wetting the pipe exterior, the motor continues to drive circulation regardless, and the volume bled is small enough that flow through the rest of the rig is not meaningfully disrupted.

### Adaptation
- **Identified the limitation through systematic analysis** — three independent timestamped tests confirmed no detectable leak inflection
- **Documented the physical reasoning** why this stimulus cannot exercise the sensors as positioned
- **Reframed thresholds as anomaly-detection bounds** rather than leak-validated bounds
- **Documented specific alternative stimulus methods** that would actually exercise sensor detection conditions in [Future Work](Future-Work)

### Outcome
This is a **stimulus methodology limitation**, not a sensor or system failure. The thresholds set in this project are honest about what they can and cannot claim — they will alarm when sensor readings deviate meaningfully from baseline (e.g., direct water exposure, sensor handling, environmental change), which is still useful behavior. They are not validated as leak-separation thresholds.

### Lesson
**Stimulus design is part of the experiment.** A controlled leak simulation that doesn't produce the conditions the sensors are designed to detect cannot test those sensors. Identifying this limitation is a legitimate engineering result, not a failure.

---

## 4. ML Architecture Pivot: From "ML on the Handheld" to "ML on Every Node"

### Challenge
The original architecture had a Path 1 / Path 2 split:
- **Path 1 (fixed nodes):** raw sensor data → cloud → threshold alarms
- **Path 2 (handheld):** sensor data → on-device ML model → LCD

Partway through development, a discussion on improving the cloud detection logic led to a simpler insight: if the ML model is good enough to drive the handheld's local verdict, it's good enough to enrich the fixed nodes' cloud telemetry. And if the cloud receives an ML confidence score alongside raw sensor values, the cloud can perform **cross-validation** rather than redundant primary detection.

### Adaptation
The architecture was changed so that **all** ESP32 nodes (fixed and handheld) run the TFLite model locally:

- Fixed nodes publish 4 sensor values + ML confidence score per payload
- The cloud's role shifts from "threshold-based primary detection" to "composite cross-validation" — both the threshold and the ML model must agree before SNS fires
- Identical firmware runs on both product lines, simplifying the codebase

### Outcome
This is a stronger detection story than either the original architecture or a pure-ML system. Thresholds are debuggable and explainable; ML captures multi-modal correlations no single threshold can express. Requiring agreement between the two reduces false positives over either signal alone — a design that was **validated by the April 30 PM false-lock event** (see [Testing & Results](Testing-and-Results#composite-alarm-correctness-event-april-30-pm)).

### Lesson
**Architecture decisions made mid-project can be improvements, not setbacks.** The team was explicit about why the change was made and what it bought, and the documentation reflects the new architecture rather than the original.

---

## 5. ML Model Stability Across Sessions

### Challenge
Per-second analysis of the model output across 8 documented sessions revealed that the model behaves inconsistently across sessions:

- **Within some sessions** the model produces the textbook three-phase pattern (low pre-leak baseline, rise during leak, drop in recovery), with statistical significance p < 0.0001 (April 28 PM).
- **In other sessions** the model fires `leak_level=3` over 80% of the time during *no-leak* conditions.
- **One session (April 30 PM)** showed an unexplained false-lock event where the model abruptly transitioned to high confidence on **both nodes simultaneously** during a confirmed no-leak session, held the high state for ~50 minutes, then transitioned back to silence.

### Adaptation
- **Did not paper over the limitation.** The wiki and project documentation explicitly describes the model as "showing within-session signal in some configurations but not reliable across sessions."
- **Identified the April 30 PM false-lock event as a known unexplained failure mode**, not as a one-off anomaly to ignore.
- **The composite alarm design correctly suppressed the false alert** during the April 30 PM event because no threshold breach occurred alongside the spurious confidence spike. The cross-validation architecture proved its value in real time.
- **Specific future work items defined**: lock and version-control the model, root-cause the false-lock event, validate stability across sessions in identical configurations.

### Outcome
The model is not currently a production leak detector. It has produced statistically significant within-session evidence of leak detection capability, but the failure modes need to be understood before the system can be deployed. The composite alarm architecture is what protects the user from the model's instability in the meantime.

### Lesson
**Honest documentation of model failure modes is more valuable than overclaiming success.** A senior design project that says "the model works reliably" when the data shows otherwise will not survive Q&A. A project that says "here is exactly what works, here is exactly what doesn't, and here is what we'd do next" demonstrates engineering judgment.

---

## 6. CloudWatch Aggregation Hid the ML Behavior

### Challenge
The CloudWatch dashboard was the team's primary interface for monitoring data during testing. CloudWatch graphs metrics aggregated to **1-minute averages** by default. Looking at confidence_score on the dashboard showed smoothly varying minute-level averages — uninteresting and seemingly uncorrelated with leak state.

But the actual model behavior — the within-session three-phase pattern, the false-lock events, the per-second locking and releasing — happens at sub-minute resolution. **All of it was invisible at the dashboard's aggregation level.**

### Adaptation
- **Exported the full DynamoDB record** (~50,000 rows across 6 days, every ~2 seconds)
- **Analyzed in Python** with pandas and scipy.stats — phase-segmented statistics, rolling window analysis, Mann-Whitney U tests
- **Discovered the within-session ML signal** that the dashboard had hidden
- **Discovered the false-lock failure mode** that the dashboard had also hidden

### Outcome
The per-second analysis is what produced almost all of the most important findings in [Testing & Results](Testing-and-Results). Without it, the team would have either claimed the model worked (because the dashboard didn't show obvious failures) or claimed nothing worked (because the dashboard didn't show obvious successes either). Both would have been wrong.

### Lesson
**The dashboard you watch in production is not the same fidelity as the data you store.** Always preserve raw payloads even if you only graph aggregates. For any IoT or telemetry system: assume that real failure modes happen at higher time resolution than your default dashboard shows.

---

## 7. Coordination & Specialization

### Challenge
The team had four members across multiple disciplines (Engineering Management, Cybersecurity, Electrical Engineering). Specialization was necessary but created coordination overhead — architecture decisions made in one track sometimes affected the work of another track.

The specific instance that mattered most: the architectural change to "ML on every node" affected the cloud layer's design (the cloud now had to consume ML confidence as part of its alarm logic rather than acting as the primary detection layer). This was raised as a process item: architecture changes that affect cross-track work should be discussed across the team.

### Adaptation
- The new architecture was implemented and documented in both code and wiki
- The decision rationale was captured retroactively (see Section 4 above)
- For future teams: a lightweight architecture decision record (ADR) practice would catch these earlier

### Lesson
**Architecture is a team conversation, not a track decision.** Even small mid-project design changes can have significant downstream impact. Documenting the decision and its rationale — even after the fact — is better than letting it stay tribal knowledge.
