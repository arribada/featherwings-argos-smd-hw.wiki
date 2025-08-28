# General
## Overview
<p align="center">
  <img src="https://github.com/user-attachments/assets/9cf936c4-3816-4088-a1c9-6905af9b1f83" alt="Full Kit">
</p>

The SMD Wings board provides a complete solution for satellite uplink development. It comes with the SMD Module pre-soldered and pre-flashed with the latest firmware, ensuring out-of-the-box functionality. Its Feather-compatible design enables rapid prototyping by seamlessly integrating with Feather boards, while streamlined testing offers reliable Argos SMD connectivity. Designed with production in mind, this board makes it easy for developers to transition from prototyping to full-scale manufacturing with minimal changes.

This board is fully-certified by CLS/CNES and can communicate with satellites with just a valid ID—simply request your ID from CLS and upload it to the board using an AT command.

This board is dedicated for use with Adafruit Feather boards and has been thoroughly tested with the nRF52840 Feather.

## Versions
Version managed by git repository under Releases and Tags.

Latest (02/2025):
* V1.0 production (branch breakout-v1.0)

# Hardware
## Technical Specifications
* Dimensions: 51x30 mm, 7grams
* Power Supply Voltages provided by Feather board:
  * Powered by USB or Battery required for Uplink.
  * System voltage (3,3V) required for core operation .
* Tested with the nRF52840 Feather board, enabling bluetooth communication
* Reference design for power amplifier dedicated LDO
* u.FL and pi-filter defined.
* Integrated programmer
* Pinout with easy connection with Serial/Uart for KimGUI communication

## Block diagram

Below is a brief explanation of the block diagram for the Wings-SMD board. The dotted lines represent optional test connections that can be used during development or debugging:

* External VPA Header (J5): Provides an optional way to test the VPA power supply for the power amplifier.
* Debugger Connector (J6): An additional header for easy serial/USB connections, allowing use of CLS’s KimGui software for AT command testing.
* Qwiic I2C Connector (J7): Enables the addition of other I2C devices or peripherals to the system.
* Feather Headers (J1 & J3): These connect the Wings-SMD board to an Feather board. 

<p align="center">
  <img src="https://github.com/user-attachments/assets/191c60bf-bb10-48b3-a3b8-c3ed8c38fd54" alt="Block Diagram">
</p>


## Power requirements
Thanks to the Feather board no external power is required to work with the Wings-SMD, only a battery or an USB cable connected to the Feather board is sufficient. [Check power management of nRF52840](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather/power-management-2).

However, it can still operate without one if the user provides 3.3 V on pin J3-2, GND on pin J3-4, and VBAT (J1-1) and/or USB (J1-3).
The 3,3V required for the Argos-SMD VDD is extracted from the power convertissor of the Feather board. The power of the Amplifier is extracted thanks to the [TPS63901](https://www.ti.com/product/TPS63901).

The TPS63901 is a buck/boost converter with a 75 nA quiescent current, supporting input voltages from 1.8 V to 5.5 V. It provides two possible output voltages based on the SEL pin state. By default, it supplies 3.3 V at up to 400 mA when SEL is pulled high. If SEL is pulled low, the output voltage switches to 1.8 V. The SEL pin could be managed by the SMD module thanks to the pin GPIOC1 or via the Feather board with the pin D11.

To change the secondary (low) output voltage, adjust R27 according to the required value as specified in the datasheet. For proper transmission, keep SEL high to maintain a 3.3 V output.

    Note: In the schematic, the SEL pin is incorrectly labeled as PGOOD and should be updated to reflect its actual function.

The converter typically takes about 2.375 ms to ramp up to 3.3 V during soft-start.


## Pinout
Each pin from the Feather headers is routed through a 0-ohm resistor, and by default only the UART and WAKEup signals are actively connected. The Feather interface also supplies 3.3 V power to the board and provides access to either USB or battery voltage.
The following image shows the pinout of the [Adafruit Feather nRF52840](https://learn.adafruit.com/introducing-the-adafruit-nrf52840-feather) used for the test and the link with the with Wings-SMD. 
NM = Not Mounted.

<p align="center">
  <img src="https://github.com/user-attachments/assets/a71d2af9-3c56-43e3-be53-d75c26bdd8f6" alt="nRF52840 pinout">
</p>

## Hardware configuration
The Wing communicates with the Feather via UART. By default, the two 0-Ω 0402 resistors must be soldered onto the board to enable communication.

<p align="center">
  <img width="450" height="300" alt="image" src="https://github.com/user-attachments/assets/521778f3-3806-463d-a812-e27d12065eb0" />
</p>

Another connection between the Feather and the Wing that can be added is the wake-up pin. In the firmware, PB3 is used by default (see main.c and lpm.c). On the Wing, PB3 is assigned to SWO by default in version 1.0 (this was changed in version 1.1 with the hardware modification described below).
* Hardware solution

* * Remove R23 resistors (0-ohm 0402)
<p align="center">
    <img width="450" height="300" alt="image" src="https://github.com/user-attachments/assets/77baf9e5-95a5-4e33-acff-f9d3582a669d" />
</p>

* * Populate resistor R18 (0-Ω, 0402).
<p align="center">
   <img width="450" height="300" alt="image" src="https://github.com/user-attachments/assets/f53c26c9-89fb-4a84-93d7-0d1137abd883" />
</p>

* Software solution

Replace pin PB3 in the main.h file with the desired pin, and ensure that the appropriate 0-Ω resistors are connected to the Wing.
```c
#define EXT_WKUP_BUTTON_Pin GPIO_PIN_3
#define EXT_WKUP_BUTTON_GPIO_Port GPIOB
```

Also check the lpm.c file and update the corresponding configWakeUpPins.
```c
/**
 * @brief Function used to configure the external wakeup pins to exit low power mode (standby and
 *        shutdown only)
 *
 * @note So far, it is coded to exit standby or shutdown only.
 * @note So far, the wakeup pin is directly hardcoded in the core fo this function:
 *       * WKUP2 (PC13, blue user button) falling edge.
 *
 * @todo Need to add input parameter to make it generic regarding the wakeup pins configuration.
 */
static void LPM_configWakeUpPins(void)
{
	/* Disable all wakeup first */
	HAL_PWR_DisableWakeUpPin(PWR_WAKEUP_PIN1);
	HAL_PWR_DisableWakeUpPin(PWR_WAKEUP_PIN2);
	HAL_PWR_DisableWakeUpPin(PWR_WAKEUP_PIN3);

	/* clear all wakeup flags in status register */
	__HAL_PWR_CLEAR_FLAG(PWR_FLAG_WU);

	/* But enable wakeup with:
	 * * falling edge on wakeup pin 2, i.e. PC13,  user blue button
	 * Pressing the user button will exit from shutdown mode.
	 */
	HAL_PWR_EnableWakeUpPin(PWR_WAKEUP_PIN3_HIGH);
}
```

## Programming
The Wings-SMD, combined with the SMD module, is pre-programmed with the **argos-smd-at-kineis-firmware**. Currently, to program or update the SMD module through the Wings-SMD, a **TC2030-NL** (No Legs) connector is required. This connector must be attached to a compatible programmer, such as the **J-LINK Edu Mini** or an **ST-LINK**. During development, a **TC2030 clip** can be used to keep the programmer securely in place.

# Firmware
More details about how the firmware works can be found in the dedicated Wiki page of the repository.
Includes:
* [SMD Module firmware](https://github.com/arribada/argos-smd-at-kineis-firmware) based on Kineis stack
* Feather nRF52840 [Arduino test code](https://github.com/arribada/argos-smd-test-arduino)
* [SMD module Zephyr driver](https://github.com/arribada/argos-smd-driver-zephyr) (not open yet)

# Software

Includes:
* CLS KimGUI interface (ask to CLS), software to communicate with AT command to the SMD module
  * Version >= 4.1.2

* CLS Emulsat (ask to CLS), software dedicated to test the communication with Adalm-PLUTO SDR
  * Version >= 0.9


***
