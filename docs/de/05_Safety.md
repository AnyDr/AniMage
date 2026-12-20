# Schutzsystem

[EN](../en/05_Safety.md) | [RU](../ru/05_Safety.md) | [DE](../de/05_Safety.md)

Freigegeben: eine Sicherung je Port, gemeinsame Strom-/Spannungstelemetrie, lokale MOSFET-Temperaturüberwachung und globale MCU-/Gehäusetemperaturüberwachung. Bei lokaler Überhitzung den Port abschalten, bei globaler Überhitzung die LED-Last vollständig abschalten. Safety-/Control-Zuständigkeit, Watchdog und Diagnose von HoneyComb als Grundlage erhalten. Vorschlag: bestätigter Gesamtüberstrom oder unzulässige Spannung schalten alle Ausgänge ab; hardwareseitiges OFF bei Reset/Brownout nachweisen. Grenzwerte, Schutzkoordination, Sensorfehler und Wiederanlauf bleiben offen. Softwareüberwachung allein belegt keinen Leiter-/Kurzschlussschutz; Prüfnachweise sind erforderlich.

[AM-005 — PROJECT_STATUS](../PROJECT_STATUS.md) | [Level II](../../Design_Development/05_Safety/Developing.md) | [Level III](../../Build_Development/05_Safety/Developing.md)
