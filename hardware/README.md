# DevLab I2C D-Pad Module Hardware

The **UE0173** provides four directional buttons. The individual switch signals are available at the castellated contacts, and the onboard controller exposes a debounced button mask over I2C.

## Connections

J1 and J5 are Qwiic connections on the shared I2C bus. The S1–S4 and GND castellated contacts expose direct switch states. The opposite row carries RST, SCL, SDA, VSYS, and GND. The castellated SDA and SCL pads require their respective solder links to be closed. The separate `LED ON` link controls the power indicator.

[English pinout](./unit_pinout_v_1_2_0_ue0173_i2c_d-pad_module_en.pdf) · [Spanish pinout](./unit_pinout_v_1_2_0_ue0173_i2c_d-pad_module_es.pdf) · [Electrical schematic](./unit_sch_v_1_0_0_ue0173_i2c_d-pad_module.pdf)

## Board Views

| Top | Bottom |
|---|---|
| ![UE0173 top](resources/unit_top_v_1_2_0_ue0173_i2c_d_pad_module_3d.png) | ![UE0173 bottom](resources/unit_btm_v_1_2_0_ue0173_i2c_d_pad_module_3d.png) |

[Topology](resources/unit_topology_v_1_2_0_ue0173_i2c_d-pad_module.png) · [Dimension drawing](./unit_dimensions_v_1_2_0_ue0173_i2c_d-pad_module.pdf) · [STEP model](mechanics/unit_3d_v_1_2_0_ue0173_i2c_d-pad_module.step)

## Product Reference

- [Functional overview](../tools/product-reference/chapters/03-functional-overview.md)
- [Board operation](../tools/product-reference/chapters/05-board-operation.md)
- [Manual source and build instructions](../tools/product-reference/README.md)
