# Polymorphic Spintronic Logic for Hardware Security

**Hybrid logic gates made of complementary metal–oxide–semiconductor (CMOS) transistors and magnetic tunnel junctions (MTJs) that hide what a circuit does, protecting chips from tampering, reverse engineering, and piracy**

<p align="center">
  <sub><span style="color:#b8b8b8">Image © Rajat Kumar · GitHub @rajatkumarx</span></sub><br>
  <img src="polymorphic-concept.png" alt="Polymorphic Spintronic Logic for Hardware Security" width="60%">
</p>

## Problem

Most chip designers send their integrated circuit (IC) designs to third-party foundries for fabrication. An untrusted foundry or attacker can then copy the design and steal the intellectual property (IP), make extra chips, or insert a hardware Trojan, a hidden malicious change. Many of these attacks depend on knowing what each part of the circuit does, which an attacker can work out from the physical layout or from power and timing measurements. A defense is needed that hides the circuit's function during manufacturing and keeps it hidden afterwards, without large costs in power, speed, or area.

## Approach

The project uses polymorphic logic: a single circuit that can perform different logic functions depending on a control signal or key. The key elements are MTJs. An MTJ has two magnetic layers separated by a thin insulator, and its resistance is low or high depending on whether the layers are magnetized in the same or opposite directions. This state is non-volatile, meaning it stays without power, so the correct function can be written into the MTJs only once, after the chip leaves the foundry. Until then, the foundry sees only identical-looking blocks. All circuits are simulated in Cadence with Taiwan Semiconductor Manufacturing Company (TSMC) 65 nm technology.

### Polymorphic gates and IC protection

The first study builds symmetric polymorphic gates that switch between pairs of functions, such as XOR and XNOR or AND and OR, with one control signal. It designs and compares two versions with MTJs of exactly the same size: one with two-terminal MTJs switched by spin-transfer torque (STT), and one with three-terminal MTJs switched by spin-orbit torque (SOT). Each circuit combines a pre-charge sense amplifier (PCSA) that reads the MTJ states and a four-transistor writing circuit. Different functions use the same number of transistors and the same structure, so their layouts look alike. The study also shows how these gates can embed watermarks and fingerprints, hidden marks that prove who designed a chip or who it was made for.

### Non-volatile polymorphic logic for all basic functions

The second study extends the idea to a single optimized Non-volatile Polymorphic Logic (NPL) circuit. By changing its key values, this one circuit performs every one- and two-input Boolean function: NOT, AND, NAND, OR, NOR, XOR, and XNOR. Its layout is fully symmetric, so every function runs on the same physical layout. Timing analysis measures the delay and fall time of each function, and the study discusses how keys can also carry watermarks and fingerprints.

## Results

**Polymorphic gates and IC protection**

- A single control signal switches each gate between its two functions, as the simulations confirm for both the STT and SOT designs.
- Because different functions use equal numbers of transistors and MTJs with the same structure, the layout reveals little; with one control signal, an attacker can only guess the function with 50% probability, and this chance falls as more control signals are added.
- The SOT-based circuits show comparable power and delay across functions, which makes it hard to identify the function through side-channel analysis, that is, by measuring power or timing.
- The gates can embed watermarks and fingerprints that appear only when the designer applies the right control signal.

**Non-volatile polymorphic logic for all basic functions**

- One NPL circuit performs all one- and two-input Boolean functions, selected by key values.
- Several functions have nearly the same timing: NAND, OR, and XNOR all show delays of about **14 ps**, which makes the functions hard to tell apart.
- Power consumption stays low, at only a few microwatts, with little variation between functions.
- The symmetric layout gives protection against reverse engineering after manufacturing.

For more details, see the publications below.

## Publications

<!-- One numbered line per publication. To add another, copy a line and paste it below the last one. -->
1. R. Kumar, D. Divyanshu, D. Khan, S. Amara, and Y. Massoud, "[Polymorphic hybrid CMOS-MTJ logic gates for hardware security applications](https://doi.org/10.3390/electronics12040902)," *Electronics*, vol. 12, no. 4, 902, 2023. Open access via the DOI link.
2. R. Kumar, Y. Sharma, and A. K. Goyal, "[A hybrid CMOS-MTJ polymorphic logic for secure and versatile IC design](https://doi.org/10.3390/magnetochemistry11120108)," *Magnetochemistry*, vol. 11, no. 12, 108, 2025. Open access via the DOI link.

---
[← All project pages](../)
