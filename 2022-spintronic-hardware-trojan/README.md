[← All project pages](../)
---

# Spintronic Hardware Trojans

**Stealthy hardware Trojans built from magnetic tunnel junctions (MTJs) that hide inside integrated circuits and are triggered from outside the chip by a magnetic field or temperature**

<p align="center">
  <sub><span style="color:#b8b8b8">Image © Rajat Kumar · GitHub @rajatkumarx</span></sub><br>
  <img src="trojan-concept.png" alt="Spintronic Hardware Trojans" width="60%">
</p>

## Problem

Most semiconductor companies now outsource the fabrication of their integrated circuits (ICs) to third-party foundries. This lowers cost and time to market, but it also means an untrusted party can make a hidden malicious change to the chip, called a hardware Trojan, that leaks data, degrades performance, or makes the chip fail under chosen conditions. Emerging spintronic devices are low power, non-volatile, and easy to integrate with silicon, so they are being adopted for memory, logic, and security. Their sensitivity to magnetic fields and temperature, however, also makes them a possible tool for attackers. Before defenses can be designed, it is necessary to understand how such a spintronic Trojan could be built, how well it could hide during testing, and what would trigger it.

## Approach

The project studies the MTJ as a hardware Trojan, from a full Trojan block in a protected circuit to a single device placed in a basic chain of logic gates. An MTJ has two magnetic layers separated by a thin insulator. Its resistance is low when the two layers are magnetized in the same direction and high when they are opposite, and an external magnetic field or a change in temperature can flip it. A Trojan has two parts: a trigger, which decides when it activates, and a payload, which decides what goes wrong. Here the trigger is an external magnetic field or temperature, and the payload is wrong logic output or degraded performance. All designs are simulated in Cadence Spectre with a compact MTJ model.

### Trojan block in a logic-locked circuit

The first design uses a spin-orbit torque (SOT) assisted MTJ, driven by the giant spin Hall effect (GSHE), with perpendicular magnetic anisotropy (PMA), meaning its magnetization points out of the plane of the layers. The MTJ is combined with a pre-charge sense amplifier (PCSA) and a writing circuit in 40 nm complementary metal–oxide–semiconductor (CMOS) technology. This block replaces one AND gate in a small logic circuit protected by logic locking, a defense that adds secret key inputs so the circuit only works with the correct key. Monte Carlo simulations check how variations in the manufacturing process affect the design, and temperature sweeps check that heat alone does not set it off.

### Optimizing the Trojan for stealth and speed

The second study shrinks the key dimensions of the SOT-assisted MTJ to make the Trojan smaller and easier to trigger with a weaker field, while keeping it immune to stray fields and temperature tests during the system-on-chip (SoC) design flow. Monte Carlo analysis covers process variation in the key MTJ parameters, and eye-diagram tests and transient analysis check that the Trojan does not disturb high-speed digital signals until it is triggered.

### A single MTJ in an inverter chain

The third design removes all extra transistors and the sense amplifier. A single MTJ is inserted between two inverters in an inverter chain, one of the most common structures in any IC. With fewer added parts, the Trojan is even harder to spot during testing and verification, and it can be triggered by either a magnetic field or temperature.

## Results

**Trojan block in a logic-locked circuit**

- The Trojan stays hidden at temperatures from 200 K to 400 K, thanks to a high thermal stability factor, so it is not set off during normal temperature testing.
- It triggers when an external magnetic field above about **10 mT** is applied along the vertical direction, and it then causes a logic malfunction even in a logic-locked circuit that has the correct key.
- The design keeps working correctly under process variation, as Monte Carlo simulations show.

**Optimizing the Trojan for stealth and speed**

- Reducing the key MTJ dimensions by **5%** lowers the magnetic field needed to trigger the Trojan by about **58.87%**, while it still tolerates process variation.
- Eye-diagram and transient tests show the Trojan is suitable for high-speed digital circuits.

**A single MTJ in an inverter chain**

- The circuit works correctly for magnetic fields from **−79 mT to 59 mT** along the vertical direction, so ordinary stray fields do not trigger the Trojan.
- It stays stable from **−25 °C to 68 °C**, and a field or temperature beyond these ranges activates it.

For more details, see the publications below.

## Publications

<!-- One numbered line per publication. To add another, copy a line and paste it below the last one. -->
1. R. Kumar, D. Divyanshu, D. Khan, S. Amara, and Y. Massoud, "[Spin orbit torque-assisted magnetic tunnel junction-based hardware Trojan](https://doi.org/10.3390/electronics11111753)," *Electronics*, vol. 11, no. 11, 1753, 2022. Open access via the DOI link.
2. R. Kumar, D. Divyanshu, D. Khan, S. Amara, and Y. Massoud, "[Modeling of sneaky hardware Trojan using spin-orbit torque assisted magnetic tunnel junction for high speed digital circuits](https://doi.org/10.1109/APCCAS55924.2022.10090353)," in *Proc. IEEE Asia Pacific Conference on Circuits and Systems (APCCAS)*, China, 2022.
3. R. Kumar, D. Divyanshu, D. Khan, S. Amara, and Y. Massoud, "[Magnetic tunnel junction injection as a hardware Trojan in an inverter chain](https://doi.org/10.1109/NANO58406.2023.10231208)," in *Proc. IEEE 23rd International Conference on Nanotechnology (NANO)*, Jeju, Korea, 2023.

---
[← All project pages](../)
