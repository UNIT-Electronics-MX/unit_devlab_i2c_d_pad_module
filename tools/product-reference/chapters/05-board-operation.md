## **5 Board Operation**

### **5.1 Directional Input**

The DevLab Device Protocol (DDP) profile uses the 7-bit factory address `0x27` and Device ID `0x0107`. Selector `0x80` returns one byte. Bits 0 through 3 represent up, right, down and left respectively. A set bit indicates a pressed switch.

| Condition or data | Interpretation |
| --- | --- |
| 0x00 | All four switches are released. |
| 0x01 | The up switch is pressed. |
| 0x03 | Up and right are pressed together. |
| 0x02 | Right remains pressed after up is released. |

### **5.2 Application Behavior**

The host compares consecutive valid masks. Bits that change from zero to one indicate new presses. Bits that change from one to zero indicate releases. Simultaneous opposite directions require an application policy.
