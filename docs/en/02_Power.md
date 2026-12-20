# Power supply and management

[EN](../en/02_Power.md) | [RU](../ru/02_Power.md) | [DE](../de/02_Power.md)

Approved: nominal 12/24 V DC input, four separately switched branches at the input voltage, no 5 V strip supply in baseline. All logic uses suitable regulated rails. One common input current sensor before all consumers. Each output has its own DC fuse coordinated with its rated load and wiring. High-side switching from HoneyComb is the candidate approach; preserve independent DATA/power sequencing. Check MOSFET, driver supply, regulator transient margins, inrush, connectors, wiring and protective coordination. LTC7001 VCC cannot be connected directly to 24 V; IRLB3036PBF, LTC7001, LMR33630 and LMR36520 are references/candidates only. No power envelope is established.

[AM-002 — PROJECT_STATUS](../PROJECT_STATUS.md) | [Level II](../../Design_Development/02_Power/Developing.md) | [Level III](../../Build_Development/02_Power/Developing.md)
