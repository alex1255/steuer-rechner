# 🧾 Anlage N Rechner

Ein einfacher, lokaler Rechner für die **Anlage N** der deutschen Steuererklärung — speziell für Berlin. Einfach die HTML-Datei im Browser öffnen, fertig.

![Screenshot](screenshot.png)

## Was berechnet der Rechner?

### Entfernungspauschale (Zeile 28–31)
- Berliner **Feiertage** werden automatisch vom Steuerjahr abgezogen
- **Urlaubs-, Krankheits- und Dienstreisetage** werden als Abzug (Zeile 28) berücksichtigt
- Berechnung nach km-Staffelung: 0,30 € bis 20 km, 0,38 € ab 21 km

### Homeoffice-Pauschale (Zeile 58 + 59)
- **Pro Wochentag** wählbar: Büro / Homeoffice / Büro+HO abends / kein Tag
- **Zeile 58** — reine HO-Tage (kein Bürobesuch)
- **Zeile 59** — Tage mit Büro UND Homeoffice (z.B. abends noch von zuhause gearbeitet) → Entfernungspauschale **und** HO-Pauschale!
- 6 € pro Tag, maximal 210 Tage (1.260 €)

### Weitere Werbungskosten (Zeile 54–64)
- 🌐 **Internet** — 20% des Jahresbetrags werden automatisch berechnet
- 💻 **Arbeitsmittel** — Headset, Monitor, Tastatur, Büromaterial etc.
- 📚 **Fortbildung** — Kurse, Fachbücher, Konferenzen
- 🏦 **Kontoführungsgebühr** — Pauschale vorausgefüllt
- ➕ **Sonstiges** — Bewerbungskosten etc.

### Zusammenfassung
Alle Werte mit den richtigen **Zeilennummern der Anlage N** zum Abtippen — inklusive Kopieren-Button.

## Benutzung

Einfach `steuer.html` im Browser öffnen — **kein Server, keine Installation nötig**.

1. Steuerjahr wählen (2015–2035)
2. Urlaubstage, Krankheitstage und Dienstreisetage eingeben
3. Wochenmuster per Klick einstellen (Büro / HO / Büro+HO / kein Tag)
4. Entfernung zur Arbeit eingeben
5. Weitere Werbungskosten eintragen
6. Zusammenfassung kopieren und in die Anlage N übertragen

## Steuerliche Hinweise

| Posten | Satz | Maximum |
|--------|------|---------|
| Entfernungspauschale (bis 20 km) | 0,30 € × km × Fahrtage | — |
| Entfernungspauschale (ab 21 km) | 0,38 € × km × Fahrtage | — |
| Homeoffice-Pauschale | 6,00 € × HO-Tage | 1.260 € (210 Tage) |
| Internet (beruflicher Anteil) | 20% des Jahresbetrags | 240 €/Jahr |
| Kontoführung | Pauschale | 16 €/Jahr |

> **Hinweis:** Dieses Tool ersetzt keine Steuerberatung. Alle Angaben ohne Gewähr. Im Zweifel einen Steuerberater zurate ziehen.

## Technisches

- Reine HTML/CSS/JS Datei — keine Abhängigkeiten, kein Framework, kein Server
- Funktioniert vollständig offline
- Berliner Feiertage inkl. beweglicher Feiertage (Ostern, Pfingsten, Christi Himmelfahrt etc.)
- Steuerjahre 2015–2035

## Lizenz

MIT — mach damit was du willst.

---
*von Alex*
