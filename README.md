# 2-stage Electromagnetic Launcher

<img width="904" height="511" alt="Fusion360 - Coilgun 3D design (left side)" src="https://github.com/user-attachments/assets/cd66c6b0-bbf0-42b3-9d6a-43903eeccddc" />

## Overview

A childhood ambition turned into an engineering project focused on high-power electronics and embedded systems.


| Parameter | Value |
|:---------|:--------------|
| Maximum Velocity | ~25 m/s (90 km/h) |
| Projectile | 8.2g g | Ø4.9 × 60 mm headless steel pin |
| Energy Storage | 2 × 548 J (6200 µF @ 420 V) |
| Charging System | Dual 500 W flyback converters |
| Capacitor Charging time | < 7 s |
| Peak Discharge Current | ≈ 300 A |
| Battery | Custom 10S2P Li-ion pack (Samsung 25R) |
| Controller | ESP32 |

⚠ For safety reasons, the design files are not publicly available.

---

## Block diagram

The coilgun relies on several power rails, including:

- A conventional power rail for the MCU and user interface (+12 V, +5 V, +3.3 V),
- An isolated +12 V supply for capacitor voltage measurements,
- A 1 kW buck converter supplying both capacitor chargers.

The entire system is powered by a custom 10S2P lithium-ion battery pack capable of delivering 20 A continuously.

<img width="986" height="602" alt="Capture d&#39;écran 2026-07-11 015324" src="https://github.com/user-attachments/assets/168abf07-ee99-4427-a56e-ea17d21e38a3" />

---

## PCB Design

Three PCB's are used:
- 1 & 2: host power supplies, microcontroller and charging/firing system. It's actually two PCBs in one, to reduce manufacturing costs.
- 3: 10S2P BMS.

I started off by grouping most of the components by function, according to their recommanded layout and expected orientation:
<img width="1903" height="1316" alt="PCB editing - Grouping components" src="https://github.com/user-attachments/assets/ebc82656-5912-4302-a4ea-6dceed56eb97" />

Weeks after, here's how the final PCB looks like:
<img width="5457" height="2130" alt="PCB_COILGUN_V1 0_RevA" src="https://github.com/user-attachments/assets/04aeb93b-a32d-4603-9c41-8cbdd585af8a" />

**Key challenge:** packing the 420 V / 300 A IGBT stages while balancing creepage, thermals, and EMI around the flyback.<br>
Top & Middle-1 layers are shown below. The only ratsnest lines left visible are those between the board-to-board connectors:
<img width="2420" height="1059" alt="Top" src="https://github.com/user-attachments/assets/756fa924-9bf4-4522-bda4-f2f60f67deb1" />
<img width="2420" height="1058" alt="Mid-1" src="https://github.com/user-attachments/assets/bcf9f976-3fc8-4e60-b811-010a56b039d9" />

---

## Mechanical Design

After exporting the STEP model of the combined PCB, I split it into two separate boards and imported them into the cannon's 3D model to refine its mechanical design.<br>
On that note, we can see that the launcher's 3D model will need minor adjustments to fit the IGBT's.

<img width="1824" height="793" alt="Capture d&#39;écran 2026-12-23 024449" src="https://github.com/user-attachments/assets/c16e6370-b22d-442c-a015-abd53f3e4038" />


I also printed fully assembled mockups before sending the PCBs for fabrication to ensure they would integrate properly:
<img width="1931" height="809" alt="Capture d&#39;écran 2026-12-23 020924" src="https://github.com/user-attachments/assets/4ca0dbad-5203-448e-8312-67be766aa5bb" />

---

## Tests

For the moment, tests have only been conducted on the very first version of the launcher :

<img width="4000" height="1696" alt="20261219_164009" src="https://github.com/user-attachments/assets/32fe7e81-bf9a-4a54-957e-1ea6b6396531" />

Preliminary 350 V tests reached up to 150 km/h (~5 J) depending on axial projectile placement, before implementing IGBT turn-off control to mitigate suck-back drag, in a single-stage configuration.


## Software

The firmware was written in C++. It is relatively straightforward, as most of the system functionality, including the safety features, is handled directly by the hardware.

Its main responsibilities include:
- User interface (buttons, LEDs, and I²C displays),
- Safety monitoring (watchdog, temperature monitoring, and communication with the BMS),
- Projectile timing (IGBT activation/deactivation and laser-based velocity measurement).


---
