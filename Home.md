# Project Enki — Hybrid Multi-Modal Leak Detection System

**ENGR 4380 — Senior Design 2 / CSEC 4390 — Practicum | Spring 2026**
**University of the Incarnate Word**
**Faculty Advisors:** Dr. Okan Caglayan, Dr. Gonzalo D. Parra

---

## Mission

Project Enki is a hybrid leak detection system that combines distributed pipe-mounted sensor nodes with a portable handheld inspection device. Every node — fixed or portable — runs a TensorFlow Lite leak-classification model directly on its ESP32 microcontroller. Fixed nodes additionally publish their data to AWS, where a cloud pipeline cross-validates the model's confidence score against threshold-based alarms before sending email alerts.

The system is designed to fill the underserved mid-tier market gap (~$500–$3,000) between consumer-grade leak alarms with limited intelligence and industrial-grade systems that are financially inaccessible to most facilities.

---

## Table of Contents

| Section | Contents |
|---|---|
| **[Project Overview](Project-Overview)** | Mission, problem statement, objectives, scope |
| **[Technical Architecture](Technical-Architecture)** | High-level architecture, data flow, system diagrams |
| **[Cloud Infrastructure](Cloud-Infrastructure)** | AWS services, data pipeline, infrastructure-as-code |
| **[Hardware & Sensors](Hardware-and-Sensors)** | Microcontroller, sensors, mounting, enclosure design |
| **[Machine Learning Pipeline](Machine-Learning)** | Edge inference, feature engineering, model deployment |
| **[Security Practices](Security-Practices)** | Authentication, authorization, secret handling |
| **[Testing & Results](Testing-and-Results)** | Test methodology, data findings, statistical analysis |
| **[Challenges & Adaptations](Challenges-and-Adaptations)** | What went wrong, how we adapted |
| **[Customer Discovery](Customer-Discovery)** | Interview findings, BMC evolution, validated value prop |
| **[Project Management](Project-Management)** | Milestones, story points, individual contributions |
| **[Future Work](Future-Work)** | Specific, evidence-backed next steps |

---

## Quick Links

- **GitHub Repository:** [`enki-leak-detection`](../../)
- **Project Board:** [GitHub Project](../../projects)
- **Issue Tracker:** [Issues](../../issues)
- **README:** [README.md](../blob/main/README.md)

---

## Team

| Name | Role | Major |
|---|---|---|
| Carolina Flores | Hardware Design & Documentation | Engineering Management |
| Moses Chavez | Cloud Infrastructure & DevOps | Cybersecurity |
| Andres Varela | Hardware & Sensor Integration | Electrical Engineering |
| Ethan Garcia | ML Model Development | Electrical Engineering |

---

## At a Glance

- **49,885 sensor data payloads** collected across **6 days** of testing
- **2 ESP32 nodes** running independently on different pipes
- **Multi-node validation:** node-01 and node-02 environmental readings agreed within **0.6% on moisture** and **0.1°C on temperature**
- **Statistically significant** within-session ML leak response demonstrated (p < 0.0001)
- **Composite cloud alarm** correctly suppressed a false alert during a recurring model failure mode
- **Entire infrastructure** deployed via AWS CDK in Python — reproducible across accounts
