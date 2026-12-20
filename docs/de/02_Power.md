# Stromversorgung und Leistungsmanagement

[EN](../en/02_Power.md) | [RU](../ru/02_Power.md) | [DE](../de/02_Power.md)

Freigegeben: 12/24 V DC am Eingang, vier separat schaltbare Zweige mit Eingangsspannung, keine 5-V-Streifenversorgung im Grundentwurf. Die Elektronik benötigt geeignete geregelte Spannungen. Ein gemeinsamer Eingangsstromsensor vor allen Verbrauchern. Jeder Ausgang erhält eine zu Last und Leitungen passende DC-Sicherung. High-Side-Schaltung aus HoneyComb ist ein Kandidat; die unabhängige DATA-/Versorgungssequenz bleibt erhalten. MOSFET, Treiberversorgung, Wandler, Transienten, Einschaltstrom, Stecker und Schutzkoordination prüfen. LTC7001 VCC darf nicht direkt an 24 V liegen. IRLB3036PBF, LTC7001, LMR33630 und LMR36520 sind Kandidaten. Leistungsgrenzen sind offen.

[AM-002 — PROJECT_STATUS](../PROJECT_STATUS.md) | [Level II](../../Design_Development/02_Power/Developing.md) | [Level III](../../Build_Development/02_Power/Developing.md)
