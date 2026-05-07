# Security Practices

Security was integrated into Project Enki from the first commit, not bolted on afterwards. This page documents the security model across the device, cloud, and code layers.

---

## Threat Model

Project Enki is an IoT system: physical devices on the network communicating with cloud services. The credible threats are:

| Threat | Mitigation |
|---|---|
| Unauthorized device connecting to broker | mTLS — device must present a valid X.509 cert |
| Authorized device publishing to wrong topic | Per-device IoT policy scopes publish/subscribe |
| Compromised cloud service tampering with sensor data | Least-privilege IAM, per-service roles |
| Accidental credential leak via repository | Secrets in AWS Secrets Manager, not in git |
| Operator error in deployment | CDK parameterization keeps sensitive values out of source code |
| Long-lived credential abuse | IAM Roles (temporary credentials) over IAM Users |
| Single point of compromise affecting all devices | Per-device certificates and policies (no shared secrets) |

---

## Defense in Depth

The system applies security controls at three layers:

### Device Layer

- **Certificate-based mutual TLS (mTLS)** — Every device proves its identity using a unique X.509 certificate before any data is accepted. The IoT broker validates the cert against AWS IoT Core's certificate registry.
- **Scoped IoT policies** — Each device is bound to a policy that allows it to:
  - `iot:Connect` — only as the client whose name matches the device ID
  - `iot:Publish` — only to its own topic (`leaksensor/<device-id>/data`)
  - `iot:Subscribe` — only to its own topic filter

  A compromised node-01 cannot publish as node-02 or read from node-02's topic.

### Cloud Layer

- **IAM Roles over IAM Users** — Services (IoT Rules Engine, AWS Backup) assume temporary roles when they need to act on resources. No long-lived service credentials exist.
- **Per-service least privilege** — The IoT-to-DynamoDB role has only `dynamodb:PutItem` on the specific sensor table. The IoT-to-CloudWatch role has only `cloudwatch:PutMetricData` for the relevant namespace.
- **No root account usage** — All deployment and operations are performed by IAM users with scoped permissions, never the AWS root account.

### Code & Deployment Layer

- **Secrets in AWS Secrets Manager** — Device private keys, X.509 certificates, and the Amazon Root CA are stored as managed secrets. Deploy scripts retrieve them at provisioning time. None of these values exist in the repository.
- **CDK parameterization** — Certificate ARNs and the alert email are passed as `CfnParameter` values at deploy time. The CDK code itself contains no environment-specific values.
- **`.gitignore` excludes sensitive artifacts** — Local cert files, WiFi credentials, and CDK build outputs (`cdk.out/`) are never committed.

---

## How a Single Sensor Reading is Authenticated

A trace of one secure sensor publish:

1. **Firmware boots** — ESP32 loads the device certificate and private key from flash storage (provisioned during initial setup, never exposed during operation).
2. **TLS handshake** — Device opens a TLS connection to the AWS IoT Core endpoint on port 8883. During the handshake, the device presents its certificate.
3. **Mutual auth** — AWS IoT Core verifies the certificate against its registry. If the cert is registered and active, the connection is allowed. If revoked or unknown, the connection is rejected.
4. **MQTT CONNECT** — Device sends a CONNECT packet using its `client-id` (matching its device name). The IoT policy attached to the cert allows `iot:Connect` only if the client-id matches.
5. **PUBLISH** — Device publishes the JSON payload to `leaksensor/<device-id>/data`. The IoT policy allows publish only to that specific topic — attempts to publish elsewhere are rejected.
6. **Rule evaluation** — The IoT Rule's SQL filter accepts the message and routes it to DynamoDB and CloudWatch via the assumed-role mechanism (the rule itself has no long-lived credentials).
7. **Data at rest** — DynamoDB encrypts data at rest by default using AWS-managed keys.

At no point in this trace is a long-lived password or shared secret involved. Compromise of one device's certificate compromises only that device.

---

## Cloud Identity & Access Summary

```
IoT Rules Engine
    ├── assumes role IoTCoreDynamoWriteRole
    │       └── permission: dynamodb:PutItem on sensor table only
    └── assumes role IoTCoreSendMetricsToCloudWatch
            └── permission: cloudwatch:PutMetricData on Enki namespace

AWS Backup
    └── assumes role with permissions for DynamoDB snapshots only

Composite Alarms
    └── publish to SNS topic (no other actions permitted)

SNS Topic
    └── publishes to subscribed email addresses (no other targets)
```

Every arrow is a separate IAM role with a narrow, explicit set of permissions.

---

## Cybersecurity Practices Summary

For executive consumption (e.g., final presentation), the security model can be summarized in three plain-English categories:

| Category | What it means |
|---|---|
| **Identity & Access** | Limited admin access, role-based temporary credentials, scoped device permissions |
| **Authentication** | Each device proves its identity before connecting |
| **Secret Handling** | Credentials never hardcoded or stored with code |

---

## What's NOT in Scope

For honest framing, the security model deliberately does not currently address:

- **Firmware over-the-air (OTA) update signing** — A production system would require signed firmware to prevent malicious updates. Project Enki's firmware deployment is direct USB flash; OTA was out of scope.
- **Device-side secret encryption** — The device certificate and private key are stored unencrypted in ESP32 flash. A production system would use a secure element or encrypted partition.
- **Tamper detection** — No mechanism exists to detect physical tampering with a deployed Clam.
- **Audit logging beyond CloudWatch** — Security events are visible in CloudWatch and CloudTrail (default AWS behavior), but no structured audit log was implemented.
- **Vulnerability scanning of the firmware** — Static analysis and SBOM generation are typical for production IoT but were not part of the capstone scope.

These are reasonable production hardening steps documented for awareness, not failures of the current scope.

---

## Compliance Considerations

While the project does not target a specific compliance regime (HIPAA, PCI, SOC 2), the architecture is built on services that are individually compliant for those regimes:

- **IoT Core, DynamoDB, CloudWatch, SNS** — All HIPAA-eligible AWS services
- **TLS in transit** — Required by most modern compliance frameworks
- **Audit trail** — CloudTrail (default) records all API actions for the account

A production deployment in a regulated environment would build on this baseline rather than starting from scratch.
