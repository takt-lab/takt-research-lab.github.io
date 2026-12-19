---
title: "Zero-CPU CAN / CAN-FD: Hardware Offload & Bus Security"
description: "Deterministic Routing (CRE/DRE) and Hardware Telemetry (IDMU)"
keywords:
- "AURIX TC4Dx"
- "CAN"
- "CAN FD"
- "CRE"
- "DRE"
- "DMA"
- "MPU"
- "RTD"
- "IDMU"
- "ZERO-CPU"
- "BUS SECURITY"
- "HARDWARE OFFLOAD"
- "ISO 26262"
about:
- "AURIX TC4Dx"
- "CAN"
- "CAN FD"
- "CRE"
- "DRE"
- "IDMU"
- "ZERO-CPU"
- "BUS SECURITY"
- "HARDWARE OFFLOAD"
mentions:
- "AURIX TC4Dx"
- "ISO 26262"
date: 2026-12-18
draft: false
summary: "Zero-ISR CAN/CAN-FD routing via CRE and DRE on AURIX™ TC4Dx, paired with in-path IDMU bus security telemetry."
cover:
  image: "cover.svg"
  alt: "Deterministic CRE/DRE hardware routing and IDMU security telemetry pipeline on AURIX TC4Dx"
  relative: true
  hiddenInSingle: true
---

**Deterministic Routing ({{< term tip="CAN Routing Engine" >}}CRE{{< /term >}}/{{< term tip="Data Routing Engine" >}}DRE{{< /term >}}) and Hardware Telemetry ({{< term tip="Intrusion Detection Measurement Unit" >}}IDMU{{< /term >}})**

*By Takt Research Lab*

Offloading CAN/CAN FD receive and routing to the AURIX™ TC4Dx CRE and DRE eliminates CPU Rx interrupts, preserving deterministic latency and ISO 26262 Freedom from Interference (FFI). In parallel, the in-path IDMU records bus timing telemetry without waking the core, enforcing hardware-backed intrusion monitoring.

## Architecture Overview: Decoupling Wire Traffic from Core Execution

Lifting ingress out of software ISRs breaks the shared-resource coupling seen in Part II. Hardware routing engines transfer frames autonomously past the CPU, while inline blocks record timestamps and intrusion telemetry without core intervention:

<div class="table-scroll">

| Hardware Block | Primary Role | Security & FFI Contribution |
| :--- | :--- | :--- |
| **CRE** | Acceptance filtering, `{{< term tip="Rx Host Buffer 0" >}}RHBUF 0{{< /term >}}` routing triggers, and unicast table dispatch | Absorbs wire-rate bursts before core exposure; anchors inline IDMU taps |
| **DRE** | Dual-unicast ingress, descriptor-driven {{< term tip="Direct Memory Access" >}}DMA{{< /term >}} egress, and RAM ring commits | Keeps inter-domain transfers deterministic across {{< term tip="Memory Protection Unit" >}}MPU{{< /term >}}/non-cacheable boundaries |
| **IDMU** | Inline timing/cadence telemetry (`{{< term tip="Inter Arrival Measure" >}}IAM{{< /term >}}`, `{{< term tip="Frame Count Delta" >}}ΔFR{{< /term >}}`,`{{< term tip="Throughput Delta" >}}ΔTP{{< /term >}}`) with configurable tick base | Supplies tamper-resistant cadence metrics and causal ordering without OS jitter |

</div>

## Bench Test Architecture & Why IDMU Requires Hardware Offload

The bench setup validates the AURIX™ TC4Dx zero-ISR ingress path from two traffic profiles—**CAN filter 0** (`ID 0x5`, ~5 ms periodic with 5x bursts) and **CAN filter 1** (`ID 0x10`, ~10 ms periodic)—into a shared **CRE `RHBUF 0`** routing trigger, across dual unicast lanes (`F0` and `F1`) to **DRE**, and out via autonomous DMA egress into non-cacheable, MPU-protected RAM rings for coalesced {{< term tip="Real-Time Domain" >}}RTD{{< /term >}} drain.

Inline **IDMU** telemetry is only viable in this form because the **CRE** and **DRE** carry the data path without CPU intervention. A software- or interrupt-driven measurement loop alters the very timing it tries to observe: per-frame Rx ISRs introduce handler jitter, cache-maintenance overhead distorts burst spacing, and polling masks short inter-arrival anomalies (`IAM`, `ΔFR`, `ΔTP`). Anchoring IDMU inside the hardware-offloaded path keeps cadence measurement causal and preserves Freedom from Interference (FFI) across the RAM boundary.

![AURIX TC4Dx CRE / DRE dual-unicast and in-path IDMU architecture](tc4dx_cre_dre_idmu_arch.svg)
*Figure: Bench test architecture on AURIX™ TC4Dx routing CAN filter 0 (`0x5`) and CAN filter 1 (`0x10`) through shared `RHBUF 0`, dual unicast lanes, and DRE autonomous DMA egress into non-cacheable RAM with inline IDMU telemetry.*

## IDMU Bench Test Results

With **CRE** and **DRE** handling dual-unicast routing into non-cacheable RAM, the inline **IDMU** captured 128 trimmed frames (of 132 raw across ~452.9 ms at 100 kHz / 10 µs per tick) without triggering per-frame CPU Rx ISRs, resolving both nominal streams and the burst window directly in hardware.

{{< svg_embed src="tx4dx_idmu_bench_test.svg" alt="Dual-channel IDMU delta trace on AURIX TC4Dx" >}}

*Figure: Measured dual-channel IDMU telemetry (`IAM`, `ΔFR`, `ΔTP`) on AURIX™ TC4Dx at 100 kHz (`10 µs/tick`) for `ID 0x5` and `ID 0x10`, with the first 4 startup rows trimmed.*

### Observations

* **Nominal cadence separation:** `ID 0x10` holds a steady ~10 ms baseline (`~0x3DE`) while `ID 0x5` tracks around ~5 ms (`~0x1FA`), keeping both channels cleanly distinguishable across the shared `RHBUF 0` trigger.
* **Burst qualification (`ID 0x5`):** The 5x burst drops inter-arrival spacing below `0x100` (minimum `0x5E`, `0.94 ms`) and coincides with the coral `ΔFR` spike up to `+3` frames.
* **Throughput & rollovers:** `TP` advances monotonically from `0x8` to `0x98` with peak `ΔTP` excursions up to `+3` on `0x5` events, finishing at frame totals `103` (`0x5`) and `49` (`0x10`) without ISR perturbation.

## Closing Takeaway

Hardware offload is what makes deterministic security telemetry possible on AURIX™ TC4Dx. Keeping `RHBUF 0` routing, dual-unicast **DRE** DMA egress into non-cacheable RAM, and in-path **IDMU** cadence tracking (`IAM`, `ΔFR`, `ΔTP`) out of CPU interrupt loops preserves both burst qualification and ISO 26262 Freedom from Interference under load.

## References

1. **Infineon Technologies AG** — *AURIX™ TC4xx Family Architecture & Hardware Reference Documentation* (CRE, DRE, MCMCAN, and IDMU subsystems; NDA-restricted vendor documentation, non-public).
2. **ISO 26262** — *Road vehicles — Functional safety* (Freedom from Interference, architectural partitioning, and hardware-enforced isolation concepts).
3. **Takt Research Lab** — *Case study: Jitter Under Load* (`taktlab.io` series context).
4. **Takt Research Lab** — *Dual-Channel IDMU Bench Capture* (zero-ISR hardware-offloaded capture; `RAW_DUAL_CSV` bench log, 132 raw frames / 128 trimmed at 100 kHz).
