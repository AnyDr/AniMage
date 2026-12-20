# AniMage — Project status

Date — 2026-12-20

## Current stage

Level I baseline recorded. Level II conceptual review in progress. Level III and firmware/PCB implementation are not authorized. The project structure is prepared. No build, flash, electrical or performance test has been performed for AniMage.

## Completed

- Project name and family lineage agreed.
- Universal 2D and modular replacement goals recorded.
- Four parallel physical DATA ports and independent branch power, DATA enable and scene grouping approved.
- Common 12/24 V DC input, one input current channel, one voltage measurement channel, four individual branch fuses and six temperature channels approved.
- Documentation structure, three languages, shared registers and engineering-resource tracking agreed.

## Next step

Continue Level II at AM-003 — LED protocol compatibility and addressing profiles. Discuss each unresolved decision with the owner before finalizing a technical chapter or authorizing implementation.

## Open issues

This is the sole current open-issue list. No separate Open_Issues file is used. Closed matters are reflected in the architecture and engineering history as appropriate.

| ID | Subsystem | Open decision or work |
|---|---|---|
| AM-001 | Controller | MCU/SDK, portability boundary, Flash/RAM/PSRAM, GPIO, DMA, timing and ADC budgets; stable performance target and board selection |
| AM-002 | Power | Total and per-port load envelope, MOSFET/driver, DC/DC, connectors, wiring, fuse selection/coordination, inrush, thermal and shutdown verification |
| AM-003 | LED transport | Supported protocols, pixel/RGB/RGBW formats, mixed strip policies, electrical levels, cable integrity, backup DATA, parallel output synchronization |
| AM-004 | Telemetry | ADC protection on input voltage channel, current sensor range/accuracy, 1-Wire timing/roles, calibration, energy model and diagnostics |
| AM-005 | Safety | Warning/trip/recovery limits, invalid sensor policy, startup/brownout/reset behavior, coordinated protective response |
| AM-006 | Control | Targeting scenes/ports, state ownership, grouping changes, commands and feedback |
| AM-007 | Input/audio | Physical controls, optional-equipment policies, audio source, offline voice resource budget, replies and session behavior |
| AM-008 | Animation | Effect compatibility/catalogue, scaling, non-regression, shared timebase, per-effect state, capacity and timing targets |
| AM-009 | Communication | ENP compatibility and transports, discovery, security, RVH behavior, coexistence |
| AM-010 | Configuration | Schema, provisioning, update, mapping/validation, versioning and hardware limits |
| AM-011 | Maintenance | Firmware/configuration/audio update, model storage, OTA/rollback, version compatibility and recovery |
| AM-012 | Project resources | Confirm human hours for initial planning and document preparation; no purchase evidence recorded |

## Evidence

[Verification Matrix](registers/Verification_Matrix.csv) lists initial planned checks. It is not a record of passed tests. [Engineering history](ENGINEERING_HISTORY.md) contains decisions and source links.
