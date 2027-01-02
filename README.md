# 2-stage Electromagnetic Launcher

> **Status: in progress.** V1.0 PCBs manufactured; V2.0 in design, with a revised power stage.

<img width="904" height="511" alt="Fusion360 - Coilgun 3D design (left side)" src="https://github.com/user-attachments/assets/cd66c6b0-bbf0-42b3-9d6a-43903eeccddc" />

## Overview

A childhood ambition turned into an engineering project focused on high-power electronics and embedded systems.

<table>
  <thead>
    <tr>
      <th align="left">Parameter</th>
      <th align="center">V1</th>
      <th align="center">V2</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Maximum velocity</td>
      <td align="center">~25 m/s (90 km/h)</td>
      <td align="center">-</td>
    </tr>
    <tr>
      <td>Projectile</td>
      <td align="center" colspan="2">8.2 g (Ø4.9 × 60 mm steel pin)</td>
    </tr>
    <tr>
    <tr>
      <td>Stages (chargers)</td>
      <td align="center">2 (2)</td>
      <td align="center">4 (1)</td>
    </tr>
      <td>Capacitor chargers</td>
      <td align="center">2 × 260 W flyback</td>
      <td align="center">1 × 200 W flyback</td>
    </tr>
    <tr>
      <td>Energy storage (@ 420 V)</td>
      <td align="center">2 × 6200 µF (2 × 547 J)</td>
      <td align="center">4 × 1000 µF (4 × 88 J)</td>
    </tr>
    <tr>
      <td>Ipeak flyback chargers</td>
      <td align="center">40 A</td>
      <td align="center">20 A</td>
    </tr>
    <tr>
      <td>Charging time</td>
      <td align="center">&lt; 5.5 s / capa</td>
      <td align="center">&lt; 3.1 s total</td>
    </tr>
    <tr>
      <td>Ipeak discharge per capacitor</td>
      <td align="center">≈ 200 A</td>
      <td align="center">≈ 120 A</td>
    </tr>
    <tr>
      <td>Battery</td>
      <td align="center" colspan="2">Custom 10S2P Li-ion pack (Samsung 25R) + BMS</td>
    </tr>
    <tr>
      <td>Controller</td>
      <td align="center" colspan="2">ESP32</td>
    </tr>
  </tbody>
</table>

⚠ For safety reasons, the design files are not publicly available.

---

## Block diagram

The coilgun relies on several power rails, including:

- +12 V, +5 V, +3.3 V for the MCU, UI and auxiliary modules.
- +24 V @ 35 A (840 W), for supplying the flyback capacitor chargers.
- Isolated +12 V for the IGBT gate drivers and the capacitor voltage measurement.

The entire system is powered by a custom 10S2P lithium-ion battery pack capable of delivering up to 40 A continuously.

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

**Key challenge:** packing the 420 V / 200 A IGBT stages while balancing creepage, thermals, and EMI around the flyback.<br>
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

Preliminary tests have so far only used the first solenoid prototype, which is quite long (60 m) and resistive: discharging from 350 V reached a peak of just 120 A, yet still propelled the projectile to ~90 km/h (2.56 J).

<img width="4000" height="1696" alt="20261219_164009" src="https://github.com/user-attachments/assets/32fe7e81-bf9a-4a54-957e-1ea6b6396531" />

A key optimization challenge will be minimizing suck-back by turning off the IGBTs mid-discharge (as the projectile reaches the solenoid's center).

## Software

The firmware was written in C++. It is relatively straightforward, as most of the system functionality, including the safety features, is handled directly by the hardware.

Its main responsibilities include:
- User interface (buttons, LEDs, and I²C displays),
- Safety monitoring (watchdog, temperature monitoring, and communication with the BMS),
- Projectile timing (IGBT activation/deactivation and laser-based velocity measurement).


---
