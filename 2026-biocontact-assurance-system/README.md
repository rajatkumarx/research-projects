# BioContact Assurance System

**The BioContact Assurance System (BCAS) monitors electrode–skin contact in real time using common-ground human body communication (HBC)**

<p align="center">
  <sub><span style="color:#b8b8b8">Image © Rajat Kumar · GitHub @rajatkumarx</span></sub><br>
  <img src="bcas-concept.png" alt="BioContact Assurance System" width="60%">
</p>

## Problem

Biopotential recordings such as electrocardiography (ECG), electroencephalography (EEG), and electromyography (EMG) are only as reliable as the electrode–skin interface, yet contact quality changes continuously in wearable use as the body moves, the skin dries or sweats, and electrodes age. Conventional direct current (DC) and alternating current (AC) lead-off detection compares a voltage or impedance against a fixed threshold. This reduces contact quality to a binary connected or disconnected decision, cannot recognize partially detached electrodes, is susceptible to motion artifacts and environmental noise, and relies on bias resistors or current sources that add noise and baseline shifts.

## Approach

### Common-ground HBC

HBC can be implemented with capacitive, galvanic, or magnetic coupling. For contact monitoring, BCAS uses a simplified **common-ground HBC (CG-HBC)** scheme in which the transmitter and receiver share a ground on the same device. This removes the complex analog front end normally needed in HBC receivers and allows direct digital (raw-baseband) transmission through tissue.

### System architecture

BCAS consists of three components:

1. **CG-HBC transceiver**, the core addition to an existing biomedical measurement system;
2. **Processing unit**, which computes the electrode status and can reuse the host system's processor or run on a standalone microcontroller;
3. **Electrode interface module**, which selects transmit and receive electrodes in multi-electrode setups such as multi-lead ECG.

A high-pass filter separates the test signal from the physiological band, so contact testing does not overlap spectrally with the measured biosignal.

### Transceiver design

The transceiver supports configurable data rates from **1 kbps to 13.5 Mbps** by adjusting its clock. Each packet carries eight start bits, an 8-bit payload, two stop bits, and a 4-bit break period; the receiver uses a pattern-matching shift register and a state machine for frame synchronization and recovery under noise. The design was taken through a full application-specific integrated circuit (ASIC) flow (MATLAB system models, Verilog register-transfer level (RTL) design, Cadence Xcelium, Genus, and Innovus) with clock and enable gating for power efficiency.

### Transmission protocol and status classification

A **time-slotted protocol** transmits test packets between electrode pairs. At 100 kbps, 1 Mbps, and 2 Mbps, packet durations are 220 µs, 22 µs, and 11 µs, far shorter than the 1–4 ms sampling intervals of standard ECG, so contact checks run alongside acquisition.

Within each evaluation window of *M* transmissions, the link is classified from the bit error rate (BER) and failed transmissions:

| BER | Failed transmissions | State |
|---|---|---|
| 0 | 0 | Connected |
| > 0 | 0 | Loose |
| ≥ 0 | > 0 | Intermittent |
| — | *K* consecutive (*K* > *M*) | Disconnected |

Tuning *M* and *K* lets clinicians trade sensitivity against alert burden. For multi-electrode systems, all electrode pairs are evaluated and represented as a graph; graph traversal then isolates individual faulty electrodes (up to ⌊N/2⌋ of N).

## Results

- **Compact, low-power chip:** 0.1 mm² in Taiwan Semiconductor Manufacturing Company (TSMC) 65 nm complementary metal–oxide–semiconductor (CMOS) technology with about 18,000 logic gates; **23.10 µW** at 2 Mbps (4 MHz clock, 1.1 V), corresponding to **11.55 pJ/bit**, with operation down to 0.78 V.
- **Contact discrimination on the body:** well-attached electrodes showed error-free transmission, loose contact produced a BER around 10⁻³ with no failed transmissions, and intermittent contact produced transmission failures.
- **Sensitivity to degraded contact:** with one deliberately degraded electrode, BCAS classified more than 98% of iterations as loose and the rest as intermittent, while the AC and DC lead-off methods tested classified all of them as connected.

For more details, see the publications below.

## Publications

<!-- One numbered line per publication. To add another, copy a line and paste it below the last one. -->
1. R. Kumar, A. Ali, A. Celik, and A. M. Eltawil, "[Real-time BioContact assurance and status monitoring using human body communication](https://doi.org/10.1016/j.rineng.2025.108456)," *Results in Engineering*, vol. 29, 108456, 2026. Open access via the DOI link.

## Related Links

- [Self-aware biosensors boost digital health monitoring](https://www.kaust.edu.sa/en/news/self-aware-biosensors-boost-digital-health-monitoring) — KAUST News
- [News release on the contact-assurance system](https://www.eurekalert.org/news-releases/1118328) — EurekAlert!

---
[← All project pages](../)
