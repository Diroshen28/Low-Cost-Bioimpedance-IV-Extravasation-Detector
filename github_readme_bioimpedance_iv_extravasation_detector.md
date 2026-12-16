# Low-Cost Bioimpedance IV Extravasation Detector

![Platform](https://img.shields.io/badge/Platform-ESP32-blue)
![Sensing](https://img.shields.io/badge/Sensing-50kHz%20Tetrapolar%20Bioimpedance-green)
![Status](https://img.shields.io/badge/Status-Proof%20of%20Concept-orange)
![License](https://img.shields.io/badge/License-MIT-lightgrey)

A low-cost, standalone, non-invasive **intravenous (IV) extravasation alert system** built with an ESP32 and a discrete 50 kHz tetrapolar bioimpedance analog front-end. Inspired by the foundational clinical research of Nelson et al. (*Radiology*, 1998), this prototype continuously monitors electrical tissue impedance over an IV cannula site and triggers an immediate **red LED and buzzer alarm** if fluid leaks out of the vein into surrounding subcutaneous tissue.

---

## Table of Contents
1. [Clinical Motivation](#clinical-motivation)
2. [Key Features](#key-features)
3. [System Architecture & How It Works](#system-architecture--how-it-works)
4. [Bill of Materials (BOM)](#bill-of-materials-bom)
5. [Hardware & Pinout Overview](#hardware--pinout-overview)
6. [Detection Algorithm](#detection-algorithm)
7. [Calibration & Phantom Testing](#calibration--phantom-testing)
8. [Exhibition & Live Demo Guide](#exhibition--live-demo-guide)
9. [Safety & Regulatory Disclaimer](#safety--regulatory-disclaimer)
10. [Future Improvements](#future-improvements)
11. [References](#references)

---

## Clinical Motivation

**Extravasation** occurs when intravenously administered fluids—such as CT contrast media or chemotherapy drugs—accidentally leak out of a vein and pool in the surrounding soft tissue. While most minor leaks cause only localized swelling or discomfort, moderate-to-large extravasations can lead to severe tissue ulceration, necrosis, and even require plastic surgery.

Commercial extravasation detection systems are often proprietary and tightly coupled to expensive mechanical power injectors. This project demonstrates a **universal, standalone alert unit (~$$15–$20 BOM)** that can be placed over any standard IV site to provide continuous, real-time audiovisual warnings (red LED + pulsed buzzer) without requiring specialized infusion pumps.

---

## Key Features

* **Tetrapolar (4-Electrode) 50 kHz Sensing:** Separates current injection (outer electrodes) from voltage sensing (inner electrodes) to eliminate skin-to-electrode contact impedance errors.
* **Bidirectional Fluid Detection:** Detects both **ionic fluids** (e.g., normal saline / ionic contrast, which *decrease* impedance) and **nonionic fluids** (e.g., 5% dextrose / nonionic contrast, which *increase* impedance).
* **Auto-Baseline Calibration:** Automatically locks onto each subject's or phantom's unique starting impedance ($Z_0$) upon pressing `START`, making the device independent of skin moisture, age, or subcutaneous fat variations.
* **Dual-Condition Trigger Logic:** Catches both rapid high-pressure leaks (slope-based trigger) and slow manual/drip leaks (cumulative percentage drift trigger).
* **Standalone Audiovisual Alerts:** Features a Green LED (normal monitoring), Red LED + pulsed 5V active buzzer (extravasation alert), and dedicated `START` / `RESET` buttons.
* **Built-In Dry Simulator Mode:** Includes a toggle switch to swap between the real electrode patch and a dummy resistor/potentiometer network for clean, repeatable exhibition demos.
* **Battery-Isolated Operation:** Powered by dual 9V batteries ($\pm 9\text{ V}$ rails) and isolated USB/battery power for the ESP32.

---

## System Architecture & How It Works

```text
[ESP32 SPI] ---> [AD9833 50kHz Sine] ---> [Op-Amp #1: Constant Current (~0.21 mA RMS)]
                                                    |
                                           (Outer Electrodes)
                                                    v
                                         +---------------------+
                                         |  Tissue / Phantom   |
                                         |  (Z ≈ 35 - 150 Ω)   |
                                         +---------------------+
                                                    |
                                           (Inner Electrodes)
                                                    v
[ESP32 ADC] <--- [3.3V Zener Clamp] <--- [Precision Peak Detector] <--- [In-Amp (Gain ~50)]
     |
     +---> [Green LED (Normal)]
     +---> [Red LED + Pulsed Buzzer (Leak Alert)]
     +---> [USB Serial / Live Python Plotter]
```

### Signal Chain Breakdown
1. **50 kHz Excitation (`AD9833`):** Generates a clean 50 kHz sine wave ($$\approx 0.6\text{ V}_{\text{pp}}$, $0.3\text{ V}_{\text{peak}}$$), AC-coupled via a $1\ \mu\text{F}$ capacitor.
2. **Constant-Current Driver (Load-in-Loop Op-Amp):** Drives a steady, imperceptible AC current of $$\approx 0.21\text{ mA}_{\text{RMS}}$$ ($0.3\text{ V}_{\text{peak}} / 1\text{ k}\Omega$) through the outer two electrodes, well below the IEC 60601-1 safety limit ($0.5\text{ mA}_{\text{RMS}}$ at 50 kHz).
3. **Differential Voltage Sensing (Instrumentation Amplifier):** Measures the voltage drop across the inner two electrodes with a gain of $\approx 50$. For a typical $100\ \Omega$ tissue baseline, the $30\text{ mV}_{\text{peak}}$ tissue signal is amplified to $1.5\text{ V}_{\text{peak}}$.
4. **Precision Peak Detector (AC-to-DC):** A `TL072` op-amp with `1N4148` diodes, a $100\text{ nF}$ hold capacitor, and a $100\text{ k}\Omega$ bleed resistor ($\tau = 10\text{ ms}$) converts the 50 kHz amplitude into a smooth DC voltage directly proportional to tissue impedance $|Z|$.
5. **ADC Protection & Processing (`ESP32`):** A $1\text{ k}\Omega$ series resistor and $3.3\text{ V}$ Zener diode protect the ESP32 ADC pin from open-electrode voltage spikes. The ESP32 samples at 100 Hz, filters noise, tracks impedance shifts, and drives the alert outputs.

---

## Bill of Materials (BOM)

| Component | Qty | Purpose | Approx. Cost |
| :--- | :---: | :--- | :---: |
| **ESP32 DevKit** | 1 | SPI control, 100 Hz ADC sampling, slope detection, alerts | $4–$6 |
| **AD9833 DDS Module** | 1 | 50 kHz sine wave generator | $3–$5 |
| **TL074 + TL072 Op-Amps** *(or AD620 module)* | 2 | Constant-current driver, In-Amp, and precision peak detector | $1–$4 |
| **1N4148 Signal Diodes** | 2 | Precision half-wave rectifier / peak detector | <$1 |
| **3.3V Zener Diode** | 1 | ESP32 ADC over-voltage protection | <$1 |
| **Disposable Ag/AgCl ECG Electrodes** | 4+ | 4-electrode skin/phantom patch ($5 \times 8\text{ cm}$ footprint) | $2 |
| **5V Active Buzzer + Red/Green LEDs** | 1 set | Audiovisual extravasation alarm & status indicators | $1 |
| **Tactile Push Buttons** | 2 | `START` (baseline lock) and `RESET` (clear alarm) | <$1 |
| **SPDT/DPDT Toggle Switch + 100 $\Omega$ Potentiometer** | 1 set | Optional dry-simulator mode for exhibition demos | $1 |
| **9V Batteries + Clips** | 2 | Isolated $\pm 9\text{ V}$ analog power rails | $2–$3 |
| **Assorted 1% Resistors & Capacitors** | 1 kit | $1\text{ k}\Omega$, $100\text{ k}\Omega$, $50/100/150\ \Omega$ cal resistors, $1\ \mu\text{F}$, $100\text{ nF}$ | $2 |
| **Total Estimated Cost** | | | **~$15–$22** |

---

## Hardware & Pinout Overview

### Power Rails
* Wire two 9V batteries in series: the center tap is **Analog Ground (0 V)**, the positive terminal is **+9 V**, and the negative terminal is **−9 V**.
* Tie the **ESP32 GND** to **Analog Ground (0 V)**.

### Recommended ESP32 GPIO Mapping

| Function | ESP32 Pin | Notes |
| :--- | :---: | :--- |
| `AD9833 FSYNC` | `GPIO 5` | SPI Chip Select |
| `AD9833 SCLK` | `GPIO 18` | SPI Clock |
| `AD9833 SDATA` | `GPIO 23` | SPI MOSI |
| `Impedance DC In` | `GPIO 34` | ADC1_CH6 (Input-only, protected by 3.3V Zener) |
| `Green LED` | `GPIO 25` | ON = Normal Monitoring |
| `Red LED` | `GPIO 26` | ON = Extravasation Alert |
| `Active Buzzer` | `GPIO 27` | Pulsed (300 ms ON / 300 ms OFF) on Alert |
| `START Button` | `GPIO 32` | Internal Pull-Up (Press to lock baseline $Z_0$) |
| `RESET Button` | `GPIO 33` | Internal Pull-Up (Press to silence & clear alert) |
| `Future Auto-Pause` | `GPIO 14` | Spare GPIO ready for opto-isolated pump relay |

---

## Detection Algorithm

Because baseline skin impedance varies significantly across individuals (averaging $\sim 88\ \Omega$ in men and $\sim 128\ \Omega$ in women in clinical studies), the firmware never triggers on a fixed ohm threshold.

1. **Sampling & Filtering:** Reads the ADC at **100 Hz** and applies a 20-sample (0.2-second) moving average filter to suppress high-frequency noise and vascular pulsations.
2. **Baseline Lock (`START`):** Averages 2 seconds of stable readings to establish baseline impedance $Z_0$, illuminates the **Green LED**, and begins monitoring.
3. **Normalized Slope & Drift Calculation:** Every $0.5\text{ s}$, the firmware computes both the instantaneous rate of change and the cumulative shift from baseline:
   $$\text{Slope (\%/s)} = \frac{Z_{\text{now}} - Z_{\text{prev}}}{Z_0 \times \Delta t} \times 100$$
   $$\text{Drift (\%)} = \frac{Z_{\text{now}} - Z_0}{Z_0} \times 100$$
4. **Dual-Condition Alert Trigger:** The **Red LED** and **pulsed buzzer** activate if *either* condition is met:
   * **Fast Leak:** $|\text{Slope}| > 2\%/\text{s}$ sustained for 2 consecutive seconds.
   * **Slow/Manual Leak:** $|\text{Drift}| > 12\%$ from baseline $Z_0$.
5. **Fluid Classification:**
   * Negative shift ($\Delta Z < 0$) $\rightarrow$ **Ionic Extravasation** (conductive fluid).
   * Positive shift ($\Delta Z > 0$) $\rightarrow$ **Nonionic Extravasation** (resistive fluid).

---

## Calibration & Phantom Testing

### 1. Resistor Ladder Calibration (Bench Verification)
Before testing on phantoms, wire three precision $100\ \Omega$ resistors in series on a breadboard:
* Connect the **outer electrodes** across the full $300\ \Omega$ chain.
* Connect the **inner electrodes** across the middle resistor.
* Swap the middle resistor between **$50\ \Omega$, $100\ \Omega$, and $150\ \Omega$** and verify linear DC output scaling (approx. $0.75\text{ V}$, $1.50\text{ V}$, and $2.25\text{ V}$).

### 2. Tissue-Mimicking Phantoms
* **Transparent Agar-Agar Gel Phantom (Best for Lab Validation & Video):**
  * Dissolve **7 g NaCl** in **1 L water**, bring to a boil, stir in **40 g agar-agar powder**, and cast in a clear plastic container with a 3 mm silicone "vein" tube suspended 5–8 mm below the surface.
* **Reusable Damp Sponge Phantom (Best for All-Day Exhibitions):**
  * Lightly wet a dense cellulose kitchen sponge with diluted saline inside a clear plastic tray, run a silicone tube across the top, and place the 4-electrode patch directly over it.

### 3. Safe Non-Toxic Test Fluids
* **Ionic Contrast Stand-In:** `0.9% Normal Saline` (dyed blue) $\rightarrow$ Causes sharp **impedance drop**.
* **Nonionic Contrast Stand-In:** `5% Dextrose in Water (D5W)` or distilled water (dyed red) $\rightarrow$ Causes sharp **impedance spike**.

---

## Exhibition & Live Demo Guide

To keep demos smooth, clean, and engaging without rushing wet syringe injections for every passerby:

1. **Hands-On Dry Simulator (For General Visitors):** Flip the toggle switch to the dummy tissue potentiometer ($50\text{–}150\ \Omega$). Press `START` (Green LED on) and let visitors turn the knob left (ionic drop) or right (nonionic spike) to trigger the Red LED and buzzer instantaneously.
2. **Calm Wet Syringe Demo (For Judges):** Use the reusable damp sponge phantom and a manual 20 mL syringe. First push colored water through the intact silicone tube (flat graph, Green LED stays on). Then slowly inject 15 mL of saline or dextrose into the sponge directly beneath the patch to trigger the alarm.
3. **Looping Reference Video:** Display a 30-second looping close-up video of an agar gel phantom turning blue during a simulated leak alongside the live plunging impedance graph.

---

## Safety & Regulatory Disclaimer

> **WARNING:** This project is an **educational proof-of-concept** intended strictly for benchtop phantom testing and academic demonstration. It is **not** an FDA/CE-cleared medical device and must **never** be used for clinical diagnosis, patient monitoring, or with needles on human subjects.
>
> Always power the analog front-end exclusively from isolated batteries ($\pm 9\text{ V}$) and never connect mains-powered equipment to electrodes touching human skin.

---

## Future Improvements

* **Synchronous Demodulation (Lock-In Detection):** Replace the diode peak detector with a phase-sensitive demodulator to reject out-of-band noise and extract both resistance ($R$) and reactance ($X_c$).
* **Differential Thermometry:** Add two skin temperature sensors (e.g., TMP117 or NTC thermistors) to detect the localized cooling effect of room-temperature IV fluids pooling under warm skin, further reducing motion-artifact false alarms.
* **Custom Flex-PCB Patch:** Replace trimmed ECG electrodes with a 2-layer ENIG gold-plated flexible PCB and medical-grade hydrogel adhesive.
* **Power Injector Integration:** Utilize the spare `GPIO 14` pin with an opto-isolated relay to automatically pause motorized syringe pumps or CT injectors.

---

## References

1. Nelson, R. C., Anderson, F. A. Jr., Birnbaum, B. A., Chezmar, J. L., & Glick, S. N. (1998). *Contrast Media Extravasation during Dynamic CT: Detection with an Extravasation Detection Accessory*. **Radiology**, 209(3), 837–843.

---

## License

This project is open-source and available under the [MIT License](LICENSE).
