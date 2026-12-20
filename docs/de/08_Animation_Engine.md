# Animationsengine und Geometrie

[EN](../en/08_Animation_Engine.md) | [RU](../ru/08_Animation_Engine.md) | [DE](../de/08_Animation_Engine.md)

Freigegebene Ausgangsbasis: beliebige ebene Physical Map mit Zuordnung von Zweig und LED-Index zu X/Y; optionale Topology Map für Segmente und explizite Verbindungen. Gemeinsamer Maßstab und zwei uint16-Koordinaten, 0,1 mm für die Referenz; Transformation beim Laden (Mirror X/Y vor Drehung 0–359°). Hybrid Scale verbindet absolute und relative Effektparameter. Keine Koordinatenskalierung pro Pixel und Frame; Zahlenbereiche nachweisen. Unabhängige und gemeinsame Animationen verwenden passende Zeitbasen. Die 19 auswählbaren HoneyComb-Effekte dienen als Referenz, Kompatibilität ist zu prüfen. Effektverfügbarkeit, FPS, Puffer und maximale LED-Anzahl sind offen. Hex Pulse V1.5 ist an 74 Segmente zu je 12 LEDs gebunden und muss angepasst werden.

[AM-008 — PROJECT_STATUS](../PROJECT_STATUS.md) | [Level II](../../Design_Development/08_Animation_Engine/Developing.md) | [Level III](../../Build_Development/08_Animation_Engine/Developing.md)
