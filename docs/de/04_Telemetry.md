# Telemetrie und Sensoren

[EN](../en/04_Telemetry.md) | [RU](../ru/04_Telemetry.md) | [DE](../de/04_Telemetry.md)

Freigegeben: ein gemeinsamer Eingangsstromsensor und ein Spannungsmesskanal. Daraus DC-Leistung und Energie ermitteln; ein Netzteilverlustmodell ist offen. Der ADC-Teiler benötigt einen noch zu entwickelnden Fehlerschutz. 150 kΩ / 10 kΩ / 100 nF ist nur ein ungeschütztes Diskussionsbeispiel. Geteilten oberen Widerstand, unabhängige Spannungsbegrenzung und Strombegrenzung untersuchen; Verhalten bei stromlosem MCU, Bauteilfehlern, Genauigkeit und Transienten prüfen. Sechs Temperaturkanäle: vier MOSFET-Gehäuse, Gehäuseluft und MCU-Chip (native Funktion prüfen). Fünf extern gespeiste 1-Wire-Sensoren teilen den Bus; GX18B20S oder kompatibler Kandidat, ROM-IDs den Rollen zuordnen. Fünf Sensoren, Busfehler und Datenalter prüfen. Der theoretische Adressraum ist keine nachgewiesene elektrische Busgrenze.

[AM-004 — PROJECT_STATUS](../PROJECT_STATUS.md) | [Level II](../../Design_Development/04_Telemetry/Developing.md) | [Level III](../../Build_Development/04_Telemetry/Developing.md)
