# Project Management

Project Enki was managed using GitHub's built-in project tools, following the methodology required by the CIS 4390 Capstone Project Guide.

---

## Project Board

Located at the [Projects tab](../../projects) of the repository.

**Kanban columns:**
- **Backlog** — proposed work, not yet committed
- **To Do** — committed for the current milestone
- **In Progress** — active work
- **In Review** — pull request open, awaiting review
- **Done** — merged to `develop`, milestone complete

**Custom fields:**
- **Priority** (0–3): how urgent
- **Size** (S, M, L, XL): how big
- **Story Points** (1, 3, 5, 7): effort estimate using a modified Fibonacci scale
- **Labels:** documentation, hardware, devops, backend, frontend, infrastructure

---

## Milestones

The project was organized into 5 milestones spanning the Spring 2026 semester:

| Milestone | Focus | Status |
|---|---|---|
| 1 — System Setup | Hardware procurement, AWS account setup, repo structure, ML framework selection | ✅ Complete |
| 2 — System Integration | Sensor + ESP32 wiring, MQTT pipeline, end-to-end first message | ✅ Complete |
| 3 — System Testing | Baseline characterization, leak stimulus testing, multi-node deployment | ✅ Complete |
| 4 — Refinement | Model retraining, threshold tuning, statistical analysis, dashboard polish | ✅ Complete |
| 5 — Documentation & Presentation | Wiki, final report, presentation, demo | 🟡 In Progress |

---

## Branching Strategy

The repository uses a professional Git Flow model:

- **`main`** — production-ready code only; protected branch
- **`develop`** — integration branch for completed features
- **`feature/<name>`** — feature branches off `develop`, merged via reviewed PR

Direct commits to `main` are forbidden. All code reaches `main` via PR from `develop` after a milestone is complete.

---

## Pull Request Workflow

1. Create a feature branch from `develop`
2. Implement the change against an open Issue
3. Open a PR back to `develop`, linking the Issue
4. Self-review the diff in GitHub
5. Request review from at least one teammate
6. Merge after approval; close the linked Issue

This produces a clean Git history where every change traces to a User Story and an Issue.

---

## Story Point Methodology

Story points were assigned per Issue using a modified Fibonacci scale:

| Points | Meaning |
|---|---|
| 1 | Very small, simple (typo fix, dependency bump) |
| 3 | Moderate, well-understood (add a CloudWatch metric, write a wiki page) |
| 5 | Large with some complexity (implement composite alarm logic, design Clam fixture) |
| 7 | Very large, multi-day (CDK stack initial deploy, ML model training pipeline) |

Issues estimated at higher than 7 were broken down into sub-Issues before being moved into a milestone.

---

## Individual Contribution Summary

Per the Capstone Project Guide, individual grades are weighted by completed Story Points:

> _Final Grade = Team Score × (Number of Team Members) × (Your Individual Contribution %)_

The summary table is maintained at the bottom of the [main README](../blob/main/README.md) and reflects only Issues moved to **Done**.

| Team Member | Total Story Points Completed | Contribution % |
|---|---|---|
| Moses Chavez | 123 | **34.6%** |
| Andres Varela | 93 | **26.1%** |
| Ethan Garcia | 95 | **26.7%** |
| Carolina Flores | 45 | **12.6%** |
| **Team Total** | 356 | **100.0%** |

---

## Cloud Track Story-Point Summary (Moses)

The cloud infrastructure track produced the following deliverables, each tracked as one or more Issues with assigned Story Points:

- AWS account setup with IAM least-privilege baseline
- AWS IoT Core provisioned with X.509 device certificates
- DynamoDB table configured (partition key + sort key + on-demand billing + PIT recovery)
- IoT Rules Engine routing MQTT → DynamoDB
- IoT Rules Engine routing MQTT → CloudWatch metrics (per-node via `${device_id}` substitution)
- IAM Roles for IoT → DynamoDB and IoT → CloudWatch
- End-to-end MQTT → IoT Core → DynamoDB pipeline tested
- SNS Topic with email subscription
- CloudWatch threshold alarms (5 channels per node)
- Composite alarms for ML × threshold cross-validation
- CloudWatch dashboard with per-node graphs and System Status widget
- AWS Backup vault with daily DynamoDB snapshots
- Device certificates migrated to AWS Secrets Manager
- Baseline characterization & threshold tuning across multiple test sessions
- Identification of leak stimulus methodology limitation
- Per-second statistical analysis (49,885 payloads, 8 sessions, 2 nodes)
- Multi-node validation analysis
- Composite-alarm correctness demonstration via `set-alarm-state`
- Infrastructure-as-Code refactor (entire stack in AWS CDK Python)
- README, wiki, project board structure
- This documentation

---

## Repository Structure

```
enki-leak-detection/
├── cloud_infrastructure/        # AWS CDK stack (Python)
│   ├── aws_backend_CDK/
│   │   ├── leak_detection_stack/
│   │   │   └── leak_detection_stack.py
│   │   ├── app.py
│   │   ├── cdk.json
│   │   └── requirements.txt
│   └── docs/
│       ├── Architecture.md
│       └── gathering_data.md
├── ml_training/                 # ML model training & dataset generation
│   ├── train_fusion_model.py
│   ├── generate_fake_dataset.py
│   ├── leak_fusion_model.tflite
│   ├── norm_mu.csv
│   └── norm_sigma.csv
├── pipe_nodes/                  # ESP32 firmware for fixed sensor nodes
├── handheld_device/             # ESP32 firmware for the Trident
├── end_user_concept/            # Homeowner-facing dashboard concept
├── wiki/                        # Wiki source files (mirrored on GitHub Wiki)
└── README.md
```

---

## Tools Used

| Tool | Purpose |
|---|---|
| GitHub Issues | Task tracking |
| GitHub Projects | Kanban board, story points, prioritization |
| GitHub Wiki | This documentation |
| GitHub Pull Requests | Code review workflow |
| GitHub Milestones | Phase grouping |
| AWS CLI / CloudShell | Stack interaction |
| AWS CDK CLI | Stack deployment |
| Python (pandas, scipy, matplotlib) | Statistical analysis of test data |
| Visual Studio Code | Primary development environment |
| draw.io | Architecture diagrams |
| Canva / PowerPoint | Final presentation deck |
