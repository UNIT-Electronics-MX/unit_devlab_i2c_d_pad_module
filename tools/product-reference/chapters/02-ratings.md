## **2 Ratings**

### **2.1 Electrical Interface**

The schematic shows the four switch nets pulled down through RN1, with individual capacitors to ground. Pressing a switch connects its net to VSYS. The two Qwiic connectors share power, ground, SDA, and SCL.

### **2.2 Integration Limits**

Use a common ground and verify that the host logic levels and board supply are compatible before applying power. The released board files do not specify a complete module-level supply range, maximum I/O voltage, or current consumption.
