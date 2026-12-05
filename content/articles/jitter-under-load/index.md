---
title: "Case study: Jitter Under Load"
subtitle: "Measuring How Faster CAN Data Rates Erode Timing Margins on Software Interrupt Paths"
keywords:
- "ISO 26262"
- "CAN"
- "CAN FD"
- "ISR latency"
- "Timing jitter"
- "Freedom from Interference"
about:
- "ISO 26262"
- "CAN"
- "ISR timing margins"
mentions:
- "Freedom from Interference"
- "Classic CAN"
- "CAN FD"
date: 2026-11-27
draft: false
summary: "Empirical bench measurements across 500k/500k through 1M/8M (N >= 1,000 burst frames) showing how faster CAN data rates erode timing margins on software interrupt paths and challenge ISO 26262 Freedom from Interference."
cover:
  image: "cover.svg"
  alt: "Diagram showing CAN burst traffic driving software ISR latency and eroding ISO 26262 timing margins"
  relative: true
  hiddenInSingle: true
---

**Measuring How Faster CAN Data Rates Erode Timing Margins on Software Interrupt Paths**

*By Takt Research Lab*

Increasing bus bit rates from Classic CAN (`500 kbps`) to CAN FD (`500k/2M`, `500k/5M`, `500k/8M`, and `1M/8M` nominal/data rates)—and looking ahead to CAN XL at `20 Mbps` data rates—compresses bit intervals and shortens the minimum time between back-to-back frames. When a microcontroller services incoming frames through software-driven Interrupt Service Routines (ISRs), higher frame arrival rates leave less execution slack between interrupts.

## Real-Time Sequence Timing and ISR Share Under Faster CAN-FD Rates

To establish a concrete real-time baseline before examining multi-frame statistics, Figure 1 captures a single 12-byte CAN-FD frame (`1M/8M` nominal/data rate) on an AURIX TC4Dx target. The upper trace (`CANFD RXD`) measures frame transmission time from `SOF` to `EOF` at `34.42 µs`, while the lower trace (`CANFD RX ISR`) records `CANFD RX FIFO Interrupt` timing via a push-pull GPIO toggle, showing `7.88 µs` from `EOF` to ISR entry and a `3.30 µs` ISR pulse width.

![CAN-FD Frame Transmission Time vs. ISR Latency](canfd_1m8m_vs_isr.svg)

In this `1M/8M` capture, software ISR timing already accounts for a substantial share of the `34.42 µs` frame duration:

* `EOF -> ISR` latency (`7.88 µs`) equals roughly `22.9%` of the frame transmission time (`7.88 / 34.42`)
* `CANFD RX ISR` pulse width (`3.30 µs`) adds roughly `9.6%` of the frame transmission time (`3.30 / 34.42`)
* Combined `EOF -> ISR` latency and ISR pulse (`11.18 µs`) represent roughly `32.5%` of the frame time

As bit rates step up, interrupt arbitration, bus/memory contention, and ISR execution do not scale down at the same pace. Fixed and variable ISR delays therefore consume a larger fraction of available timing margin as data rates rise, magnifying the impact of frame-to-frame jitter across typical (`p50`) and tail (`p95`, `p99`) latencies.

To capture statistical jitter rather than a single snapshot, the next section measures `p50`, `p95`, and `p99` latencies across back-to-back bursts of at least `1,000` frames per bit-rate profile.

---

## Bench Methodology and Instrumentation

Each bitrate profile was evaluated under sustained back-to-back burst traffic (N = 1,000 frames per profile across Classic 500K, FD 500K/2M, FD 500K/5M, FD 500K/8M, and FD 1M/8M) on the **AURIX™ TC4Dx** target. Waveforms on `CAN_RXD` and `ISR_GPIO` were captured at 200 MS/s (5 ns sample step) using a 200 MHz logic analyzer, exported to CSV, and parsed into frame duration (`SOF→EOF`), post-frame dispatch (`EOF→ISR`), and handler width (`ISR_pulse`) to evaluate p50, p95, p99, and max behavior across each contiguous frame-to-ISR cycle (`SOF→EOF` + `EOF→ISR` + `ISR_pulse`):

<div class="table-scroll">

| Panel | Metric | Formula | Timing Impact |
| :--- | :--- | :--- | :--- |
| **A** | **ISR Share** | `ISR_pulse` / `cycle` | Share of slot in ISR (p50–p99); rises as frames shrink. |
| **B** | **Dispatch Ratio\*** | `EOF→ISR` / `SOF→EOF` | Dispatch delay vs. frame length; rises with faster phases, except shrinking at `1M` nominal rate. |
</div>

**\* 1M nominal-rate exception:**  `EOF→ISR` / `SOF→EOF` shrinks at `1M` nominal rate under burst conditions rather than following the upward trend seen across other phases.



{{< svg_embed src="zero_idle_burst_timing.svg" alt="Zero-Idle Burst Timing: ISR CPU Share & Dispatch Ratio" >}}

---

### Why Software-Centric Bus Handling Threatens Freedom from Interference

Increasing bit rates from `500K/500K` up to `1M/8M` without hardware offload compresses frame intervals and leaves software-centric receive interrupt handling exposed to timing interference on a shared processor:

- **Higher interrupt rate compounds CPU jitter and bus contention:** Faster bit rates shorten frame durations and pack back-to-back frames closer together, increasing RX ISR invocation frequency. More frequent interrupts heighten contention on shared buses, interconnects, and memory paths while adding tail-chaining, preemption, and tail-latency jitter to concurrent workloads.
- **Load-dependent dispatch shifts expose shared-resource coupling:** Changing the nominal bit rate (such as `1M` versus `500K`) shifts `EOF→ISR` dispatch timing—including dropping it by nearly half under burst conditions, an open empirical question beyond static datasheet specs—rather than producing a fixed, isolated cost. Fixing the nominal bit rate sets a static wire rate, not a static CPU or bus load: even at a single fixed profile, burst arrivals and shared-core arbitration still couple external bus activity to co-resident tasks. When timing shifts or compressed execution slack spill into co-resident real-time tasks, they directly threaten ISO 26262 Freedom from Interference unless receive handling is offloaded from the core. Because hardware offloading is the target architecture, the remainder of this study focuses on removing per-frame CPU intervention from the receive path.

---

## References

1. **ISO 11898-1:2024** — *Road vehicles — Controller area network (CAN) — Part 1: Data link layer and physical signalling* (covers Classic CAN, CAN FD, and CAN XL data-link frame formats and timing).
2. **ISO 11898-2:2024** — *Road vehicles — Controller area network (CAN) — Part 2: High-speed medium access unit* (physical-layer signaling specifications for high-speed CAN, CAN FD, and CAN XL).
3. **ISO 26262 Series** — *Road vehicles — Functional safety* (including Part 6 on product development at the software level and Freedom from Interference between software elements).
4. **CiA 610 Series** — *CAN XL specification and test plans* (CAN in Automation protocol and conformance specifications aligned with ISO 11898-1/2 and ISO 16845).
5. **Infineon Technologies** — *AURIX™ TC4xx User Manual* (MCMCAN, CAN Routing Engine, and CAN XL peripheral architecture and timing behavior).
