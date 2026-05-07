# Future Work

This is not a generic "things we'd do with more time" list. Every item below is **evidence-backed** by data the team collected during testing and tied to a specific limitation or opportunity surfaced in [Testing & Results](Testing-and-Results) or [Challenges & Adaptations](Challenges-and-Adaptations).

Items are ordered by impact priority.

---

## 1. Lock and Version-Control the ML Model

**Why:** The model behaves differently across sessions in ways that don't track with ground truth (see [Testing §2.3](Testing-and-Results#23-ml-model-behavior--per-second-analysis)). The April 30 PM false-lock event — where the model spuriously fired for ~50 minutes during a confirmed no-leak session, on both nodes simultaneously — is a specific known unexplained failure mode.

**Specific actions:**
- Lock a single trained model version
- Evaluate against held-out per-session test data
- Version-control the deployed `.tflite` file (with cryptographic hash matching firmware reports)
- **Root-cause the April 30 PM false-lock event** before any production deployment

**Why this is #1:** The cloud architecture, sensors, mounting, and infrastructure all behave correctly. The unresolved variable is the model itself.

---

## 2. Develop a Leak Stimulus Method That Actually Exercises Sensor Detection

**Why:** Across three timestamped leak tests, the bleed-valve stimulus did not produce the conditions the sensors are positioned to detect (see [Challenges §3](Challenges-and-Adaptations#3-leak-stimulus-methodology)). Sensors clamped to a dry pipe exterior cannot detect a leak that exits cleanly into a contained bucket.

**Specific actions:**

Test protocols that exercise real leak detection conditions:
- **Spray water directly on a pipe near a clamped sensor** — tests the moisture channel against actual external water
- **Briefly stop the circulation motor mid-test** — tests acoustic/vibration response to flow disruption
- **Open the bleed valve much wider** — produces flow disruption detectable in the rest of the rig
- **Heat the bleed water** — tests the temperature channel against thermal flow change

Each protocol exercises a different sensor modality. A real production leak in a building is closer to the first scenario (water escaping near a fitting onto surrounding material) than to the contained bleed-valve.

---

## 3. Move from Absolute Thresholds to Rate-of-Change and Variance Alarms

**Why:** Long-session data (April 28 PM, April 30 PM) showed that environmental drift can exceed absolute thresholds without any leak being present. Temperature climbed above the 26°C threshold purely from the room warming up, with no leak. Moisture variance shifts during anomalies even when the mean does not.

**Specific actions:**
- Use CloudWatch Metric Math `RATE()` for derivative alarms ("temperature rising at >0.5°C/min for 3 consecutive periods")
- Use `STDDEV()` over rolling windows for variance shift detection
- Investigate **CloudWatch Anomaly Detection** as a managed alternative — it learns each metric's normal pattern and alarms on deviations, automatically handling drift

**Trade-off:** more complex alarm definitions, but they handle environmental drift natively without requiring threshold tuning per deployment site.

---

## 4. Same-Pipe Multi-Node Validation

**Why:** Dr. Caglayan recommended deploying both nodes on the **identical pipe** to isolate inter-node sensor variation from inter-pipe variation. April 30 demonstrated that two nodes on **different pipes** in the same room produce environmental readings agreeing within 0.6%, but inter-node consistency on the same pipe was not directly tested.

**Specific actions:**
- Clamp both nodes to the same pipe section, ~1 foot apart
- Run baseline + leak + recovery sequence with timestamped boundaries
- Quantify inter-node agreement on each channel
- Determine whether residual variance is sensor-to-sensor or pipe-position-related

**Status:** Not run before stack teardown due to time constraints. This is the cleanest remaining validation experiment.

---

## 5. Deploy in a Realistic Environment

**Why:** The current test rig is dominated by a co-located circulation motor that masks acoustic and vibration signal. In a building plumbing run with longer pipes and no co-located motor, these channels would have usable signal-to-noise ratios.

**Specific actions:**
- Identify a building location with accessible pipes, no nearby pumps, and varied temperature/humidity conditions
- Deploy 2–3 nodes for an extended baseline period (weeks)
- Characterize per-node baselines in the new environment
- Introduce controlled leak stimulus per Section 2

**Why this matters for the project's claims:** The acoustic and vibration channels are part of the multi-modal fusion story. Until they're validated in an environment where they can produce signal, the system's full multi-modal value isn't demonstrated.

---

## 6. Baseline Subtraction for Motor Noise

**Why:** Even on the current rig, the motor-dominated channels could potentially be improved by characterizing the motor's vibration/acoustic signature during known no-leak conditions and subtracting that baseline from live readings.

**Specific actions:**
- Offline prototype in Python against existing DynamoDB data
- Compute per-frequency-band motor signature
- Subtract from live readings — see if leak-window data shows residual signal that absolute readings hide
- If viable offline, port to firmware

This was proposed mid-project but not adopted. The full DynamoDB export is preserved and would support an offline prototype.

---

## 7. Sensor Calibration Pass

**Why:** Acoustic and vibration values are currently published as raw I²S-derived intensity (acoustic) and raw ADXL335 reads (vibration), not as calibrated Hz / g-force units. The original schema described them as calibrated units.

**Specific actions:**
- Calibrate the INMP441 against a known sound pressure source; produce dB SPL values
- Calibrate the ADXL335 against a known vibration source (or use published g-conversion); produce g-force values
- Update the firmware to publish calibrated values
- Update the schema documentation to match

**Impact:** Modest, but improves cross-deployment comparability and makes the schema documentation accurate.

---

## 8. Publish `leak_level` as a CloudWatch Metric

**Why:** Per-second analysis showed that the rolling proportion of `leak_level=3` is a **more sensitive within-session detector** than averaged `confidence_score` (see [Testing §2.3](Testing-and-Results#23-ml-model-behavior--per-second-analysis)). Currently `leak_level` is stored in DynamoDB but not published as a CloudWatch metric.

**Specific actions:**
- Add `leak_level` to the IoT Rule's CloudWatch metric outputs
- Define a new alarm based on rolling proportion-of-time-at-level-3
- Test whether this produces cleaner alarm signals than averaged `confidence_score`

**Why deferred:** The model's cross-session instability means this metric inherits the same reliability problems. Worth implementing once the model is stable enough to make the additional fidelity useful.

---

## 9. End-User Web Dashboard

**Why:** The current CloudWatch dashboard is engineering-facing (raw metric graphs, alarm status). A homeowner-facing concept-stage UI was prototyped in Google AI Studio but not connected to live data.

**Specific actions:**
- Build a static-site frontend reading DynamoDB via AWS API Gateway + Lambda (or AppSync for GraphQL)
- Plain-English status ("Your home is being monitored — no leaks detected")
- Alert history with timestamps and resolutions
- Per-room or per-fixture node naming

**Why deferred:** Not required for the practicum scope and would need product-development cycles, not engineering hours.

---

## 10. Production Hardening of the Firmware

A grouped set of items that would be required for production but were out of scope:

- Signed firmware with OTA update capability
- Secure storage of device certificates (encrypted partition or secure element)
- Sensor warm-up state (3–5 minute stabilization period before inference begins, especially on the handheld where the device may have been off in cold storage)
- Watchdog timer + crash recovery
- Battery monitoring and low-power modes for the handheld
