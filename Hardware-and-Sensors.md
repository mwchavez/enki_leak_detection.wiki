# Hardware & Sensors

The hardware platform is centered on the **ESP32-S3** microcontroller, with three sensor modalities and shared firmware across both the fixed-node and handheld product lines.

> **Section ownership:** Hardware design and sensor integration is primarily the work of Andres Varela and Carolina Flores. This page documents the system from a cloud-integration perspective; for deeper electrical/mechanical detail, see the team's hardware documentation in the repository.

---

## Microcontroller

| Component | Choice | Rationale |
|---|---|---|
| MCU | ESP32-S3 | Dual-core, integrated WiFi/BLE, sufficient RAM for TFLite, low cost, broad community support |
| Power | Lithium-Ion 3.7V 2.2Ah (ICR18650) | Field-rechargeable; sufficient for multi-hour handheld inspection sessions |
| Display (handheld) | GME12864-11 0.96" OLED | Low power, high contrast for at-a-glance leak/no-leak verdict |

The ESP32-S3 was selected because it provides enough compute headroom to run the quantized TFLite model on-device while still managing WiFi, MQTT, and sensor I/O concurrently. Identical firmware runs on both fixed and handheld nodes.

---

## Sensors

The system fuses three independent modalities to reduce false positives that any single sensor would produce in isolation:

| Sensor | Modality | Interface | Output Range |
|---|---|---|---|
| **BME680** | Temperature, humidity, gas | I²C | 0–100% RH; -40 to +85 °C |
| **ADXL335** | 3-axis accelerometer (vibration) | Analog | ±3g full scale |
| **INMP441** | I²S MEMS microphone (acoustic) | I²S digital | 24-bit PCM at configurable sample rate |

### Why multi-modal?

A single sensor in isolation produces ambiguous signals:
- **Acoustic alone** can't distinguish a leak from external building noise
- **Vibration alone** can't distinguish a leak from someone closing a door nearby
- **Humidity alone** can't distinguish a leak from someone breathing on the sensor
- **Temperature alone** can't distinguish a leak from the HVAC system cycling

Combined, the four signals create a multi-dimensional fingerprint that the ML model can learn to recognize. See [Machine Learning Pipeline](Machine-Learning) for the feature engineering and classification details.

---

## Mounting: The Clam

For early testing, no fixed mounting solution existed for attaching sensors to pipes — an engineer had to physically hold the sensor package against the pipe for the duration of each test (typically 15–20 minutes). This introduced significant handling artifacts: body heat near the temperature sensor, hand movement on the accelerometer, breath on the humidity sensor, and repositioning shifts.

**The Clam** is a custom 3D-printed pipe-clamp fixture designed to:
- Securely attach the full sensor package to a pipe of typical residential/commercial diameter
- Hold sensors in consistent contact and orientation across sessions
- Allow non-destructive removal and re-deployment

Clams were fabricated and deployed on **April 22, 2026**. The impact on data quality was the **single biggest improvement of the project**:

| Channel | Pre-Clam | Post-Clam |
|---|---|---|
| Acoustic | 11k–30k spread, no clear pattern | Tight ~280-unit band around 28k |
| Vibration | Clipped at 0–256 range | Structured ~200-unit band around 700 |
| Moisture | Wide variance from hand contact | Reproducible across sessions (~50–53%) |
| Temperature | Affected by body heat | Reproducible across sessions (~24°C) |

See [Testing & Results §1.2](Testing-and-Results#sensor-mounting--resolved-april-22) for the full before/after analysis.

---

## Enclosure: The Trident

The handheld inspection device is named **Trident**. It packages the same ESP32 + sensors + battery as the fixed nodes, plus the OLED display, into an ergonomic CAD-designed enclosure that a technician can hold against a pipe for spot-checks.

Key design considerations:
- **Single-handed operation** — display visible while holding the device against a pipe
- **Sensor face flush against the pipe** — same contact geometry as the Clam-mounted fixed nodes
- **Power button + status LED** — minimal UI; verdict appears on the OLED
- **No network connection required** — fully offline operation by design

The Trident shares firmware with the fixed nodes minus the WiFi/MQTT publishing layer.

---

## Sensor Schema (Published to AWS)

Fixed nodes publish JSON payloads to the topic `leaksensor/<node-id>/data`:

```json
{
  "device_id": "node-01",
  "timestamp": 1745601234,
  "moisture": 50.4,
  "temperature": 24.3,
  "vibration": 714,
  "acoustic": 28482,
  "confidence_score": 0.23,
  "model_score": 0.21,
  "leak_level": 1,
  "led_color": "green"
}
```

| Field | Type | Description |
|---|---|---|
| `device_id` | String | Unique node identifier (DynamoDB partition key) |
| `timestamp` | Number | Unix epoch in seconds (DynamoDB sort key) |
| `moisture` | Number | Relative humidity / moisture percentage |
| `temperature` | Number | Ambient temperature in Celsius |
| `vibration` | Number | Vibration intensity (raw ADXL335 reading) |
| `acoustic` | Number | Acoustic intensity (raw INMP441-derived value) |
| `confidence_score` | Number | Smoothed ML leak confidence (0.0–1.0) — published to CloudWatch |
| `model_score` | Number | Raw model output before smoothing |
| `leak_level` | Number | Discrete classification 0–3 |
| `led_color` | String | Firmware-derived LED state |

### Open Schema Issues (Documented)

- **Acoustic and vibration are raw values, not calibrated units.** The original schema described `acoustic` as "Hz" and `vibration` as "g-force." In practice the firmware publishes raw I²S-derived intensity values (acoustic in the 27k–30k range) and raw ADXL335 reads (vibration in the 600–800 range). Schema and firmware should be reconciled in a future calibration pass — see [Future Work](Future-Work).
- **Sample rate.** The firmware nominally publishes at 1 Hz; in practice publishes land closer to 0.5 Hz (every ~2 seconds). This was acceptable for the testing window but should be characterized and documented for production.

---

## Bill of Materials (per node)

> Approximate; see team's procurement records for actuals.

| Item | Approx. Cost |
|---|---|
| ESP32-S3 dev board | $10 |
| BME680 breakout | $12 |
| ADXL335 breakout | $5 |
| INMP441 breakout | $4 |
| OLED display (handheld only) | $4 |
| Lithium-Ion 18650 battery + holder | $8 |
| Clam fixture (3D printed) | <$2 in filament |
| Wiring, headers, misc. | $5 |
| **Per-node total** | **~$50** |

This per-node BOM is what enables the system to target the underserved mid-tier market gap. Even with the inevitable enclosure tooling, supply margins, and software licensing costs of a real product, $50 in materials is several orders of magnitude cheaper than industrial-grade leak detection systems.

---

## Hardware Track Status

| Item | Status |
|---|---|
| Sensor data sheets compiled | ✅ |
| Bill of materials finalized | ✅ |
| ESP32 WiFi connection and MQTT data transfer tested | ✅ |
| Fixed pipe node prototype assembly | ✅ |
| Clam mounting fixtures fabricated and deployed | ✅ |
| Handheld device CAD design | ✅ |
| Handheld device assembly | ✅ |
| Sensor calibration pass (raw values → calibrated units) | ❌ Future Work |
| Multi-node hardware validation (same-pipe test) | ❌ Not run before teardown |
