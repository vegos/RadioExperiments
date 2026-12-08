# SDR TX/RX Switch

*Measurements and technical evaluation*

**Date:** 8 December 2026  
**Status:** Preliminary report — testing in progress

## Product overview

Generic SDR TX/RX antenna-sharing switch, sold through Banggood and AliExpress. The specifications below are transcribed from the Banggood product listing supplied by the tester; they are advertised claims, not independently verified ratings.

![SDR TX/RX Switch](./images/SDR%20TX_RX%20Switch%20Hardware.png)

### Advertised Specifications

| Parameter | Advertised specification |
|---|---|
| Impedance | 50 Ω |
| Frequency range | DC–160 MHz |
| Maximum TX power | 100 W |
| RF sensing activation time | < 20 ms |
| RF sensing release time | < 190 ms |
| Insertion loss | < 0.3 dB at 144 MHz (0.2 dB typical) |
| RX isolation | > 38 dB at 144 MHz (40 dB typical) |
| Protection | Gas-discharge protection (advertised, not verified) |
| Power supply | 12 V DC, 2 A |

**Note:** The listing labels the timing figures as an RF sensing threshold, but provides no activation threshold in watts or dBm. The isolation and insertion-loss specifications apply at 144 MHz, not at the frequencies used in this report. The listing does not establish whether these specifications apply to both J5 configurations.

### Package contents

- 1 × SDR TX/RX switch unit
- 4 × audio/headphone cables (with 3.5mm jack)
- 1 × RG174 SMA to SMA cable, 60 cm
- 1 × 12V power supply
- 1 × BNC to SMA adapter 

## 1. Objective

Evaluate the SDR Transceiver Switch / Antenna Sharer (nominally 100 W, DC–160 MHz) before connecting an SDRplay RSPdx-R2 to an antenna shared with the CRT SS9900V transceiver. Tests cover impedance matching, isolation, RF sensing thresholds and RF leakage during switching.

## 2. J5 jumper configuration

| J5 | Operating mode |
|---|---|
| OPEN — jumper removed | Dual Receive |
| SHORT — jumper installed | Normal Operation |

**Current configuration: J5 OPEN (jumper physically removed).**  
All transmitter tests involving the switch below were performed in this configuration.  
Initial continuity tests cover both configurations. Instrumented transmitter testing in Normal Operation is pending.

## 3. Equipment

- CRT SS9900V transceiver, FM mode.
- QSV SWR-120 digital power/SWR meter.
- Nissei RX-503 analogue power/SWR meter, AVG/PEP.
- OWON DGE1060 RF signal generator.
- tinySA Ultra+ spectrum analyser.
- External 20 dB SMA attenuator.
- 50 Ω dummy load and Sirio GPS 1/2 antenna.

The antenna tuner and linear amplifier were removed from the CRT SS9900V test chain. The RSPdx-R2 was not connected.

## 4. DC continuity measurements

| State | ANT–RADIO | ANT–SDR | RADIO–SDR | SDR–GND |
|---|---:|---:|---:|---:|
| Power OFF | 0.42 Ω | OL | OL | 0.42 Ω |
| RX, J5 SHORT | OL | 0.42 Ω | OL | OL |
| RX, J5 OPEN | 0.42 Ω | 0.42 Ω | 0.42 Ω | — |
| TX with external PTT, J5 OPEN | 0.42 Ω | OL | OL | 0.42 Ω |

The SDR output is grounded during TX and when power is off. In Dual Receive, all three ports exhibit DC continuity. DC continuity does not establish RF isolation.

## 5. RF generator tests — 27.155 MHz

OWON → RADIO, ANT → 50 Ω dummy load, SDR → tinySA. J5 OPEN.

### 5.1 Initial isolation measurements

| State | tinySA |
|---|---:|
| OWON directly connected, 632 mVpp | +0.6 dBm |
| RX | −3.3 dBm |
| TX with PTT | −60.3 dBm |
| Switch OFF | −60.2 dBm |

Apparent TX isolation: 60.9 dB; power-off isolation: 60.8 dB. **Provisional results:** the generator's Burst mode was inadvertently enabled during the initial tests. Repeat using continuous CW and identical attenuation settings before treating these as validated isolation figures.

### 5.2 Dual Receive loss and increasing RF level

External 20 dB attenuator, without compensation in the tinySA displayed readings.

| OWON (Vpp, 50 Ω) | Nominal power | tinySA through switch |
|---:|---:|---:|
| 0.632 | 1.00 mW | −24.1 dBm |
| 1.2 | 3.60 mW | −17.7 dBm |
| 2.0 | 10.0 mW | −13.6 dBm |
| 2.5 | 15.63 mW | −12.1 dBm |
| 3.0 | 22.50 mW | −10.1 dBm |
| 3.5 | 30.63 mW | −8.5 dBm |
| 4.0 | 40.0 mW | −8.0 dBm |

The intermediate 1.2 and 2 Vpp readings were obtained during the initial phase, before Burst mode was disabled. At 2.5 Vpp, after disabling Burst mode, the direct reading through the attenuator was −8.6 dBm and the reading through the switch was −12.1 dBm, both stable. Measured loss: **3.5 dB**.

The theoretical loss per branch for two ideal 50 Ω loads connected in parallel to a 50 Ω source is 3.52 dB relative to the available source power. The equivalent load is 25 Ω (2:1 SWR). The OWON did not trigger RF sensing up to its maximum output of 4 Vpp.

## 6. CRT transmitter tests — 27.155 MHz

### 6.1 Baseline with dummy load, without switch

CRT SS9900V → QSV SWR-120 → dummy load.

| Approximate power | SWR |
|---:|---:|
| 1 W | 1.00 |
| 10 W | 1.00 |
| 20 W | 1.00 |
| 40 W | 1.62 |

The increase at 40 W remains unexplained.

### 6.2 With switch, ANT connected to dummy load, SDR disconnected

| QSV power | QSV SWR | CRT SWR | State |
|---:|---:|---:|---|
| 1.44 W | 1.18 | 1.1 | RX |
| 3–3.3 W | 1.00–1.11 | 1.0 | TX |
| 10 W | 1.11 | 1.0 | TX |
| 20 W | 1.15 | 1.1 | TX |
| 36 W | 1.16 | 1.1 | TX |

More precise threshold test:

| CRT power setting | Power | Result |
|---:|---:|---|
| 2 | 2.65 W | Relay does not engage |
| 3 | 3.47 W | Relay engages |
| 2 (return) | 2.65 W | Relay releases |

Both engagement and release thresholds lie between 2.65 and 3.47 W. No hysteresis could be resolved using the available power steps.

### 6.3 With GPS 1/2 antenna

| State | Power | SWR |
|---|---:|---:|
| Without switch | Low | 1.80 |
| J5 OPEN, SDR disconnected, RX | 1.46 W | 3.13 |
| J5 OPEN, SDR disconnected, manual PTT | 1.46 W | 2.09 |
| J5 OPEN, SDR disconnected, RF sensing TX | 20 W | 2.00 |
| SDR → Nissei → dummy load, RX | — | 2.90 |
| SDR → Nissei → dummy load, TX | — | 2.00 |

With the antenna connected to ANT and the SDR output terminated, the relay engaged at approximately 10 W. Nissei transient readings: approximately 0.2 W AVG and at least 0.8 W PEP. After switching, the needle returned to zero. The actual peak remains unknown.

Changing from a dummy load to an antenna while simultaneously terminating the SDR output prevents attributing the threshold change exclusively to either factor.

## 7. CRT SS9900V transmitter tests — 28.000 MHz

### 7.1 Baseline without switch

CRT → QSV SWR-120 → GPS 1/2.

| Power | SWR |
|---:|---:|
| 1.29 W | 1.00 |
| 37.3 W | 1.09 |

The antenna exhibits a better match at 28 MHz than at 27.155 MHz. The exact SWR minimum has not yet been established.

### 7.2 With switch, J5 OPEN, SDR disconnected

| State | Power | SWR |
|---|---:|---:|
| RX | Low | 2.52 |
| TX | 1.5 W | 1.19 |
| TX | 20 W | 1.21 |

### 7.3 With terminated SDR output

```text
CRT ── QSV SWR-120 ── RADIO [Switch] ANT ── GPS 1/2
                               │
                              SDR
                               │
                         Nissei RX-503
                               │
                         Dummy Load 50 Ω
```

J5 OPEN. The Nissei TX port faces the SDR port and its ANT port faces the dummy load.

| Switching method | QSV power | SWR | Nissei AVG | Nissei PEP / observation |
|---|---:|---:|---:|---|
| RF sensing, relay does not engage | 1.04 W | 2.02 | — | 1.1 W continuous reading, mode not recorded |
| RF sensing, relay engages | 20 W | 1.21 | ~0.3 W transient | 0.4–0.5 W transient |
| Manual PTT before TX | 1.34 W | 1.19 | — | No separate reading recorded |
| Manual PTT before TX | 36.6 W | 1.21 | — | Needle remained completely stationary |

The 1.1 W reading at the SDR output versus 1.04 W at the input is physically inconsistent with passive power distribution. It indicates substantial measurement uncertainty at low power. It is not used to calculate precise loss, but confirms the presence of significant RF at the SDR output.

## 8. Analysis and conclusions

- **Dual Receive:** parallel loads explain the approximately 2:1 SWR with a well-matched antenna and a terminated SDR port. High SWR was also observed with the SDR output open, indicating additional, unidentified effects in the RX path.
- **RF sensing:** the threshold is high enough to permit continuous RF exposure at the SDR port during low-power transmissions. Transient readings of hundreds of milliwatts were also observed during automatic switching. The analogue meter cannot reliably capture the true peak of short pulses.
- **External PTT:** pre-keying eliminated the transient detectable by the Nissei even at 36.6 W. A stationary needle does not establish zero leakage or SDR safety.
- **TX matching:** approximately 1.19–1.21 SWR at 28 MHz with the relay engaged. At 27.155 MHz, the antenna itself already exhibits an SWR of 1.8.
- **Safety:** J5 OPEN with RF sensing alone is rejected as a safe configuration for the RSPdx-R2. Pre-keyed PTT switching is preferable, but isolation and timing must be verified before connecting the receiver.

## 9. Independent Analysis and Reverse-Engineered Schematic

An independent technical analysis of the same SDR TX/RX Switch
was published by **KA7OEI** on February 16, 2025, including
a reverse-engineered circuit schematic.

**Reference:** [Ali Express "SDR TX/RX Switch" - A design NOT well thought out...](https://ka7oei.blogspot.com/2025/02/ali-express-sdr-txrx-switch-design-not.html)

### Key findings

- **J5 OPEN:** The transceiver and SDR are connected in parallel
  during reception, without a proper RF splitter.
- **J5 SHORT:** The RADIO port remains unterminated during RX,
  potentially exposing the transmitter to extremely high SWR
  and causing relay hot-switching when RF sensing is used.
- **SDR protection:** Transmitted RF can reach the SDR input
  before the relay switches. No adequate RF protection
  circuitry is provided.
- **RF sensing:** The short release delay may cause relay
  chatter during SSB and CW transmissions.
- **External PTT:** Hardware PTT control is essential for
  Dual Receive operation, although additional SDR protection
  is strongly recommended.
- **Hardware bug:** Removing J5 while powered may leave K1
  energized through D8 and R4. The author suggests replacing
  R4 with a 10 kΩ resistor.

These findings are consistent with several of the experimental
results presented in this report, particularly the RF leakage
during automatic switching, impedance mismatch in Dual Receive
mode and the benefits of pre-keyed external PTT control.

I wish I had come across this blog post earlier.  
Unfortunately, I only discovered it *after* completing my own tests...

### Reverse-engineered schematic

![SDR TX/RX Switch Schematic](./images/sdr-tx-rx-switch-schematic.png)

*Figure: Reverse-engineered schematic by KA7OEI,
originally published on February 16, 2025 (Figure 3).
All credit goes to the original author.*

![Inside the SDR TX/RX Switch](./images/Detailed%20Green%20PCB%20with%20Relays%20and%20Connectors.png)

## 10. Pending tests

- [ ] Reinstall J5 (SHORT / Normal Operation) with power disconnected.
- [ ] Repeat measurements under identical conditions at 28 MHz.
- [ ] Compare thresholds, SWR and transient leakage between OPEN and SHORT configurations.
- [ ] Repeat isolation measurements using continuous CW from the OWON.
- [ ] Measure isolation at actual transmitter power using a suitably power-rated attenuator or coupler, dimensioned for potential full TX power at the SDR output.
- [ ] Measure switching time and transient peak using a suitable RF detector/oscilloscope.
- [ ] Verify the maximum permissible RSPdx-R2 input level and design PTT sequencing (switch before RF begins, release after RF ends).
- [ ] Check antenna matching across a wider frequency range.

**Final status of this report: J5 OPEN, SDRplay disconnected. Safe operation with an actual receiver has not been validated.**

---

## Is it good or bad?

Definitely my biggest purchase fail of 2026!  
A device designed to protect your SDR that might actually destroy it.

---

©2026, Antonis Maglaras
