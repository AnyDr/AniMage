# Telemetry and sensors

[EN](../en/04_Telemetry.md) | [RU](../ru/04_Telemetry.md) | [DE](../de/04_Telemetry.md)

Approved: one total input current sensor and one voltage measurement channel. Estimate total DC power and energy from their readings; PSU-side losses remain a model question. Use an ADC divider with external fault protection to be designed; 150 kΩ / 10 kΩ / 100 nF is an unprotected discussion example only. Consider a split upper resistor, independent clamp and input current limiting; verify powered-off behavior, component faults, accuracy and transient limits. Six temperature channels: four MOSFET cases, enclosure air and MCU die (native capability to be verified). Five externally powered 1-Wire sensors share DATA, GND and supply; GX18B20S/compatible candidate, bind ROM IDs to physical roles. Validate all five sensors, bus faults and freshness. Do not prescribe a theoretical device-count limit as a qualified electrical limit.

[AM-004 — PROJECT_STATUS](../PROJECT_STATUS.md) | [Level II](../../Design_Development/04_Telemetry/Developing.md) | [Level III](../../Build_Development/04_Telemetry/Developing.md)
