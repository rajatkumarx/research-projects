# Nanograting-Enhanced Triboelectric Nanogenerators

**Flexible triboelectric nanogenerators (TENGs) whose output is boosted by low-cost nanogratings, taken from simulation through device fabrication to self-powered human motion sensing**

<p align="center">
  <sub><span style="color:#b8b8b8">Image © Rajat Kumar · GitHub @rajatkumarx</span></sub><br>
  <img src="teng-concept.png" alt="Nanograting-Enhanced Triboelectric Nanogenerators" width="60%">
</p>

## Problem

A TENG converts mechanical energy, such as tapping or body movement, into electricity through contact electrification and electrostatic induction. This makes it attractive for powering Internet of Things (IoT) devices and for self-powered wearable sensors. Its output depends strongly on the surface charge density of the contacting layers, so researchers add micro- and nanostructures such as pillars, pyramids, and needles to the surface. Most of these structures, however, need lithography, etching, or other costly and slow nanofabrication steps, and lithography also limits devices to millimeter-scale areas. A simple, inexpensive way to pattern TENG surfaces is needed before they can be widely used in wearable electronics.

## Approach

The project develops one idea across three stages: adding nanogratings to the dielectric layer of a contact-separation mode TENG, in which a metal layer and a dielectric layer repeatedly touch and pull apart.

### Stage 1: Design and simulation

A finite element method (FEM) model, built in COMSOL Multiphysics, analyzes a copper and polytetrafluoroethylene (PTFE) TENG with gratings on the dielectric. The study varies the grating period (200 nm, 400 nm, and 800 nm at a 50% duty cycle and 100 nm depth), the device length (1 mm to 5 mm), and the separation distance (up to 20 mm), and compares each design with a flat (planar) device of the same size. It also compares gratings on the dielectric with gratings on the metal.

### Stage 2: Low-cost fabrication

The simulated idea is then built using an ordinary recordable digital versatile disc (DVD-R) as the mold. The disc's polycarbonate layer already carries a one-dimensional grating with a 740 nm period and 175 nm depth. Polydimethylsiloxane (PDMS) is poured onto this mold, cured at 90 °C for 90 minutes, and peeled off, so it carries the inverse grating. Copper serves as the metal layer. The method can pattern areas up to about 1500 mm² with no cleanroom tools. Devices with contact areas of 144 mm², 187 mm², and 400 mm² are tested at different tapping frequencies and load resistances, with scanning electron microscopy (SEM) confirming the grating shape.

### Stage 3: Wearable motion sensing

A flexible 3 cm × 3 cm nanograting PDMS TENG is characterized under different tapping forces, separation distances, and loads, with atomic force microscopy (AFM) confirming the grating depth. The device is then placed on the body to detect biceps contraction and knee and elbow bending. For both fabricated devices, a full-wave bridge rectifier converts the alternating current (AC) output to direct current (DC) to charge capacitors and power light-emitting diodes (LEDs).

## Results

**Design and simulation**

- At a 200 nm grating period, the open-circuit voltage rises by up to **148%** and the short-circuit charge by up to **200%** compared with a planar device of the same size.
- Smaller grating periods give higher output: about 1808 V, 1511 V, and 1363 V for periods of 200 nm, 400 nm, and 800 nm, against 1215 V without gratings.
- Gratings on the metal layer have little effect; gratings on the dielectric layer drive the improvement.

**Low-cost fabricated device**

- Adding nanogratings to PDMS raises the open-circuit voltage by **97%**.
- Raising the tapping frequency from 1 Hz to 3 Hz raises the output voltage by **108%**.
- A device with a 400 mm² contact area produces **80 V** at 3 Hz.
- The rectified output charges capacitors from 1 µF to 100 µF and lights an LED.

**Wearable motion sensing**

- Raising the tapping force from 0.1 N to 2 N increases the output voltage by more than **584%**.
- The device tracks body motion with clear signals: about **1.5 V** per cycle for biceps contraction, **3.5 V** for knee bending, and **9 V** for elbow flexion.
- The rectified output lights 10 LEDs, and after repeated use the grating period changes by less than 1%, showing that the device stays stable.

For more details, see the publications below.

## Publications

<!-- One numbered line per publication. To add another, copy a line and paste it below the last one. -->
1. R. Kumar, A. K. Goyal, and Y. Massoud, "[Performance optimization of contact-separation mode triboelectric nanogenerator using dielectric nanograting](https://doi.org/10.1016/j.rineng.2024.102108)," *Results in Engineering*, vol. 22, 102108, 2024. Open access via the DOI link.
2. R. Kumar, A. K. Goyal, and Y. Massoud, "[Development of flexible high-performance PDMS-based triboelectric nanogenerator using nanogratings](https://doi.org/10.1016/j.jcis.2024.04.220)," *Journal of Colloid and Interface Science*, vol. 669, pp. 458–465, 2024.
3. R. Kumar, A. Kumar, A. Jain, and A. K. Goyal, "[Nanograting-assisted flexible triboelectric nanogenerator for active human motion detection](https://doi.org/10.1016/j.nanoen.2024.110318)," *Nano Energy*, vol. 131, 110318, 2024.

---
[← All project pages](../)
