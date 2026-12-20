# Animation engine and geometry

[EN](../en/08_Animation_Engine.md) | [RU](../ru/08_Animation_Engine.md) | [DE](../de/08_Animation_Engine.md)

Approved inherited baseline: arbitrary planar Physical Map linking each (branch, LED index) to X/Y; optional Topology Map for segment membership and explicit relationships; one common coordinate scale with two uint16 coordinates, reference 0.1 mm, transformations at load time (Mirror X/Y before rotation 0–359 degrees). Hybrid Scale combines physical and relative effect parameters. Keep coordinate conversion out of per-pixel frame loops; prove arithmetic bounds. Independent and combined animations share appropriate timebases. HoneyComb's 19 selectable effects are references, subject to geometry capability audit. Effect availability behavior, stable FPS, buffer strategy and supported LED counts are open. V1.5 Hex Pulse is tied to 74 segments of 12 LEDs and requires explicit adaptation.

[AM-008 — PROJECT_STATUS](../PROJECT_STATUS.md) | [Level II](../../Design_Development/08_Animation_Engine/Developing.md) | [Level III](../../Build_Development/08_Animation_Engine/Developing.md)
