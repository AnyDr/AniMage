# AniMage — Functional concept

Start date — 2026-12-20

## Purpose

Design a modular, all-in-one controller for complex spatial animations on configurable planar addressable LED installations. AniMage is an evolutionary successor to HoneyComb V1.0, V1.5 and the V2.0 planning work. The original projects remain independent.

## Scope

- A common application core with replaceable platform, LED transport, sensor and peripheral implementations.
- Four independently controlled physical output ports on the reference hardware; independent scenes and synchronized grouping. Configurations may use a subset of the ports.
- Supported installations use a defined LED profile and a physical address-to-position map. Shape and wiring order must not dictate the effect implementation.
- Installation configuration should permit replacement of supported components without code changes. New device classes may require drivers, electrical changes and qualification.
- Retain the proven intent of HoneyComb control, Safety, telemetry, Energy Meter, diagnostics, animation, local audio/voice and network interaction where applicable.
- Establish practical supported combinations of load, LED count, frame rate and resources by engineering calculations and measurement.

## Development method

Level I is the initial functional concept agreed with the owner in discussion. Level II is the conceptual design in [Design_Development](../Design_Development/README.md). Level III is the detailed design and action plan in [Build_Development](../Build_Development/README.md). Agreed technical requirements are maintained in the mirrored architecture chapters. Implementation starts only after the relevant action is authorized.

## Acceptance intent

Demonstrate independent and combined scenes, equivalent spatial rendering under a changed electrical map, a second supported layout, a replaceable LED or sensor driver and a minimum portable platform configuration. Define quantitative limits and qualify the complete active workload before claiming performance or safety. No numerical output capacity or MCU selection is approved yet.

See [PROJECT_STATUS](PROJECT_STATUS.md) for all open decisions and [sources](references/README.md) for inherited evidence.
