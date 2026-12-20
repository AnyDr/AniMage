# LED system and data transport

[EN](../en/03_LED_Transport.md) | [RU](../ru/03_LED_Transport.md) | [DE](../de/03_LED_Transport.md)

Approved: four physical DATA outputs with concurrent transmission and independent output enable. A subset may be used. Each branch has an electrical index range and independent protocol profile to be defined; no arbitrary voltage/protocol claim. SN74HCT125N is a four-channel candidate with separate /OE; validate actual cable and logic compatibility. Disable DATA before removing branch power; enable after power stabilizes. Use a shared presentation time for combined scenes, allowing unequal cable and chain lengths. Final supported strip types, colour order, data format, backup line handling and output timing remain open. V1.5 reference: 888 WS2815, one chain, 30 FPS target. Two by 800 LEDs is an owner estimate, not a measured AniMage limit.

[AM-003 — PROJECT_STATUS](../PROJECT_STATUS.md) | [Level II](../../Design_Development/03_LED_Transport/Developing.md) | [Level III](../../Build_Development/03_LED_Transport/Developing.md)
