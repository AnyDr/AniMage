# Safety system

[EN](../en/05_Safety.md) | [RU](../ru/05_Safety.md) | [DE](../de/05_Safety.md)

Approved: one fuse per port, global current/voltage telemetry, local MOSFET temperature protection and global MCU/enclosure temperature protection. Disable the affected port for local overheating; remove all LED load for global overheating. Preserve HoneyComb Safety/Control ownership, watchdog and diagnostic intent. Proposed: confirmed global overcurrent or invalid voltage disables all outputs; prove default OFF through reset/brownout. Thresholds, time/current coordination, allowable sensor-failure behavior and recovery remain open. Software supervision alone is insufficient to establish conductor/short-circuit protection. Require actual test evidence before claiming safety.

[AM-005 — PROJECT_STATUS](../PROJECT_STATUS.md) | [Level II](../../Design_Development/05_Safety/Developing.md) | [Level III](../../Build_Development/05_Safety/Developing.md)
