# Customer Discovery & Validation

> **Note:** Customer discovery, interview methodology, and Business Model Canvas (BMC) work is primarily Carolina Flores's contribution to the practicum. This page documents the project's relationship to that work and provides links to the underlying artifacts.

---

## Process Summary

Per the CIS 4390 Capstone Project Guide, the team conducted customer discovery interviews to validate (or invalidate) the team's initial hypotheses about who would buy a mid-tier leak detection system, what they would pay, and what their pain points actually are.

The team's interview log, BMC iterations, and pivot analysis are maintained in **Airtable** and embedded in this wiki section.

_(Carolina to embed Airtable links/screenshots here.)_

---

## Initial vs Validated Business Model Canvas

The original BMC was built from the team's pre-discovery hypotheses about the leak-detection market. After conducting 15+ interviews, several hypotheses changed.

_(Carolina to embed initial "Guess" BMC and final "Validated" BMC here, with a short narrative on what changed.)_

---

## Final Value Proposition

The final, validated value proposition crystallized after customer discovery. _(Carolina to fill in.)_

---

## Beachhead Market

The initial target customer segment for an MVP launch. _(Carolina to fill in based on validation findings.)_

---

## Why This Matters for the Engineering

The technical architecture choices documented elsewhere in this wiki — particularly the **target price point** in the underserved mid-tier gap, the **handheld + distributed split**, and the **on-device ML for offline use** — were informed by the customer discovery findings. Specifically:

- **Mid-tier price point** ($500–$3,000 gap identified by Carolina's market analysis) drove the choice of commodity hardware (ESP32, off-the-shelf MEMS sensors) over enterprise-grade industrial sensors
- **Handheld portability** (validated as a real pain point with maintenance teams who currently rely on visual inspection) drove the decision to ship a Trident in addition to fixed nodes
- **Offline operation requirement** (basements, mechanical rooms, remote facilities) drove the decision to run ML on-device rather than in the cloud

The customer discovery work, in other words, isn't decorative — it directly shaped the technical decisions documented in [Technical Architecture](Technical-Architecture).

---

## Source Materials

- **Airtable Interview Log** — _(link/embed)_
- **Initial BMC** — _(link/embed)_
- **Validated BMC** — _(link/embed)_
- **Hypothesis log** — _(link/embed)_
