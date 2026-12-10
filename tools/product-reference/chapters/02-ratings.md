## **2 Ratings**

The electrical characteristics below come from the module schematic, the PY32F003L24D6TR component datasheet, and the reviewed firmware profile. See Chapter 8 for the source references.

### **2.1 Board Supply and Signal Levels**

| Board parameter | Schematic implementation |
|---|---|
| Supply rail | `VSYS` feeds IC1, the switch circuits, and the power indicator. Both Qwiic connectors share `VSYS` and GND. |
| SDA and SCL | The Rev 1.0 schematic shows no dedicated external I2C pull-up resistors. The base firmware enables the MCU's internal pull-ups. |
| Switch inputs | RN1 uses 10 kΩ pull-downs. The four switch nets each have a 100 nF capacitor to ground. |
| Active level | A pressed switch drives its net toward `VSYS`. Use the castellated switch contacts with host inputs. |

Check the effective pull-ups on the host and the rest of the shared bus, then measure rise time at the intended clock. The `SDA` and `SCL` solder links enable the castellated I2C contacts. The two Qwiic connectors are already wired to the bus.

### **2.2 PY32F003 Controller Characteristics**

| Parameter | PY32F003L24D6TR |
|---|---|
| Core and memory | Arm Cortex-M0+, 16 KB Flash and 2 KB SRAM |
| Controller operating supply | 1.7 to 5.5 V for the x6 device |
| Controller ambient operating temperature | −40 to +85 °C for the x6 device |
| I2C peripheral | Standard-mode 100 kHz and Fast-mode 400 kHz, 7-bit addressing |
| Application path | PA0, PA1, PA2, and PB5 read S1 through S4 as active-high GPIO inputs. |

The supply and temperature limits above apply to the controller. The schematic, sensor or load limits, and board qualification determine the conditions for the assembled module.

### **2.3 Digital Interface and Firmware Characteristics**

| Parameter | Base firmware profile |
|---|---|
| Factory I2C address | `0x27` (7-bit) |
| Device protocol and ID | DDP 1.0, `0x0107` |
| Firmware / reported hardware version | 1.2 / 1.0 |
| I2C clock | 400 kHz in the reviewed build. The source also permits a 100 kHz build. |
| Switch sampling | 5 ms nominal interval |
| Debounce | Four matching samples after detecting a change, independently for each switch |
| Read buttons | `0x80`, one byte. Bits 0–3 report S1–S4, with 1 meaning pressed. |

Debounce timing describes the firmware's sample policy. The time to observe a press at the host also depends on the phase of the sample loop, bus traffic, and host polling.

### **2.4 Arduino Host Interface and Module Limits**

The common DevLab Arduino stack uses `DevLabDDP` for device identity, capabilities, and command encoding, and `DevLab_Interface` for the host transport over Arduino `Wire`. Use the module library when one is provided. Standalone sketches can also issue the same DDP commands through `Wire`. A host clock setting or an address acknowledgment does not qualify the board or identify the firmware. See Chapter 8 for the host libraries and the firmware revision used for the profile.

A complete-module supply range, current draw, maximum connector voltage, and ambient operating range remain to be qualified. Verify that all connected GPIO inputs accept the switch high level at `VSYS`.
