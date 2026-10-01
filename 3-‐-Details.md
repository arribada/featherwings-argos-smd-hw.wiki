# General

## Overview
<p align="center">
  <img src="https://arribada.org/wp-content/uploads/2025/01/SMD_wing_feature1.png" alt="Full Kit">
</p>

The **SMD Wings board** provides a complete solution for **satellite uplink development**.  
It comes with the **SMD module pre-soldered and pre-flashed** with the latest firmware, ensuring out-of-the-box functionality.  

Its **Feather-compatible design** enables rapid prototyping by seamlessly integrating with Feather boards, while streamlined testing ensures reliable **Argos SMD connectivity**. Designed with production in mind, this board simplifies the transition from prototyping to large-scale manufacturing with minimal hardware changes.

✅ **Certified by CLS/CNES** – the board can communicate with satellites with just a valid ID.  
Request your ID from CLS and upload it to the board using a simple AT command.

This board is dedicated for use with **Adafruit Feather boards** and has been thoroughly tested with the **nRF52840 Feather**.

---

## Versions
Versioning is managed via **GitHub Releases** and **Tags**.  

- **Latest (02/2025):**
  * **V1.1 production** (`branch breakout-v1.0`)


---

# Hardware

## Technical Specifications
- **Dimensions:** 51 × 30 mm  
- **Weight:** 7 g  
- **Power Supply:** provided by Feather board  
  - Powered by **USB** or **Battery** (required for uplink)  
  - **System voltage (3.3 V)** required for core operation  
- **Tested with nRF52840 Feather**, enabling BLE communication  
- **Reference design** includes a dedicated TPS63901 buck-boost regulator for the power amplifier  
- **u.FL connector** and **Pi-filter** integrated  
- **On-board programmer**  
- **Pinout** provides easy access to Serial/UART for KimGUI communication  

---

## Block Diagram

Below is a simplified explanation of the block diagram.  
Dashed lines represent **optional test connections** available during development or debugging:

- **External VPA Header (J5):** Optional test access for PA power supply.  
- **Debugger Connector (J6):** Easy serial/USB interface for CLS KimGUI software (AT command testing).  
- **Qwiic I²C Connector (J7):** Expansion port for external I²C devices.  
- **Feather Headers (J2 & J3):** Main interface to Feather boards. J2 is the top
  header (BAT, EN, USB, ...), J3 the bottom one (Rst, 3V3, Aref, GND, ...).

<p align="center">
  <img src="https://github.com/user-attachments/assets/191c60bf-bb10-48b3-a3b8-c3ed8c38fd54" alt="Block Diagram">
</p>

---

## Power Requirements

Thanks to the Feather board, **no external power supply** is required.
A simple **USB cable** or **battery** connected to the Feather is sufficient.

🔗 [nRF52840 Feather Power Management](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/power-management-2)

It can also operate without a Feather if the user supplies:

- **3.3 V** on **J3-2**
- **GND** on **J3-4**
- **VBAT (J2-1)** and/or **VBUS (J2-3)**
- **EN (J2-2)** tied HIGH

> **Header naming:** **J2** is the top Feather header (BAT, EN, USB, ...), **J3** the
> bottom one (Rst, 3V3, Aref, GND, ...). **J1** is the u.FL antenna connector.

### Two independent supply paths

The board has two separate power inputs. They must not be confused:

| Input | Header pin | Feeds | Notes |
|---|---|---|---|
| **3V3** | J3-2 (GND on J3-4) | **STM32WL VDD**, i.e. the Argos-SMD module itself | Comes from the Feather's 3.3 V regulator. Logic, UART, programming. |
| **VBAT or VBUS** | J2-1 (BAT) or J2-3 (USB) | **TPS63901 buck-boost input**, which generates **VDD_PA** for the power amplifier | Either one works. They are OR'ed on the board through two Schottky diodes, then routed through a PMOS switch controlled by the **EN** pin (J2-2). |

The PA is therefore never powered directly by the 3.3 V logic rail: it always goes through the TPS63901.

### TPS63901 buck-boost (PA rail)

- **Input range:** 1.8 V to 5.5 V
- **Output current:** > 400 mA at 3.3 V for VIN >= 2.0 V
- **Quiescent current:** 75 nA
- **Output:** 3.3 V (400 mA, SEL = HIGH, recommended) or a secondary voltage (SEL = LOW, 1.8 V by default). The secondary voltage is not recommended: the PA needs 3.3 V to reach the expected RF output power.
- **Control:** SEL (VPA_SEL) is driven by **SMD PC1** or **Feather D10**, EN (VPA_EN) by **SMD PC0** or **Feather D11**.
- **Pull resistors:** keep a pull-up on SEL and a pull-down on EN. They keep the regulator in a defined state when the SMD is in STANDBY/SHUTDOWN or powered off, because its GPIOs are no longer driven.
- **Secondary voltage:** adjustable via resistor R27

Because the input range is wide, **the BAT/USB input accepts anything from a LiPo (3.0 to 4.2 V) to USB (5 V) to a plain 3.3 V bench supply.** A single 3.3 V rail can feed both J3-2 and J2-1/J2-3, as long as it can deliver the PA burst (roughly 250 mA at 3.3 V input, on top of the module's own consumption).

⚠️ **Note:** On the v1.0 schematic, the SEL net at module pad PC1 was labeled `VPA_PGOOD` instead of `VPA_SEL`. This has already been corrected on the v1.1 schematic.

⚠️ **Known issue (v1.0 and v1.1):** Q1, the PMOS switch between the BAT/USB diode-OR and the TPS63901 input, has its source and drain swapped. The EN pin cannot switch the PA rail off, and if EN is not held high the rail loses an extra diode drop (0.7 to 0.8 V at burst current). See [issue #2](https://github.com/arribada/featherwings-argos-smd-hw/issues/2).
**Practical consequence: always keep EN (J2-2) high.** On a Feather this is automatic, since the Feather pulls EN high internally. Standalone, you must tie it high yourself.

⏱ **Startup time:** ~2.375 ms to ramp up to 3.3 V (soft-start).

---

## Pinout

### Wing ↔ Feather Interface
Each pin from the Feather headers is routed through a **0-Ω resistor**.  
By default (Wing v1.1), only **UART** and **Wake-up** (Feather D9 to PB3, R18 on the silkscreen / R12 in the schematic) signals are actively connected.  

The Feather provides:  
- **3.3 V power**  
- **USB/Battery input voltage**  
- **Direct communication signals**  

<p align="center">
  <img src="https://github.com/user-attachments/assets/a71d2af9-3c56-43e3-be53-d75c26bdd8f6" alt="nRF52840 pinout">
</p>

---

### Connectors

#### J5 – Power Connector (VDD_PA)
Provides access to:  
- **VDD_PA**  
- **VPA_SEL** (1 → 3.3 V default, 0 → 1.8 V disabled)  
- **VPA_EN**  
- **GND**

⚠️ **Important:**  
- Pins are mainly for **monitoring**.  
- Controlled directly by STM32.  
- **Wing v1.0**: missing pull-up (VPA_SEL) and pull-down (VPA_EN) → undefined states if STM is OFF.  
- **Wing v1.1**: resistors added.  
- **VDD_PA** directly connected to the TPS63901 output → cut PCB trace before injecting external voltages.  

---

#### J6 – UART Connector (STM32)

Provides direct access to the LPUART of the SMD module (STM32WL55, PA2/PA3).

| J6 pin | Signal | Direction (module side) |
|---|---|---|
| 1 | 3V3 | Tied to the Feather 3V3 through R17 |
| 2 | RX | Input of the SMD module |
| 3 | TX | Output of the SMD module |
| 4 | GND | |

⚠️ **J6 signals are named from the module's point of view**, unlike the Feather headers (J3), which follow the Feather convention.

This connector lets you talk to the SMD module directly from a PC (serial terminal or CLS KimGUI), for example to check that the module answers AT commands, independently of the Feather.

⚠️ **Only one master on the UART:** the module UART is also routed to the Feather headers through two 0-Ω resistors, **R5** (module TX to Feather RX) and **R6** (Feather TX to module RX). If the Feather drives its TX line while a PC is connected on J6, both masters conflict and the module will not answer reliably.

**To use J6 with a Feather plugged in, choose one of these two options:**

1. **Silence the Feather (no soldering):** flash an empty sketch, or any sketch that does not open the UART connected to the Wing. The Feather then only powers the board and leaves the UART lines free.
2. **Isolate the Feather (hardware):** remove **R5 and R6** (0-Ω 0402). J6 is wired on the module side of these resistors, so it keeps working while the Feather is fully disconnected from the UART. Re-solder R5 and R6 to restore communication with the Feather.

**Wiring a USB-to-serial adapter (3.3 V logic only):**

| Adapter | J6 |
|---|---|
| GND | GND (J6-4) |
| TX | RX (J6-2) |
| RX | TX (J6-3) |
| 3V3 | **not connected** if the Feather powers the board |

⚠️ Do not connect the adapter 3.3 V when the Feather is powered (USB or battery): J6-1 is tied to the Feather 3V3 rail, so two supplies would end up in parallel and may back-feed each other. A common ground is enough.

**Serial settings:** 9600 baud, 8N1.

✅ **Quick check:** send `AT+PING=?`, the module should answer `+OK`. If it answers on J6 but not through the Feather, the issue is on the Feather side (sketch, pins, R5/R6). If it does not answer on J6 either, contact us.

---

#### J4 – Programming Connector
Used for **SMD module programming**.  

---

#### J7 – I²C Connector (Qwiic)
- Qwiic-compatible I²C port.  
- Default: connected to Feather.  
- To connect to SMD: populate **R14 & R16**.  

---

#### SPI Interface
- Not used by default.  
- Experimental draft implementation available.  

---

#### J1 – Antenna Connector (U.FL)

Connects the antenna to the **satellite module**. Note that **J1 is the u.FL connector**, not a Feather header: the Feather headers are **J2** (top) and **J3** (bottom).

<p align="center">
   <img width="1354" height="457" alt="image" src="https://github.com/user-attachments/assets/988a6a5c-f649-4b89-91da-559684955295" />
</p>

---

## Hardware Configuration

The Wing communicates with the Feather via **UART**.  
By default, two **0-Ω 0402 resistors** must be soldered to enable communication.  

<p align="center">
  <img width="450" height="300" alt="image" src="https://github.com/user-attachments/assets/521778f3-3806-463d-a812-e27d12065eb0" />
</p>

### Wake-Up Pin
By default, the firmware uses **PB3** (module pad P23, WKUP3, see *main.c* and *lpm.c*). On the Wing, PB3 is driven by the Feather pin **D9** through a 0 Ω resistor: **R18 on the PCB silkscreen, R12 in the schematic** (same part). PB3 is the only wake-up capable pin on the STM32WL55 and it is shared with SWO.
- **Wing v1.1 (default assembly):** R23 (SWO to debug connector) not fitted, R18/R12 fitted. The wake-up pin works out of the box.
- **Wing v1.0:** PB3 is connected to SWO through R23. Apply the hardware solution below.

In standalone use (no Feather), PB3 is still only reachable through **J2-8**, the pin that would otherwise be Feather D9. Wire it to your own MCU and keep **R18** populated, otherwise STANDBY and SHUTDOWN become one-way: the module will not wake up again without a power cycle.

#### Hardware Solution (Wing v1.0 only)
- Remove **R23** (0-Ω 0402)  
<p align="center">
  <img width="450" height="300" src="https://github.com/user-attachments/assets/77baf9e5-95a5-4e33-acff-f9d3582a669d" />
</p>

- Populate **R18** (0-Ω 0402, R12 in the schematic)  
<p align="center">
  <img width="450" height="300" src="https://github.com/user-attachments/assets/f53c26c9-89fb-4a84-93d7-0d1137abd883" />
</p>

#### Software Solution
Update *main.h* and connect appropriate resistors:  
```c
#define EXT_WKUP_BUTTON_Pin GPIO_PIN_3
#define EXT_WKUP_BUTTON_GPIO_Port GPIOB
```

Update *lpm.c* to configure `configWakeUpPins`:  
```c
static void LPM_configWakeUpPins(void)
{
    HAL_PWR_DisableWakeUpPin(PWR_WAKEUP_PIN1);
    HAL_PWR_DisableWakeUpPin(PWR_WAKEUP_PIN2);
    HAL_PWR_DisableWakeUpPin(PWR_WAKEUP_PIN3);

    __HAL_PWR_CLEAR_FLAG(PWR_FLAG_WU);

    HAL_PWR_EnableWakeUpPin(PWR_WAKEUP_PIN3_HIGH);
}
```

---

## Standalone Operation (Experimental Hack)

In some scenarios, you may wish to operate the **Wings-SMD board without a Feather host MCU** (e.g., for testing or custom integration). This is considered an **advanced/unsupported configuration** and requires hardware modifications (**a dedicated standalone board coming soon)**.

⚠️ **Warning:** Standalone operation is intended for advanced users only. Use with caution, as it may bypass safety features and invalidate standard usage.

### Standalone pin summary

| Function | Pin | Notes |
|---|---|---|
| **VBAT** | **J2-1** | PA path input. VBUS on **J2-3** works exactly the same way. |
| **EN** | **J2-2** | Must be tied HIGH, see [issue #2](https://github.com/arribada/featherwings-argos-smd-hw/issues/2). |
| **3V3** | **J3-2** | STM32WL module supply (VDD). |
| **GND** | **J3-4** | Ground reference for both supplies. |
| **RX** | **J3-14** | 3.3 V logic. |
| **TX** | **J3-15** | 3.3 V logic. |
| **Wake-up** | **J2-8** (D9) | Through R18 to PB3. Required for STANDBY / SHUTDOWN. |

⚠️ **RX and TX are named from the Feather's point of view**, following the Feather specification. J3-14 (RX) is an input to the host and therefore an **output** of the Wing, and J3-15 (TX) is the opposite. Cross them accordingly when wiring your own MCU.

⚠️ **3.3 V logic only.** Do not drive these pins from a 5 V MCU without level shifting.

---

### Option 1 – Direct Power Supply with Onboard Regulator

If you can provide a stable **3.3 V supply**, the onboard **TPS63901 buck-boost regulator** keeps powering the **PA** in this mode. Its 1.8 V to 5.5 V input range means the same 3.3 V rail can feed both the module and the PA path.

Wiring:Feather Headers

1. **Module supply:** 3.3 V on **J3-2**, GND on **J3-4**.
2. **PA supply:** the same 3.3 V (or a battery, or 5 V) on **J2-1 (BAT)** *or* **J2-3 (USB)**. Either pin works, they are OR'ed through Schottky diodes on the board.
3. **EN: tie J2-2 to the same node as your BAT/USB supply**, through a 10 k to 100 k resistor. This is mandatory, see below.
4. **Communication:** either **RX on J3-14 / TX on J3-15** (3.3 V logic, on the Feather header), or **RX / TX / GND on J6**. The two are the same UART, so use one or the other, not both at once: a second driver on the line will corrupt the traffic.
5. **Wake-up (optional but required for low-power modes):** make sure **R18** (**R12** in the schematic, 0 Ω 0402) is populated, and drive **J2-8 (Feather D9)** from your own MCU. This is the path to **PB3**, the only wake-up capable pin of the STM32WL55.

⚠️ **Without R18 you cannot use STANDBY or SHUTDOWN.** In those modes the module no longer listens to its UART, so the only way to bring it back is a rising edge on PB3. If R18 is missing, or if J2-8 is left unconnected in standalone use, the module stays asleep and you will have to power-cycle the board to recover it. On **Wing v1.0** R18 is not fitted by default and PB3 is tied to SWO through R23: apply the [Hardware Solution (Wing v1.0 only)](#hardware-solution-wing-v10-only) first.

⚠️ **Why EN must be high.** The PA path goes through a PMOS switch (Q1) enabled by J2-2. Because of the wiring error described in [issue #2](https://github.com/arribada/featherwings-argos-smd-hw/issues/2), the board still works with EN floating, but the PA rail then reaches the TPS63901 through the MOSFET body diode instead of its channel, losing 0.7 to 0.8 V at burst current. With a 3.3 V supply, that puts the regulator input near 2.1 V, below the 2.0 V point where the 400 mA output capability is specified. With EN high, the input stays around 2.9 V.

Do not tie EN to a separate rail that can disappear: use the same node that feeds BAT/USB, so the switch is enabled whenever the board is powered.

💡 **Check after wiring:** measure the voltage on **J5-VDD_PA** during a transmission. It must stay at 3.3 V. If it sags, check the EN connection and the current capability of your supply first.
<p align="center">
  <img width="450" height="300" src="https://github.com/user-attachments/assets/0607f400-21a2-4546-99c7-2777e815a7e6" />
</p>

---

### Option 2 – Bypass the Onboard Regulator via J5

For more advanced testing, you can bypass the TPS63901 and power the PA externally through **J5**.

Steps:

1. **Cut the option pad** that connects the TPS63901 output to the PA power line. *(This isolates the onboard regulator from the PA.)*
2. **Module supply:** 3.3 V on **J3-2**, GND on **J3-4**. Still required, J5 only powers the PA.
3. **PA supply:** apply your external rail on **J5-VDD_PA**, with GND on **J5-GND**. Use 3.3 V: the PA needs 3.3 V to reach the expected RF output power.
4. **Communication:** RX / TX / GND on **J6**.
5. **Wake-up:** same as Option 1. **R18** (R12 in the schematic) must be populated and **J2-8 (D9)** driven by your MCU if you intend to use STANDBY or SHUTDOWN. J5 only changes the PA supply, not the wake-up path.

In this configuration the BAT/USB input and the EN pin (J2-2) are no longer used: the diode-OR, the PMOS switch and the TPS63901 are all out of the PA path, so [issue #2](https://github.com/arribada/featherwings-argos-smd-hw/issues/2) does not apply here. Leave J2-1, J2-2 and J2-3 unconnected.

⚠️ **VPA_SEL and VPA_EN on J5 are still driven by the STM32.** They control the onboard regulator, which is now disconnected from the PA, so they have no effect on your external rail. Do not drive them from outside while the module is powered.

💡 **Sizing:** the PA draws roughly 200 mA at 3.3 V during a transmission burst (around 1 s). Size your external supply and wiring accordingly, and keep the wires short: a few hundred mV of drop is enough to reduce the RF output power.

<p align="center">
   <img width="500" height="500" alt="image" src="https://github.com/user-attachments/assets/1b728ae4-23f5-46d1-bf52-eede30a2cb1e" />
</p>

---

✅ **Summary:**  
- Use **J6** if you just want to supply 3.3 V and access UART (simplest method).  
- Use **J5** if you need full control over the PA supply rail (advanced method).  


## Programming
The Wings-SMD (with SMD module) is pre-flashed with:  
**[argos-smd-at-kineis-firmware](https://github.com/arribada/argos-smd-at-kineis-firmware)**  

To update or reprogram:  
- Requires **[TC2030-IDC-NL](https://www.tag-connect.com/product/tc2030-ctx-nl-6-pin-no-legs-cable-with-10-pin-micro-connector-for-cortex-processors)** connector (No Legs)  
- Compatible with **J-LINK Edu Mini** or **ST-LINK**  
- For development: use a **TC2030 clip** to secure the programmer.  

You can use SEGGER JLink Lite to flash, or re-flash, an Arribada SMD Wing board with updated firmware.

1. Download the J-Link "J-Link Software and Documentation pack" - https://www.segger.com/downloads/jlink/
2. Connect your J-Link via USB to your computer
3. To verify that your J-Link is connected correctly and that your TC2030-NL cable is plugged in correctly, open the software J-Flash and create a new project. Select STM32WL55JC_M4 as your target and leave the Target Interface at SWD, 4000 kHz
4. Select Target > Connect
5. Verify that you see "Connected Successfully" as the last output in the on-screen Log. If you do, proceed to the next step, otherwise confirm the orientation of your J-Link cabling. Note - the Feather also needs to be powered with a battery when flashing, as it passes 3v3 power through the SMD you are attempting to flash on the Wing.
6. Now that your connection is verified, open the Segger software J-Link Lite and select the same target device, interface and speed as above.
7. Select the argos-smd-at-kineis-firmware.hex file found in the firmware ZIP
8. Click program.

---

# Firmware
See dedicated Wiki pages for details:  
- [SMD Module firmware](https://github.com/arribada/argos-smd-at-kineis-firmware) (Kineis stack)  
- [Arduino test code for Feather nRF52840](https://github.com/arribada/argos-smd-test-arduino)  
- [Zephyr SMD driver](https://github.com/arribada/argos-smd-driver-zephyr)  

---

# Software
- **CLS KimGUI** (request from CLS) – AT command interface for SMD  
  *Version ≥ 4.1.2*  
- **CLS Emulsat** (request from CLS) – Satellite communication test with Adalm-PLUTO SDR  
  *Version ≥ 0.9*  

---
