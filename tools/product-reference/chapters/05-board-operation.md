## **5 Board Operation**

### **5.1 Hardware Setup**

With power off, identify the intended connector or contacts in Section 4. Connect a compatible host and common ground, then confirm supply and signal levels before applying power.


### **5.2 Arduino Direction Readout** {.page-break}

Install [DevLab_DPad](https://github.com/UNIT-Electronics-MX/unit_devlab_dpad_library) and its dependencies, `DevLabDDP` and `DevLab_Interface`. Use the default `Wire` pins for the selected board. The serial monitor at 115200 baud shows a hexadecimal bitmask as switches change.

```{.cpp .compact-code}
#include <Arduino.h>
#include <Wire.h>
#include <DevLab_DPad.h>

DevLab_DPad dpad;
bool ready = false;
uint8_t previous = 0xFF;

void setup() {
  Serial.begin(115200);
  ready = dpad.begin();
  if (!ready) Serial.println("D-Pad identification failed");
}

void loop() {
  if (!ready) return;
  uint8_t state = 0;
  if (dpad.readButtons(state) && state != previous) {
    Serial.println(state, HEX);
    previous = state;
  }
  delay(25);
}
```

### **5.3 Bench Verification**

Check that each direction sets its expected bit from Section 3. With direct wiring, use a host input and common ground to check S1–S4. If a bus scan finds no module at `0x27`, verify the cable, logic levels, address and, when using castellated I2C pads, both solder links.
