# Cloud Infrastructure

The cloud backend for Project Enki is built entirely on Amazon Web Services and defined as code using the AWS Cloud Development Kit (CDK) in Python. The entire stack — IoT, storage, metrics, alarms, dashboards, backups, IAM, security — lives in a single deployable Python file and can be brought up in a fresh AWS account in minutes.

This page documents what the cloud layer does, what services were chosen and why, and how the data pipeline behaves under load.

---

## Services in Use

| Service | Role | Why this service |
|---|---|---|
| **IoT Core** | MQTT broker and device gateway | Managed mTLS-based broker; eliminates the need to run and harden custom MQTT infrastructure |
| **IoT Rules Engine** | Routes incoming messages to downstream services | SQL-like rule language; one rule serves any number of nodes via `${device_id}` substitution |
| **DynamoDB** | Long-term storage for all sensor payloads | NoSQL with on-demand scaling, single-digit millisecond writes, point-in-time backup support |
| **CloudWatch Metrics** | Time-series data per node, per channel | Native AWS metric store; metrics published directly from IoT Rule, no custom processing code |
| **CloudWatch Alarms** | Per-channel anomaly detection bounds | Built-in support for evaluation periods, statistical functions, and composite logic |
| **Composite Alarms** | Cross-validation of threshold breaches with ML confidence | Logical AND/OR over multiple metric alarms — the actual "leak detected" decision point |
| **SNS** | Email alerts to operators | Pub/sub model decouples alert delivery from detection logic; trivial to add SMS or webhook subscriptions |
| **IAM** | Service permissions and trust boundaries | Roles assumed temporarily by IoT, no long-lived credentials anywhere |
| **Secrets Manager** | Device certificate storage | Private keys and CA cert stored as secrets, retrieved by deploy scripts; never in git |
| **AWS Backup** | Automated DynamoDB snapshots | Daily backups with 7-day retention, protects against accidental table changes |
| **AWS CDK** | Infrastructure as Code | Entire stack in Python; reproducible, version-controlled, parameterized per environment |

---

## Data Pipeline

A complete trace of one sensor payload through the cloud:

```
ESP32  ──MQTT/TLS──▶  IoT Core  ──IoT Rule──▶  ┌─▶  DynamoDB  (full record)
                                                │
                                                └─▶  CloudWatch  (5 metrics × N nodes)
                                                          │
                                                          ▼
                                                Per-channel alarms
                                                          │
                                                          ▼
                                                 Composite Alarm  ── ALARM ──▶  SNS  ──▶  Email
```

Throughput observed during testing: **~50,000 payloads** ingested across 6 days from 2 simultaneous nodes, with no dropped messages and no pipeline downtime.

---

## DynamoDB Schema

| Field | Type | Role |
|---|---|---|
| `device_id` | String | **Partition key** — natural fanout across nodes |
| `timestamp` | Number | **Sort key** — Unix epoch seconds, enables time-range queries per node |
| `moisture` | Number | Relative humidity (%) |
| `temperature` | Number | Celsius |
| `vibration` | Number | Raw ADXL335 reading |
| `acoustic` | Number | Raw INMP441 intensity |
| `confidence_score` | Number | ML model confidence (0.0–1.0) |
| `model_score` | Number | Raw model output (separate from smoothed `confidence_score`) |
| `leak_level` | Number | Discrete model classification (0–3) |
| `led_color` | String | Firmware-derived display state |

The choice of `device_id` as partition key and `timestamp` as sort key produces:
- **Even write distribution** across the table (each node writes to its own partition)
- **Efficient time-range queries** for any single device's history
- **Natural support for new nodes** — no schema changes to add a third or thirtieth device

The table runs on **on-demand billing** — charges scale with actual usage rather than provisioned capacity. Combined with **point-in-time recovery** (35-day rolling window) and **AWS Backup** (daily snapshots, 7-day retention), the storage layer is both economical and durable.

---

## IoT Rules Engine

A single SQL-like rule handles all sensor traffic:

```sql
SELECT * FROM 'leaksensor/+/data'
```

The `+` wildcard matches any node ID, so the same rule serves `leaksensor/node-01/data`, `leaksensor/node-02/data`, and any future node without a code change.

The rule has **two parallel actions** on every payload:

1. **DynamoDB v2 action** — writes the entire JSON payload as a row, mapping JSON fields to table columns automatically
2. **CloudWatch Metric actions** (×5) — publishes each numeric field as its own metric, with `${device_id}` substitution in the metric name so per-node metrics emerge automatically

This design has two important properties:

- **Zero custom processing code.** No Lambda functions, no message brokers, no custom services — the IoT Rules Engine handles routing declaratively.
- **Per-node scaling for free.** A new node generates new metrics automatically because of the `${device_id}` template; the dashboard and alarm code (in CDK) loops over the node list and provisions matching widgets.

---

## Alarms

### Per-Channel Threshold Alarms

Each node has five threshold alarms, one per metric:

| Channel | Threshold | Notes |
|---|---|---|
| Moisture | `> 55 %` | Above any observed baseline; will catch direct water exposure |
| Temperature | `> 26 °C` | Above baseline; environmental drift may exceed in long sessions ([documented](Future-Work)) |
| Acoustic | `> 29,500` (raw) | Above any observed baseline |
| Vibration | `> 900` (raw) | Above any observed baseline |
| Confidence Score | `≥ 0.2` | Lowered from initial 0.5 based on per-second analysis showing real leak responses peak near 0.3 |

All alarms require **3 consecutive evaluation periods** in ALARM state before firing. This filters out transient single-period spikes (e.g., the moment someone touches a sensor).

These thresholds are **anomaly-detection bounds**, not validated leak-separation bounds — see [Testing & Results](Testing-and-Results) for the methodology behind these values and the limits of what they can claim.

### Composite Alarms

Per-node composite alarm fires when:

```
(any single-channel threshold alarm in ALARM)  AND  (confidence score alarm in ALARM)
```

This cross-validation is the **actual leak-detection mechanism**. Single-channel breaches alone do not trigger SNS. Confidence breaches alone do not trigger SNS. Both signals must agree.

This design correctly suppressed a real false-alert opportunity during testing — see [Testing & Results](Testing-and-Results#composite-alarm-correctness-event-april-30-pm).

### SNS Email Delivery

The composite alarm has SNS as its alarm action. SNS publishes to a topic with email subscriptions; subscribers receive the alert with the alarm name, time, and reason embedded in the message body.

To add additional recipients (text message, webhook, additional emails), subscribe them to the SNS topic — the rest of the pipeline is unchanged.

---

## CloudWatch Dashboard

A single dashboard, `Leak_Detection_Dashboard`, displays:

- **System Status widget** — Composite alarm state for each node, color-coded (green/red)
- **Per-node graph widgets** — One row of four graphs per node (moisture, temperature, acoustic, vibration), each with the live data stream

The dashboard is generated in CDK by looping over the node list and adding widgets for each. Adding a new node automatically generates its dashboard row.

---

## AWS CDK Stack

The entire backend is defined in `cloud_infrastructure/aws_backend_CDK/leak_detection_stack.py`. Key parameters:

- **`node_names: list[str]`** — passed to the stack constructor; controls the number of IoT Things, certificates, policies, metrics, alarms, and dashboard widgets
- **`CertArn<NodeName>`** (CfnParameter, one per node) — ARN of the pre-provisioned X.509 certificate
- **`AlertEmail`** (CfnParameter) — recipient address for SNS subscription

Deploying the stack:

```bash
cdk deploy \
  --parameters CertArnNode-01=<arn> \
  --parameters CertArnNode-02=<arn> \
  --parameters AlertEmail=<you@example.com>
```

CDK synthesizes a CloudFormation template, validates dependencies, and provisions all resources in the correct order. Resource naming uses CloudFormation's auto-generated suffixes for uniqueness (e.g., `LeakDetectionPracticumStack-AlarmforHighMoisturenode01<HASH>`).

### Why CDK over Terraform or raw CloudFormation

CDK was selected over alternatives because:

- **First-class Python** — same language as the rest of the project's tooling
- **Higher-level abstractions** — `dynamodb.TableV2`, `cloudwatch.CompositeAlarm`, `backup.BackupPlan` encapsulate sensible defaults
- **Type safety in the IDE** — autocomplete and inline documentation reduce time spent in AWS docs
- **No state file to manage** — CloudFormation handles state on the AWS side, eliminating the Terraform state-management burden
- **Native to AWS** — first-party tool with the latest service support

---

## Cost Profile

The stack runs almost entirely on consumption-based pricing:

- **IoT Core:** ~$1 per million messages (well under $1 for the entire test period)
- **DynamoDB on-demand:** ~$1.25 per million writes (the test period generated ~50K writes — pennies)
- **CloudWatch Metrics:** $0.30 per metric per month (10 metrics × ~$3/mo)
- **SNS:** $0.50 per million publishes + first 1000 emails free
- **AWS Backup:** snapshot storage at ~$0.05/GB/mo

Total monthly cost during active testing was under **$10**. Production deployment for a single building with 10 nodes would scale linearly to ~$30–50/mo — well within the target price point for the mid-tier market gap.

---

## Reproducibility

A new team member with AWS credentials and the repository can deploy the entire system in under 15 minutes:

```bash
git clone https://github.com/mwchavez/enki-leak-detection.git
cd enki-leak-detection/cloud_infrastructure/aws_backend_CDK
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
cdk bootstrap aws://<ACCOUNT_ID>/us-east-2  # one-time per account/region
cdk deploy --parameters AlertEmail=<email> --parameters CertArn<Node>=<arn>
```

The certificate provisioning step (creating IoT Things and downloading X.509 certs) is documented separately in `cloud_infrastructure/docs/`.

---

## What the Cloud Layer Does NOT Do

It is worth being explicit about scope:

- **The cloud does not run the ML model.** Inference happens on the ESP32; the cloud receives the verdict.
- **The cloud does not store raw audio or vibration waveforms.** Only the per-payload aggregated values are stored, keeping costs and data volumes manageable.
- **The cloud does not process video or images.** The system is sensor-based, not vision-based.
- **The cloud does not maintain user accounts or authentication for human operators.** Email subscribers receive alerts; there is no web app login. A future homeowner-facing dashboard (concept-stage) would add this.

For the architectural rationale behind these choices, see [Technical Architecture](Technical-Architecture).
