# Pelu macOS 0.34 und 0.37 – Vergleich am 20. Dezember 2026

## Was gebaut und gestartet wurde

- Zwei getrennte lokale Apps wurden gebaut: 0.34 aus dem gefundenen vollständigen 0.34-Quellcode und 0.37 aus der ausdrücklich als Rekonstruktion markierten Kopie.
- Die Testkopien liegen zusätzlich unter `~/Applications/Pelu 0.34 Vergleich.app` und `~/Applications/Pelu 0.37 Rekonstruktion.app`. Beide wurden geöffnet und separat auf gültige Ad-hoc-Signaturen geprüft.
- Die bestehende `/Applications/Pelu.app` wurde nicht ersetzt.
- Beide Test-Apps melden ihre korrekte Bundle-Version und Build-Nummer (`0.34`/`34`, `0.37`/`37`). Beide sind auf diesem Apple-Silicon-Mac arm64-Builds und bestehen `codesign --verify --deep --strict` mit lokaler Ad-hoc-Signatur.
- Beide Test-Apps ließen sich öffnen und zeigten dieselbe leere Pelû-Startansicht. Es wurden keine Ordner oder Notizen angelegt.
- Zusätzlich wurde die installierte `/Applications/Pelu.app` geprüft: 0.37/37, Universal-Binary (Intel und Apple Silicon); ihre Signatur ist lokal ad hoc.

## Gleiche Tests auf beiden Quellständen

| Test | 0.34 | rekonstruierte 0.37 |
| --- | --- | --- |
| Autosave, Konflikte, externe Änderungen, Latin-1 | Bestanden | Bestanden |
| Backup, versteckte Dateien, Duplikate, Archivprüfung | Bestanden | Bestanden |

Im Autosave-Test-Runner wurden eine fehlende Test-Hilfsfunktion, die feste Intel-Zielarchitektur und ein gemeinsam genutzter Swift-Modulcache behoben. Diese Anpassungen betreffen den Test-Runner.

## Quellcodevergleich

Zwischen dem gefundenen `main.swift` 0.34 und der rekonstruierten `main.swift` 0.37 sind nur die Versionsanzeige und der Titel eines Testfensters geändert. Die Build-Metadaten sind ebenfalls auf 0.37/37 gesetzt. Die Tests bestätigen die ausgewählten Funktionen, aber nicht, dass alle Funktionen mit Apples Original-Build 0.37 übereinstimmen.

Der originale 0.37-Quellcode wurde in den lokalen Suchorten nicht gefunden. Deshalb ist dieser Vergleich **kein Nachweis der Originaländerungen von 0.34 zu 0.37**. Die zusätzliche 0.37-App-Binärdatei lässt sich ohne Originalquellcode nicht zuverlässig in Quellcode zurückverwandeln.
