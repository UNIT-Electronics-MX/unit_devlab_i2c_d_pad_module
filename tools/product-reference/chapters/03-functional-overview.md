## **3 Functional Overview**

### **3.1 Functional Block Diagram**


```text
Direction buttons -> switch nets --+-> direct contacts
                                   +-> PY32F003 -> DDP over Qwiic
```

| Direction | Logical signal | MCU input | DDP bit |
|---|---|---|---|
| Up | S1 | PA0 | 0 |
| Right | S2 | PA1 | 1 |
| Down | S3 | PA2 | 2 |
| Left | S4 | PB5 | 3 |

### **3.2 Direct and I2C Readout**

Each switch net is pulled low when released and driven toward VSYS when pressed. The direct contacts expose the electrical levels. The DDP library reads the controller's debounced states as a bitmask, where a set bit indicates a press. Multiple pressed directions can be represented in the same sample.

| Identity | Value |
|---|---|
| Factory 7-bit I2C address | `0x27` |
| DDP device ID | `0x0107` |
| Arduino library | [DevLab_DPad](https://github.com/UNIT-Electronics-MX/unit_devlab_dpad_library) |
