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

### **3.3 Directional Input Integration**

The four switches are separate digital inputs. A direction is identified by its logical net name and mask. Always orient the board using the component-side pinout before assigning directions in application code.

| Direction | Net | Mask | Direct test |
| --- | --- | --- | --- |
| Up | S1 | 0x01 | Probe S1 while pressing the top button. |
| Right | S2 | 0x02 | Probe S2 while pressing the right button. |
| Down | S3 | 0x04 | Probe S3 while pressing the bottom button. |
| Left | S4 | 0x08 | Probe S4 while pressing the left button. |

Use the logical labels in Section 4 to locate the contacts. When the board is mounted behind a panel or viewed from the underside, verify direction using the intended user-facing orientation.

#### **3.3.1 Signal Behavior at the Direct Contacts**

RN1 pulls the switch nets toward ground while they are released. The switch connects its signal toward VSYS when pressed. The schematic shows an individual capacitor on each net to ground.

| Condition | Expected electrical level | Host interpretation |
| --- | --- | --- |
| Released | Low through the resistor network | No input for that direction. |
| Pressed | High toward VSYS | Direction asserted. |
| Transition | The logic level changes through the node capacitance and switch transition | A direct GPIO application must decide how it qualifies the transition. |
| Two switches pressed | Two independent nets high | Both directions may be asserted. |

Use high-impedance inputs and compatible I/O thresholds. A direct GPIO program can apply its own debounce policy after confirming each steady-state electrical level.

#### **3.3.2 Direct GPIO Harness**

The switch contact row carries S1 through S4 and a common ground. Each signal can be read by an independent GPIO. Verify the order from the pinout and keep the supply shared with any simultaneous I2C connection.

| Connection | Host setup | Verification |
| --- | --- | --- |
| S1–S4 | Four GPIO inputs, voltage-compatible with VSYS | Press each direction separately and confirm the matching pin changes. |
| GND | Common ground with module | Verify continuity before measuring signals. |
| VSYS | One compatible supply for the board | Check for a second power source on an attached Qwiic cable. |
| Unused signal contacts | Leave unused inputs disconnected | Ensure no adjacent solder bridge shorts the contacts. |

Do not configure the host pins as outputs: a pressed switch can connect the node toward VSYS. If the host has internal bias enabled, verify that it does not interfere with the onboard resistor network.

### **3.4 I2C Connections and Device Identity**

#### **3.4.1 Qwiic Bus and Castellated Bus Access**

J1 and J5 carry the same I2C bus. The separate castellated contacts can also access SDA and SCL after their solder links are closed. Use the correct connection path when diagnosing a missing acknowledgment.

| Connection path | Link requirement | What to check |
| --- | --- | --- |
| Host at J1 | Castellated SDA/SCL links are not required | Four-pin connector orientation and host Wire instance. |
| Host at J5 | Castellated SDA/SCL links are not required | Same supply, ground, SDA, and SCL as J1. |
| Host at castellated SDA/SCL | Close the SDA and SCL solder links with power removed | Continuity across both links before applying power. |
| Direct S1–S4 row | Independent of castellated bus links | Common ground and compatible GPIO thresholds. |

The LED ON link controls the power indicator. An intentionally disabled indicator does not establish that VSYS is missing. Measure the actual rail when checking board power.

#### **3.4.2 Separating Address and Identity**

An I2C address selects a responder on the bus. DDP identity tells the application what that responder is. The factory UE0173 address is 0x27 and the expected device ID is 0x0107.

| Observation | Meaning | Next check |
| --- | --- | --- |
| No acknowledgment at 0x27 | The host has not found a responder at the factory address | Scan for a configured address and check the wiring. |
| Acknowledgment at 0x27 | Something responded at that address | Run library initialization and verify device identity. |
| Successful dpad.begin() | The library initialized the bus and verified the expected device | Read the first button state. |
| Wrong or missing identity | Address alone did not identify a D-Pad | Isolate the module and check firmware and conflicts. |

Pass a 7-bit address to the library. If a module was reconfigured, construct the object with its current address before starting the identity check.

### **3.5 Button Masks, Polling, and Application Behavior**

#### **3.5.1 Reading the Button Mask**

The library returns a bitmask of debounced states. Read all four directions from the same successful sample, then apply any application rules for diagonals or opposite directions.

| Mask | Active directions | Interpretation |
| --- | --- | --- |
| 0x00 | None | All four inputs released. |
| 0x01 | Up | Only bit 0 is set. |
| 0x03 | Up and right | Bits 0 and 1 are set together. |
| 0x05 | Up and down | Opposite directions are both represented. |
| 0x0F | All four | Every direction bit is set. |

The mask describes electrically accepted switch states. It does not choose a direction when more than one bit is set. Document how the application interprets combinations.

The firmware profile also accepts `0x40` for the same one-byte snapshot as `0x80`. Bits 0–3 represent S1–S4 and bits 4–7 are zero. The documented debounce profile samples every 5 ms and requires four stable samples. In a command status response, bits 4–7 can instead carry the live button mask. Decode command status with `response & 0x0F`; decode a snapshot using the low four bits as the button mask.

#### **3.5.2 State Snapshots and Edge Detection**

Use readButtons() for a debounced snapshot. Use update() followed by wasPressed() or wasReleased() if the application needs transitions between valid snapshots.

| Previous mask | Current mask | Edges observed |
| --- | --- | --- |
| 0x00 | 0x01 | Up pressed. |
| 0x01 | 0x03 | Right pressed while up remains active. |
| 0x03 | 0x02 | Up released while right remains active. |
| 0x02 | 0x00 | Right released. |

Read the edge helpers after a successful update and before the next update changes the comparison. A very short press and release between polls may be absent from both snapshots.

#### **3.5.3 Selecting a Polling Interval**

Choose the host polling interval from the application’s expected input duration and acceptable response delay. Firmware debounce, I2C transaction time, and the host scheduling interval all affect when the state becomes visible.

| Use case | What to observe | Adjustment to test |
| --- | --- | --- |
| Slow menu navigation | Delay from press to first action | Measure with steady polling and one button at a time. |
| Rapid taps | Missed short inputs | Reduce the polling interval within the validated bus budget. |
| Held direction | Single press edge followed by persistent state | Use explicit repeat timing if the application needs repeats. |
| Busy shared bus | Periods between successful updates | Measure under representative sensor and display traffic. |

Measure the longest interval between valid snapshots, not just the nominal delay in the loop. An I2C failure or another transaction can make the real interval longer.

#### **3.5.4 Direction Combinations and Navigation Policy**

The hardware exposes four independent inputs. The application can preserve simultaneous directions or resolve them into one navigation action. Pick a policy that matches how the interface should respond.

| Combination | Possible application policy | Acceptance check |
| --- | --- | --- |
| Up + right | Keep the combination for two-axis movement | Both dimensions change when the diagonal is requested. |
| Up + down | Neutralize that axis or prioritize one direction | The result stays consistent while both are held. |
| Left then right overlap | Use the latest edge only if the application records edge ordering | Verify behavior when both are observed in one sample. |
| All directions released | Return to neutral | Movement or selection repeat stops. |

Test the policy against the mask itself. Do not rely on the order in which the application checks individual bits unless that order is part of the intended priority.

#### **3.5.5 Held Input and Auto-Repeat**

The debounced state can stay asserted for as long as the button is held. An edge indicates a transition, while repeat timing belongs to the application.

| Application state | Input condition | Recommended handling |
| --- | --- | --- |
| Idle | No direction bit set | Clear any repeat schedule. |
| First press | A new direction edge appears | Emit one action and schedule a repeat only if desired. |
| Held | The relevant bit remains set | Use an elapsed-time deadline to trigger the next repeat. |
| Released | The bit clears | Cancel its pending repeats. |
| Read failure | No new valid mask | Apply the application’s retry or neutralization policy. |

Keep repeat state separate for directions the application can act on independently. This avoids accidental repeats when one direction changes while another remains held.

### **3.6 Read Recovery and Address Commissioning**

#### **3.6.1 Read Failure and Recovery**

A failed read is a transport error, not a release event. Preserve the last valid mask for diagnostics, and define what the application does when it has not received valid input for its permitted timeout.

| Event | Host behavior | Evidence to record |
| --- | --- | --- |
| First failed read | Record the error and skip edge processing | Time since last successful snapshot. |
| Next valid read | Resume processing with an explicit baseline if required | Current mask and whether any edges were suppressed. |
| Repeated failures | Apply the chosen idle or neutral action | Number of failures and affected bus traffic. |
| Stuck bus during startup | Use the library’s documented recovery initialization where applicable | SDA/SCL idle levels and result of identity verification. |

A retry policy should be bounded so a disconnected module does not indefinitely delay other host tasks. Do not treat an all-zero uninitialized variable as a valid new sample.

#### **3.6.2 Safe Address Commissioning**

When several D-Pads will share a bus, configure and verify each one individually before connecting all modules. The library documents reassignment within 0x08 through 0x77.

| Stage | Action | Proof of completion |
| --- | --- | --- |
| Isolate | Connect one D-Pad and scan the bus. | Expected ID at its current address. |
| Choose | Select an unused address within the documented range. | The destination address is quiet on the final intended bus. |
| Reassign | Use the documented library procedure. | Identity check returns the D-Pad at the new address. |
| Record | Label the module and update the host configuration. | The physical board and software address agree. |
| Combine | Attach the remaining boards. | Each expected address and direction mask can be read independently. |

If two devices currently share an address, separate them before attempting reassignment. An acknowledgment does not reveal how many targets responded.

### **3.7 Integration Verification**

#### **3.7.1 Cross-Checking Direct GPIO and DDP**

Two readout paths can observe the same physical switch. A direct measurement observes the pin waveform, while the controller reports a debounced snapshot. Use a held input when checking steady-state correspondence.

| Direct GPIO | I2C bit | What to investigate |
| --- | --- | --- |
| Low when released | Cleared | Expected released state. |
| High when held | Set | Expected pressed state. |
| Changes with the switch | Never changes after a successful read | Check ID, mask mapping, controller firmware, and read status. |
| Stays flat | Bit changes normally | Check the probe location, ground, and harness. |
| Short transition appears | No sampled edge | Compare debounce and the interval between successful polls. |

Record which physical button was pressed and which logical net was measured. This avoids confusion when the PCB is turned over or installed at a different angle.

#### **3.7.2 Four-Direction Bench Test**

Run one direction at a time before testing combinations. Start each case with all buttons released, hold the selected direction long enough to observe a valid sample, then confirm the mask returns to zero.

| Case | Expected while held | Expected after release |
| --- | --- | --- |
| Up | 0x01 | 0x00 |
| Right | 0x02 | 0x00 |
| Down | 0x04 | 0x00 |
| Left | 0x08 | 0x00 |
| Up and right | 0x03 | 0x00 after releasing both |

If each single-direction test passes but a combination fails, capture the raw mask before applying application policy. This distinguishes input behavior from navigation logic.

#### **3.7.3 Panel Mount and Input Consistency**

After the electrical tests, install the D-Pad in the final panel and repeat them. Mechanical fit affects button travel and can cause an unintended held input.

| Check | What to observe | Why it matters |
| --- | --- | --- |
| Released at rest | Mask 0x00 after assembly | The panel does not preload a switch. |
| Direction alignment | Each marked direction returns its intended bit | The PCB and user-facing legend agree. |
| Edge clearance | Pressing one actuator does not unintentionally press a neighbor | Panel interference does not create false combinations. |
| Cable and mounting | Mask remains stable when the cable is moved gently | The harness and board are mechanically secure. |

If the result changes after mounting, retest the module free of the panel before altering software. Section 6 contains the drawing and hole dimensions.

#### **3.7.4 Support Capture and Handoff**

A useful issue report records the raw mask and the physical direction pressed before describing the application result.

| Record | What to include |
| --- | --- |
| Hardware | UE0173 revision, connector path, and SDA/SCL solder-link positions. |
| Host bus | Board, pins, bus instance, clock, and observed address. |
| Identity | Expected and observed DDP identity, if readable. |
| Input sequence | Physical direction order, raw masks, and approximate timestamps. |
| Direct check | Corresponding S1–S4 voltage if measured. |
| Application policy | How combinations, held states, and read errors are handled. |

Attach a board orientation photo when direction labels are ambiguous. The pinout and mask table in this chapter let support compare the electrical and software observations.

### **3.8 Direction Changes Between Samples**

A diagonal gesture can pass through a single direction before the second contact closes. Conversely, a brief intermediate state can occur entirely between I2C polls. Define which transitions the host should publish and evaluate the policy with timestamped masks.

| Observed Sequence | Host Decision | Verification |
| --- | --- | --- |
| Neutral, Up, Up + Right | Decide whether to publish Up immediately or wait briefly for a combination. | Repeat the gesture at several speeds and compare navigation events. |
| Up + Right, Right | Update the active direction and apply the repeat delay for the new direction if repeat is enabled. | Check that an Up repeat does not survive the transition. |
| Up, failed read, Right | Treat Right as the first confirmed state after the gap. | Check that the event log distinguishes observed states from inferred transitions. |
| Neutral before and after a short tap | The two snapshots contain no evidence of the tap. | Compare the poll interval with a contact trace to determine whether polling can capture the required gesture. |

When a gesture produces extra navigation events, log the raw mask, the time of each successful read, and the decoded action. This identifies whether the extra action came from a real intermediate state or from the host policy.
