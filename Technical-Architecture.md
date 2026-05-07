# Technical Architecture

## High-Level System Architecture

Project Enki uses a hybrid architecture combining edge intelligence with cloud cross-validation.

```
┌──────────────────────────────────────────────────────┐  ┌──────────────────────────────┐
│      DISTRIBUTED MONITORING (Fixed Nodes)            │  │  HANDHELD INSPECTION         │
│                                                      │  │                              │
│   Fixed Sensor Nodes (ESP32-S3)                      │  │   Handheld Device (ESP32-S3) │
│   [BME680] [ADXL335] [INMP441]                       │  │   [BME680] [ADXL335] [INMP441]│
│            │                                         │  │            │                 │
│            │  On-device TFLite inference             │  │            │  TFLite inference│
│            │  → 4 sensor values + confidence_score   │  │            ▼                 │
│            │                                         │  │      OLED Display:            │
│            │  MQTT over TLS (port 8883)              │  │      "Leak" / "No Leak"       │
│            ▼                                         │  │                              │
│      AWS IoT Core (MQTT broker + Rules Engine)       │  │   No WiFi, no cloud          │
│            │                                         │  │   Fully offline operation    │
│            ├──────────────────────┐                  │  │                              │
│            ▼                      ▼                  │  └──────────────────────────────┘
│       DynamoDB              CloudWatch Metrics       │
│   (Historical record)       (per-node, 5 metrics)    │
│                                   │                  │
│                                   │  Per-node alarms │
│                                   ▼                  │
│            ┌─────────────────────────────────────┐   │
│            │       Composite Alarm               │   │
│            │  (any threshold) AND (confidence)   │   │
│            └─────────────────────────────────────┘   │
│                                   │                  │
│                                   ▼                  │
│                          SNS → Email Alert           │
│                                                      │
└──────────────────────────────────────────────────────┘
```

The two product lines share **identical firmware and ML inference logic** but differ in their output path. Fixed nodes push data to the cloud for fleet-wide monitoring and cross-validation. The handheld renders verdicts locally for spot-checks where no infrastructure exists.

## Architectural Principles

### 1. Edge Inference, Cloud Validation

Every ESP32 — fixed or handheld — runs the TFLite model locally. This was a deliberate design decision made partway through development (see [Challenges & Adaptations](Challenges-and-Adaptations)). Running inference at the edge:

- Eliminates network latency for handheld use (the device works in basements, mechanical rooms, anywhere there's no WiFi)
- Provides a fast first-look verdict at the source
- Lets the cloud focus on **cross-validation** rather than primary detection

The cloud doesn't try to detect leaks from raw sensor values alone. It evaluates whether the model's confidence aligns with rule-based threshold breaches before alerting. This composite check reduces false positives that either signal would produce alone.

### 2. Multi-Modal Sensor Fusion

A single sensor in isolation produces noisy, ambiguous signals — a hot pipe could be a leak or just hot water; a vibration spike could be a leak or someone closing a door. The system fuses four independent modalities:

| Modality | Sensor | What it captures |
|---|---|---|
| Acoustic | INMP441 (I2S MEMS mic) | Sound signatures of escaping water |
| Vibration | ADXL335 (3-axis accel) | Pipe wall vibration anomalies |
| Temperature | BME680 | Pipe-surface or ambient temperature changes |
| Humidity | BME680 | Local moisture rise from escaping water |

The on-device model fuses these into a 13-feature vector, normalized and fed to a TensorFlow Lite classifier. See [Machine Learning Pipeline](Machine-Learning) for details.

### 3. Infrastructure as Code

The entire AWS backend is defined in a single Python file using AWS CDK. There is no manual console setup. Any team member can deploy the full stack to a fresh AWS account with one command:

```bash
cdk deploy --parameters AlertEmail=<you@example.com> ...
```

This makes the cloud architecture **reproducible, version-controlled, and auditable** — the same engineering practices applied to application code apply to infrastructure.

See [Cloud Infrastructure](Cloud-Infrastructure) for the full CDK breakdown.

### 4. Defense in Depth (Security)

Security was built in from the first commit, not bolted on later. Every device authenticates with a unique X.509 certificate (mTLS). IoT policies are scoped per-device — node-01 can only publish to `leaksensor/node-01/data`, never to another node's topic. Service permissions follow least privilege. Secrets live in AWS Secrets Manager, never in git.

See [Security Practices](Security-Practices) for the full security model.

### 5. Per-Node Scaling Built In

The CDK stack accepts a list of node names and generates the corresponding IoT Things, certificates attachments, policies, CloudWatch metrics, alarms, and dashboard widgets in a single loop. Adding a third or thirtieth node is a one-line change to the node-name list — no infrastructure rewrite required.

## Data Flow

A single sensor reading travels through this path:

1. **Sensor** — BME680, ADXL335, or INMP441 produces a raw value (every few milliseconds).
2. **Firmware** — ESP32 batches samples, computes features, runs TFLite inference, builds a JSON payload.
3. **MQTT** — Payload published over TLS to topic `leaksensor/<node-id>/data` at ~1 Hz.
4. **AWS IoT Core** — mTLS-authenticated, payload accepted only from the matching device certificate.
5. **IoT Rules Engine** — Single rule routes the payload to two destinations in parallel:
   - **DynamoDB** — full historical record (every payload, every field)
   - **CloudWatch Metrics** — five metrics per node (moisture, temperature, vibration, acoustic, confidence_score), tagged with `device_id`
6. **Per-node alarms** — Each metric has its own threshold alarm. Alarms require 3 consecutive periods of breach before firing (filters transient spikes).
7. **Composite alarm** — Per-node logical rule: `(any single-channel threshold breach) AND (confidence score breach)`.
8. **SNS Topic** — Composite alarm in ALARM state triggers a publish to the SNS topic.
9. **Email** — Subscribed email addresses receive an alert with the alarm name, time, and reason.

End-to-end latency from sensor reading to email is dominated by the alarm evaluation periods (~3 minutes by design — could be tuned tighter for production).

## Node Identity Model

Each fixed node is registered as an **IoT Thing** in AWS IoT Core with a unique identifier (e.g., `node-01`, `node-02`). The Thing is bound to:

- A unique X.509 certificate (private key never leaves the device)
- A scoped IoT policy (can only publish to its own topic)
- A namespaced MQTT topic (`leaksensor/<node-id>/data`)

The cloud uses `${device_id}` template substitution in the IoT Rule to automatically tag CloudWatch metrics by node, so per-node graphs and alarms are generated without per-node code.

## Why This Architecture

The combination of edge inference + cloud cross-validation + multi-modal fusion was chosen because no single layer can solve the problem alone:

- **Edge alone** can't share data with operators or scale across a building
- **Cloud alone** can't function during network outages and adds round-trip latency
- **Single-sensor thresholds alone** produce too many false positives in real environments
- **ML alone** is opaque, hard to debug, and prone to silent failure modes

Combining them creates a system where each layer covers the others' weaknesses: ML provides intelligence, thresholds provide explainability, edge provides resilience, cloud provides scalability and visibility.

For a deeper look at how each layer is implemented, see [Cloud Infrastructure](Cloud-Infrastructure), [Machine Learning Pipeline](Machine-Learning), and [Hardware & Sensors](Hardware-and-Sensors).
