This guide describes the minimal steps required to power, connect, configure, and validate an Argos SMD Wing or SMD module.

---

# 1. Prerequisites

Before using the Argos SMD Wing or SMD module, you must contact **CLS** to obtain the mandatory configuration parameters required to operate on the Argos network:

- **ID**
- **ADDR**
- **SECKEY**
- **Radio configuration**, depending on the selected modulation  
  (refer to the *Home* section of this wiki for available configurations)

These parameters are unique and must be provided by CLS.

---

# 2. Power Supply Requirements

The SMD Wing (or SMD module) requires **two independent power supplies**:

| Supply | Voltage Range | Description |
|------|---------------|-------------|
| VDD MCU | 3.3 V | Main supply for the MCU |
| VDD RF | 1.8 V – 5.5 V | Radio power supply |

⚠️ These power domains **are decoupled** however if you know that you can have enough voltage with main 3V3 you can use only one power line.

---

# 3. Hardware Connection

The SMD Wing can be directly connected to an **[Adafruit Feather nRF52840](https://www.adafruit.com/product/4062?srsltid=AfmBOoqeNzuVW6OWjFsMyV3Fwr0uF7qsLizzO_IjNbRsj8FaE6p99DiF)**, which simplifies hardware integration and software usage.

- In this configuration, refer to:
  - The **[Arduino Sample](https://github.com/arribada/argos-smd-test-arduino)**
  - The **[Zephyr driver and sample](https://github.com/arribada/argos-smd-driver-zephyr)**

If the SMD Wing is interfaced with **another host platform**, follow the steps below.

Refer to **[SMD Wing – Pinout](https://github.com/arribada/featherwings-argos-smd-hw/wiki/3-‐-Details#pinout)** for detailed signal mapping and electrical characteristics.

---

# 4. Firmware Verification

Once the **UART interface** is connected:

1. Verify the firmware version running on the SMD module.
```
AT+FW=?
```
2. If required, update the firmware by following the **[SMD Wing Programming](https://github.com/arribada/featherwings-argos-smd-hw/wiki/3-‐-Details#programming)** section of this wiki.

---

# 5. Communication Test

To verify that the UART communication is operational:

- Use **KIMGui** (ask to CLS), or
- Use a serial terminal and send:

```
AT+PING=?
```

Expected response:

```
+OK
```

---

# 6. Module Configuration

Enter the configuration parameters provided by CLS, all following parameters are store in flash. We need to do it only once.

```
AT+ID=XXXXXX
AT+ADDR=XXXXXXXX
AT+SECKEY=XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX
```

## Radio Configuration

Configure the radio modulation using the value provided by CLS.

Examples:

**LDK**
```
AT+RCONF=03921fb104b92859209b18abd009de96
```

**LDA2**
```
AT+RCONF=2c93600d6be3bac0ccfe9047c02c058e
```

**VLDA4**
```
AT+RCONF=efd2412f8570581457f2d982e76d44d7
```

After **each radio configuration change**, the MAC profile must be reloaded:

```
AT+KMAC=1
```

For this quick start procedure, it is recommended to **reboot the device** to ensure that all parameters are correctly stored in flash memory.

---

# 7. Configuration Verification

Read back all parameters to ensure the configuration has been correctly applied:

```
AT+ID=?
AT+ADDR=?
AT+SECKEY=?
AT+RCONF=?
```

---

# 8. Low Power Modes

The low-power mode can be configured using:

```
AT+LPM
```

Available modes:

```
LOW_POWER_MODE_NONE     = 0x00
LOW_POWER_MODE_SLEEP    = 0x01
LOW_POWER_MODE_STOP     = 0x02
LOW_POWER_MODE_STANDBY  = 0x04
LOW_POWER_MODE_SHUTDOWN = 0x08
```

⚠️ **Important:**  
When using **STANDBY** or **SHUTDOWN** modes, the **PB3 pin must be held HIGH** to wake up the module.

Refer to **[SMD Wing – Pinout](https://github.com/arribada/featherwings-argos-smd-hw/wiki/3-‐-Details#pinout)** for wake-up signal details.

⚠️ If you board is V1.1, you need to follow [this](https://github.com/arribada/featherwings-argos-smd-hw/wiki/3-%E2%80%90-Details#wake-up-pin), remove R23 and add R18 or change the firmware to use PB13 instead of PB3.
PB3 is the 8th pin of the connector, the shortest one, starting from the top (where the U.FL is). 



---

# 9. Connect Antenna

Connect an antenna compatible with 401Mhz on the u.Fl connector and test the communication with [Adalm pluto](https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/adalm-pluto.html) and EmulSat from CLS or with a satellite.

---

# 10. Next Steps

- Integrate the SMD Wing into your firmware
- Refer to the AT command reference for advanced features
- Validate transmission on the Argos network with CLS
