# Project Overview

## Problem Statement

Water leaks in commercial and institutional buildings cause significant financial and environmental loss — costing the U.S. an estimated **$6–7 billion annually** in wasted water and infrastructure damage. Many of these leaks go undetected for extended periods, resulting in mold remediation, structural repair, and operational disruption that compound the cost.

The leak detection market today is sharply bimodal:

- **Low-cost consumer products** (under $500) typically rely on simple wet-floor probes or single-sensor threshold alarms. They lack the intelligence to distinguish normal operating conditions from actual leaks and produce frequent false positives.
- **Industrial-grade systems** ($3,000+) offer multi-sensor fusion and professional monitoring but are financially inaccessible to small commercial operators, hospitals, schools, and many institutional facilities.

This leaves a significant gap in the **mid-tier price range (~$500–$3,000)** for facilities that need professional-grade leak detection but cannot justify enterprise pricing.

## Objectives

Project Enki was developed to address this gap with a hybrid system that combines:

1. **Distributed monitoring** — fixed sensor nodes that continuously stream data from key plumbing locations to a cloud backend, enabling real-time alerting.
2. **Handheld inspection** — a portable device that lets a technician perform on-demand spot-checks at any pipe, with no cloud connection required.
3. **Edge intelligence** — a TensorFlow Lite leak-classification model running directly on every ESP32, enabling sub-second inference without round-trips to the cloud.
4. **Cloud cross-validation** — a composite alarm architecture that combines the model's confidence score with rule-based threshold breaches, reducing false positives from either signal alone.
5. **Cost accessibility** — a target price point in the underserved mid-tier range, achieved through commodity hardware (ESP32, off-the-shelf MEMS sensors) and managed cloud services that eliminate custom server infrastructure.

## Scope

The Spring 2026 capstone scope focused on:

- **End-to-end working pipeline** from sensor through cloud to email alert
- **Two production-style sensor nodes** deployed simultaneously to demonstrate multi-node operation
- **One handheld prototype** running the same firmware as the fixed nodes (minus WiFi/cloud)
- **Statistical characterization** of the system across multiple test sessions and ground-truth conditions
- **Documentation of limitations** identified during testing, with specific evidence-backed paths forward

The scope explicitly did **not** include:

- Production manufacturing or enclosure tooling
- A homeowner-facing mobile app (a concept-stage UI prototype was developed separately)
- Long-term field deployment in a real building (test rig only)
- Validated leak-detection accuracy claims (see [Testing & Results](Testing-and-Results) for what was and was not validated)

## Deliverables

| Deliverable | Status |
|---|---|
| Functional distributed sensor nodes (×2) | ✅ Delivered |
| Handheld leak detection prototype | ✅ Delivered |
| Embedded firmware with edge ML inference | ✅ Delivered |
| AWS cloud backend (IoT, storage, alerting, dashboard) | ✅ Delivered |
| Infrastructure-as-Code (AWS CDK in Python) | ✅ Delivered |
| Multi-modal AI leak classification model | ✅ Delivered (with limitations — see [Machine Learning](Machine-Learning)) |
| Statistical analysis across 8+ test sessions | ✅ Delivered |
| Multi-node validation | ✅ Delivered |
| Same-pipe inter-node validation | ❌ Not run before stack teardown ([documented](Future-Work)) |
| Validated leak detection accuracy on this rig | ❌ Stimulus methodology limit ([documented](Challenges-and-Adaptations)) |

## Engineering Approach

The project was developed using a modular, multidisciplinary methodology:

- **Hardware track:** sensor selection, breadboarding, mounting fixture design, enclosure CAD, fabrication
- **Firmware track:** sensor drivers, signal processing, MQTT publishing, on-device ML inference
- **ML track:** training data generation, feature engineering, TFLite model training and quantization, embedded deployment
- **Cloud track:** AWS CDK stack, IoT certificate provisioning, data pipeline, alerting, dashboards
- **Integration & test track:** end-to-end testing, baseline characterization, leak stimulus testing, statistical analysis

These tracks ran in parallel for most of the semester and converged during the final testing phase.
