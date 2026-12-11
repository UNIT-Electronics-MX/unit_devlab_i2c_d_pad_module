## **4 Connectors and Pinouts**

### **4.1 Released Pinout**

![UE0173 English pinout, showing both sides and connector labels.](../assets/board-pinout.png){width=5.4in}

### **4.2 Connector and Pad Connections** {.page-break}

J1 and J5 are Qwiic connections on the shared I2C bus. The S1–S4 and GND castellated contacts expose direct switch states. The opposite row carries RST, SCL, SDA, VSYS, and GND. The castellated SDA and SCL pads require their respective solder links to be closed. The separate `LED ON` link controls the power indicator.

| I2C position pin | Signal |
|---|---|
| 1 | GND |
| 2 | VCC (VSYS) |
| 3 | SDA |
| 4 | SCL |

Disconnect power before changing solder links. The English and Spanish source PDFs are listed in Section 8.
