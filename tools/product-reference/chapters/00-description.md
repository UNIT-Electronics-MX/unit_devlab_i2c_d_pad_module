## **Description**

The DevLab I2C D-Pad Module (MPN **UE0173**) provides four independent directional inputs. Each switch drives its signal high when pressed. The controller combines the debounced states into a single byte that preserves simultaneous presses.

### **Applications**

- Menu navigation
- Two-axis directional control
- Four-key user interfaces

### **DevLab Format Compatibility**

J1 and J5 share the same Qwiic bus. The castellated contacts expose the four switch signals and ground. Separate solder links connect the castellated SDA and SCL contacts to the bus.

### **Hardware Features**

- Four momentary switches with pull-down bias
- PY32F003 controller
- Selectable power indicator
- Direct access to S1 through S4

The DevLab Device Protocol (DDP) profile uses the 7-bit factory address `0x27` and Device ID `0x0107`.
