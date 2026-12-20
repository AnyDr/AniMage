# LED-System und Datenübertragung

[EN](../en/03_LED_Transport.md) | [RU](../ru/03_LED_Transport.md) | [DE](../de/03_LED_Transport.md)

Freigegeben: vier physische DATA-Ausgänge mit paralleler Übertragung und unabhängiger Freigabe. Teilbelegung ist möglich. Jeder Zweig erhält einen elektrischen Indexbereich und ein noch festzulegendes Protokollprofil. SN74HCT125N ist ein Kandidat mit vier getrennten /OE-Eingängen; Kabel und Logikpegel prüfen. DATA vor Abschalten der Versorgung sperren und erst nach Stabilisierung wieder freigeben. Kombinierte Szenen benötigen eine gemeinsame Präsentationszeit; unterschiedliche Kabel- und Kettenlängen berücksichtigen. Streifentypen, RGB/RGBW, Farbreihenfolge, Backup-DATA und Timing sind offen. V1.5-Referenz: 888 WS2815, eine Kette, 30 FPS Ziel. 2 × 800 LEDs ist eine Schätzung des Eigentümers, keine gemessene AniMage-Grenze.

[AM-003 — PROJECT_STATUS](../PROJECT_STATUS.md) | [Level II](../../Design_Development/03_LED_Transport/Developing.md) | [Level III](../../Build_Development/03_LED_Transport/Developing.md)
