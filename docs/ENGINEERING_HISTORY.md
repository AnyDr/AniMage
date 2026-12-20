# AniMage — Engineering history

Start date — 2026-12-20

## 20 December 2026 · From HoneyComb to a reusable controller

### DEC-001 — AniMage as an evolutionary successor

The owner chose to begin an independent project named AniMage and reuse the proven intent and lessons of HoneyComb. The original geometry, MCU and LED protocol were fixed for the reference lamp. The new goal is replaceable hardware, peripherals and layout with a common spatial animation core. HoneyComb V2.0 planning had already introduced a Physical Map, optional Topology Map, compact scaled coordinates, hybrid effect scaling and load-time orientation. These concepts form the inherited design baseline; no AniMage experiments have yet been run.

### DEC-002 — Four physical ports with individual power

The owner specified four independently controlled output ports. Each port can render a separate animation or participate in a combined scene. A single input current measurement covers the system; there is no per-port current sensor. The owner selected 12/24 V DC and excluded 5 V strips from baseline hardware. Input voltage measurement is approved; protection of the MCU ADC against divider faults remains open.

### DEC-003 — Protection follows the affected load

Six temperature measurements were approved (four MOSFETs, enclosure air and MCU). Five external sensors share one 1-Wire bus. The owner approved a fuse per output to protect individual conductors/branches that cannot be distinguished by total current measurement. Ratings and time-current coordination remain design work. Existing HoneyComb shutdown, diagnostics and recovery principles are reference material.

### DEC-004 — Clean repository and three documentation languages

The owner approved a root with three language READMEs and directories only; rules and engineering resource records live under docs. Separate Level II and III directories are retained. The project status file is the only active open-issue list. Shared registers use English. No implementation or test authorization is implied by project initialization.

Sources: [V1.5 status](https://github.com/AnyDr/HoneyComb_1.5/blob/06e815143a8c7654f2afb8fbd7322c27b8da725f/docs/PROJECT_STATUS.md), [V2.0 planning](https://github.com/AnyDr/HoneyComb_1.5/blob/06e815143a8c7654f2afb8fbd7322c27b8da725f/docs/registers/V2_Hardware_Review.md), [HoneyComb history](https://github.com/AnyDr/HoneyComb_1.5/blob/06e815143a8c7654f2afb8fbd7322c27b8da725f/ENGINEERING_HISTORY.md).

Human time was initially unconfirmed. No actual purchase was recorded.


### DEC-005 — Single resource workbook

The owner supplied the reference workbook with the initial time records and approved one named XLSX for each project, with Purchases, Worklog and Analytics only. One row per new date is used for work time; corrections update the existing row. Existing historical period records are preserved. The workbook replaces the separate CSV journals and generator. The former files remain available in Git history. AM-012 is closed for the initial time records.
