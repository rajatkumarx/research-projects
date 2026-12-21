# Repetitive Behavior Monitoring for Autism

**A wearable sensor network that uses human body communication (HBC) and deep learning to recognize repetitive upper-limb behaviors, developed under the SPARK initiative**

<p align="center">
  <sub><span style="color:#b8b8b8">Image © Rajat Kumar · GitHub @rajatkumarx</span></sub><br>
  <img src="spark-concept.png" alt="Repetitive Behavior Monitoring for Autism" width="60%">
</p>

## Problem

Repetitive upper-limb behaviors such as hand flapping, arm flapping, hair twisting, and mouthing are important markers for autism spectrum disorder (ASD) assessment and for tracking intervention, but they are difficult to quantify objectively in everyday settings. Wearable inertial sensors allow continuous observation, yet multi-sensor systems in which every node carries its own radio consume substantial power, suffer interference in congested bands (such as 2.4 GHz) and body shadowing between nodes, and require bulky devices that children with sensory sensitivities may not tolerate over long periods. Camera-based methods, in turn, depend on controlled environments and can alter natural behavior.

## Approach

### Scalable HBC body-area network

On-body sensor nodes communicate through the body using **capacitive-coupling HBC**: transmitter and receiver signal electrodes touch the skin, ground electrodes float, and the return path closes through parasitic capacitance to the environment. Only one node keeps a radio frequency (RF) link, using Bluetooth Low Energy (BLE) or Wi-Fi, to a portable **smart gateway**, which adds location and time context, stores data on a Secure Digital (SD) card when offline, and synchronizes with the cloud over cellular connectivity for clinician review. Restricting RF transmission to a single point reduces network energy use and interference.

### Two-wrist proof of concept

- **HBC transmitter (TX) wrist unit:** accelerometer (BMI160), microcontroller (ATtiny202), and a custom HBC transmitter integrated circuit (IC) using on–off keying, with a rear skin-contact electrode.
- **HBC receiver (RX) + RF wrist unit:** HBC receiver chain built from off-the-shelf parts at this stage (band-pass filter, AD8307 envelope detector, MAX9930 comparator), a local BMI160 accelerometer, and an ESP32-C3 for BLE/Wi-Fi; designed for integration into a smartwatch.
- **Smart gateway:** Global Positioning System (GPS) receiver, SD card, and cellular connectivity through Global System for Mobile Communications (GSM) or Long-Term Evolution (LTE), carried in a pocket or bag.

Packets carry 8 start bits, 4 length bits, a 32-bit payload of 16-bit pitch and roll values, and an 8-bit cyclic redundancy check (CRC).

### Behavior recognition

Accelerometer readings (±2 g) are converted to wrist pitch and roll angles and analyzed in 5 s windows. Five classes are recognized: the four behaviors plus random movement. Two sampling rates are used: about **26 Hz**, chosen from the Nyquist rate of hand flapping with margin, and about **4 Hz**, to cut sensing and transmission load. Labels were defined with input from clinicians, and data were recorded from adult volunteers (one subject, then 20 participants aged 23–35) performing the behaviors.

Traditional classifiers (support vector machine (SVM), random forest, k-nearest neighbors (k-NN), logistic regression, and Extreme Gradient Boosting (XGBoost)) and a multilayer perceptron served as baselines for a **one-dimensional convolutional neural network (1-D CNN)** with two convolutional blocks, tuned by Bayesian and random search. For low-rate data, the training set was augmented with class-conditioned synthetic sequences from a **conditional Wasserstein generative adversarial network with gradient penalty (cWGAN-GP)**.

## Results

**Low-power body link**

- The HBC transmitter IC occupies 0.1 mm² in Taiwan Semiconductor Manufacturing Company (TSMC) 65 nm complementary metal–oxide–semiconductor (CMOS) technology (about 18,000 logic gates).
- The HBC transmitter core draws **9 µA**, compared with reference values of 4.9 mA for BLE and 223 mA for Wi-Fi on the same platform.
- Pitch and roll received over HBC closely match locally measured signals, so the body link preserves signal fidelity.
- The bit error rate (BER) drops to a low level once the ground electrode area exceeds **9.6 cm²**, a practical design threshold.
- Projected communication current grows only modestly as HBC nodes are added, staying well below RF-only designs.

**Behavior recognition**

| Setting | Best accuracy |
|---|---|
| Single subject, 26 Hz (1-D CNN) | **91%** |
| 20 participants, 26 Hz | **89.5%** |
| Class-imbalanced (more random movement) | **91.25%** |
| 4 Hz with cWGAN-GP synthetic augmentation | **89.8%** |
| Best traditional classifier (random forest), 26 Hz | 82% |

For more details, see the publications below.

## Publications

<!-- One numbered line per publication. To add another, copy a line and paste it below the last one. -->
1. R. Kumar, A. Ali, and A. M. Eltawil, "[Stereotypic repetitive behavior monitoring using human body communication](https://doi.org/10.1109/JSEN.2026.3705190)," *IEEE Sensors Journal*, vol. 26, no. 16, pp. 24802–24817, 2026. Open access via the DOI link.

## Related Links

- [Dataset: Stereotypic Repetitive Behavior Monitoring Using Human Body Communication](https://www.researchgate.net/publication/413611345_Dataset_-_Stereotypic_Repetitive_Behavior_Monitoring_Using_Human_Body_Communication) — wrist-motion dataset for the project, ResearchGate
- [Al Arabiya report](https://x.com/AlArabiya_KSA/status/1983933393113886947?s=48&t=RN8wYiZhsAydIlkknxtH6Q) — post on X
- [Arabic-language news coverage of the autism-monitoring wearable](https://youtu.be/LXMD1U1E-R4) — video, YouTube

<p align="center">
  <a href="https://youtu.be/LXMD1U1E-R4">
    <img src="https://img.youtube.com/vi/LXMD1U1E-R4/hqdefault.jpg" alt="News coverage of the autism-monitoring wearable" width="560" style="display:inline-block">
  </a>
  <br>
  <em>News coverage of the project (YouTube).</em>
</p>

---
[← All project pages](../)
