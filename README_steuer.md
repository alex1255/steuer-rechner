# 🧾 Anlage N Rechner

Ein einfacher, lokaler Rechner für die **Anlage N** der deutschen Steuererklärung — speziell für Berlin.

![Screenshot](screenshot.png)

## Was berechnet der Rechner?

- 🚗 **Entfernungspauschale** (Pendlerpauschale) — basierend auf echten Bürotagen und Kilometern
- 🏠 **Homeoffice-Pauschale** — 6 € pro Tag, maximal 210 Tage
- 📅 Berliner **Feiertage** werden automatisch vom Steuerjahr abgezogen
- 🏖️ **Urlaubstage** und 🤒 **Krankheitstage** sind abziehbar
- 📋 **Zusammenfassung** mit den richtigen Zeilennummern der Anlage N zum Abtippen

## Benutzung

Einfach die `steuer.html` im Browser öffnen — **kein Server, keine Installation nötig**.

1. Steuerjahr wählen (2015–2035)
2. Urlaubstage und Krankheitstage eingeben
3. Wochenmuster anklicken (welche Tage Büro, welche Homeoffice)
4. Entfernung zur Arbeit eingeben
5. Fertig — alle Werte werden live berechnet

## Steuerliche Hinweise

| Pauschale | Satz | Maximum |
|-----------|------|---------|
| Entfernungspauschale (bis 20 km) | 0,30 € × km × Fahrtage | — |
| Entfernungspauschale (ab 21 km) | 0,38 € × km × Fahrtage | — |
| Homeoffice-Pauschale | 6,00 € × HO-Tage | 1.260 € (210 Tage) |

> **Hinweis:** Dieses Tool ersetzt keine Steuerberatung. Alle Angaben ohne Gewähr.

## Technisches

- Reine HTML/CSS/JS Datei — keine Abhängigkeiten, kein Framework
- Funktioniert offline
- Berliner Feiertage inkl. beweglicher Feiertage (Ostern, Pfingsten etc.)

## Lizenz

MIT — mach damit was du willst.

---
*von Alex*
