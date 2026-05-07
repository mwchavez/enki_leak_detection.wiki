# Machine Learning Pipeline

The ML pipeline runs **on every ESP32** — both fixed nodes and the handheld device. This page describes the architecture, the inference pipeline, and the model behavior observed during testing.

> **Section ownership:** The ML model design, training, and embedded deployment is primarily the work of Ethan Garcia. This page documents the model from a system-integration perspective. For the training methodology and model architecture details, see the team's ML documentation in `ml_training/`.

---

## Architecture Decision: Edge Inference

Inference happens **at the device**, not in the cloud. The trained model is exported to TensorFlow Lite and deployed directly to the ESP32-S3, where it runs against live sensor data sub-second.

This was a deliberate architectural decision (the original architecture had only the handheld running ML, with fixed nodes streaming raw data to a cloud-side classifier). It was changed because:

- **The handheld must work offline** by definition — a technician inspecting a basement pipe cannot count on WiFi
- **Cloud round-trips add latency** — sub-second on-device inference beats network-dependent cloud inference
- **Edge inference scales for free** — no cloud compute cost regardless of node count
- **The cloud's role becomes cross-validation, not primary detection** — a stronger architecture (see [Cloud Infrastructure](Cloud-Infrastructure))

Trade-off: the cloud cannot retrain or correct the model in real-time. Model updates require a firmware push.

---

## Pipeline Overview

```
Raw Sensor Inputs  →  Signal Processing  →  Feature Extraction  →  13-Feature Vector  →  TFLite Model  →  Output
   • Acoustic           • Audio cleanup       • RMS, Peak Freq,     • Mean / std         • Quantized      • Leak / No Leak
   • Temperature        • FFT / freq          •   Centroid, Band     •   scaling          •   classifier   • LED + Serial
   • Humidity           • Sensor cleanup        Energy, ZCR          • Match training     • on ESP32       • confidence_score
   • Vibration                                • Environmental +       format                                • leak_level
                                                Vibration features
```

### Stage 1 — Raw Sensor Inputs

Four channels feeding the pipeline:
- **Acoustic** (INMP441 I²S microphone, 24-bit PCM samples)
- **Temperature, Humidity** (BME680 environmental sensor)
- **Vibration** (ADXL335 3-axis accelerometer, analog read)

### Stage 2 — Signal Processing

Raw waveforms are cleaned and prepared:
- Audio bandpass filtering and DC offset removal
- FFT for frequency-domain features
- Per-sensor noise filtering and outlier handling

### Stage 3 — Feature Extraction

The pipeline computes a **13-feature vector** combining:
- **Acoustic features:** RMS amplitude, peak frequency, spectral centroid, band energy, zero-crossing rate
- **Environmental features:** temperature, humidity, derived deltas
- **Vibration features:** RMS magnitude, axis-resolved values

### Stage 4 — Normalization

Features are standardized using the per-feature mean (`norm_mu.csv`) and standard deviation (`norm_sigma.csv`) computed from training data. This ensures the model receives inputs in the distribution it was trained on.

### Stage 5 — TFLite Inference

The quantized TensorFlow Lite model runs on the ESP32, producing:
- **`model_score`** — raw probability output (0.0–1.0)
- **`confidence_score`** — smoothed/derived score sent to the cloud
- **`leak_level`** — discrete bin (0–3) used to drive the on-device LED color

### Stage 6 — Output

| Output | Use |
|---|---|
| LED color | Visual indicator on Clam / Trident |
| OLED display (handheld) | "Leak" / "No Leak" verdict |
| Serial output | Debug log |
| MQTT payload (fixed nodes only) | Sent to cloud as part of sensor JSON |

---

## What Gets Sent to the Cloud

Fixed nodes publish **all five values** (the four raw sensors plus `confidence_score`) plus the additional ML state (`model_score`, `leak_level`, `led_color`) on every payload. The cloud uses `confidence_score` for its alarm; the others are stored in DynamoDB for offline analysis.

This separation is intentional. The lightweight, smoothed `confidence_score` is what the cloud reasons over (with a threshold alarm at 0.2 — see [Cloud Infrastructure](Cloud-Infrastructure#per-channel-threshold-alarms)). The raw `model_score` and discrete `leak_level` are richer signals available for retrospective analysis, but they are not used to drive alerts.

---

## Cross-Validation in the Cloud

The model alone is not the leak-detection mechanism. The composite alarm requires **agreement between two independent signals**:

1. **A rule-based threshold breach** on at least one of the four raw sensor channels (moisture / temperature / acoustic / vibration)
2. **An ML confidence breach** above the configured threshold

Both must be in ALARM state simultaneously for the composite alarm to fire SNS. This is the **"both signals agree"** logic — a real leak should produce both anomalous sensor readings *and* a model prediction of "leak." If only one fires, the system stays silent.

This design is what ultimately suppressed a real false-alert opportunity during testing — see [Testing & Results §Composite Alarm Correctness](Testing-and-Results#composite-alarm-correctness-event-april-30-pm).

---

## Observed Model Behavior

Per-second analysis of model output across **8 documented test sessions** revealed a complex and honest picture:

### Within-session, the model can detect leaks

In the **April 28 PM** session, the model showed the textbook three-phase pattern of a working classifier:

| Phase | Ground Truth | `leak_level=3` rate | Mean confidence |
|---|---|---|---|
| Pre-leak | NO LEAK | 23.6% | 0.028 |
| Leak window | LEAK | 32.8% | 0.036 |
| Recovery | NO LEAK | 7.0% | 0.006 |

Statistically significant rise during the leak (Mann-Whitney U, p < 0.0001) and a sharp drop in recovery — meaning the model was **more confident there was no leak after the stimulus ended than before it started**.

The April 27 session showed a similar (and stronger) pattern: 49% pre-leak → 78% during leak → 58% recovery, with the model "locking on" approximately 2 minutes after the valve opened.

### Across sessions, the model is inconsistent

The same per-second analysis applied to other sessions reveals that the model's **baseline behavior changes dramatically between sessions** in ways that do not track ground truth:

- **April 22** sessions (NO LEAK): model fired `leak_level=3` over 80% of the time
- **April 28 morning** session (NO LEAK): model fired 91% of the time
- **April 30 PM** session (NO LEAK): model abruptly transitioned from `confidence_score = 0` to `confidence_score > 0.9` at minute 5, held the high state for ~50 minutes, then transitioned back to silence — on **both nodes simultaneously**, with no environmental trigger that explains it

This **April 30 PM "false-lock" event** is the clearest counter-evidence to the model being a reliable detector. See [Testing & Results §2.3](Testing-and-Results#23-ml-model-behavior--per-second-analysis) for the full data.

### Honest interpretation

The model demonstrates within-session signal in some configurations but is not reliable across sessions. It exhibits a recurring failure mode (extended false-lock events) that is not yet root-caused. Production deployment requires:

1. **Locked, version-controlled model** evaluated against held-out per-session test data
2. **Root cause analysis of the April 30 PM false-lock event**
3. **Stability validation** across multiple sessions in identical configurations

These items are tracked in [Future Work](Future-Work).

---

## Why CloudWatch Couldn't See This

CloudWatch dashboards aggregate metrics into 1-minute averages. The model produces per-2-second behavior that is invisible at minute-level aggregation:

- **Within-session signal** — confidence spikes lasting 5–10 seconds get averaged into noise
- **False-lock events** — the dramatic transition from 0 → 0.9 over ~30 seconds shows up as a smooth ramp at minute resolution

The per-second findings only emerged after exporting the full DynamoDB record (49,885 rows across 6 days) and analyzing in Python with pandas and scipy.stats:

- **Phase-segmented statistics** (pre-leak / leak / post-leak per session)
- **Mann-Whitney U tests** for distributional differences
- **Rolling window analysis** for `leak_level=3` proportion over time

This is a useful lesson for any IoT analytics: **the dashboard you watch in production is not the same fidelity as the data you store**. Always preserve raw payloads even if you only graph aggregates.

---

## Files

The trained model and normalization parameters live in `ml_training/`:

- `leak_fusion_model.tflite` — the deployed quantized model
- `norm_mu.csv` — per-feature means used for input normalization
- `norm_sigma.csv` — per-feature standard deviations
- `train_fusion_model.py` — training pipeline
- `generate_fake_dataset.py` — synthetic data generator used for early development

For the full training methodology, see the team's ML documentation in that directory.
