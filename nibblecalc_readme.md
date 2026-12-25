# NibbleCalc

NibbleCalc ist eine eigenständige Single-File-Webanwendung (`index.html`) für **Zahlensystem-Umwandlung**, **Lerntabellen mit Selbsttest** und **wissenschaftliches sowie technisches Rechnen** – vollständig im Browser und ohne externe Abhängigkeiten.

## Features

### 1. Zahlensystem-Umwandler & Inspector
- **Unterstützte Basen:** Binär (2), Oktal (8), Dezimal (10), Hexadezimal (16) und Base32 (32) mit `BigInt`-Präzision.
- **Bidirektionaler Betrieb:** Eingabe wahlweise links oder rechts, inkl. Tausch-Button (`Links ↔ Rechts`), Kopieren und Leeren.
- **Schnell-Presets:** Direkter Zugriff auf `0xFF`, `0xDEADBEEF`, `2¹⁶`, `2³²` und `0xCAFEBABE`.
- **ASCII / UTF-8-Spiegel:** Zeigt Byte-Werte und druckbare Zeichen an.
- **IEEE-754-Inspector:** Aufschlüsselung von Vorzeichen, Exponent und Mantisse für `Float32`, `Float64` und `Float16` (Näherung über `binary32`).
- **Rechenweg:** Ein- und ausblendbare Division-mit-Rest-Schritte für Basiswechsel.
- **URL-Hash-State:** Speichert Basis, Eingabewert, Design und Theme automatisch im Hash (`#bL=...&d=...&t=...`).

### 2. Lerntabellen & Lernmodus
- Referenztabellen für Wertebereiche `0–15`, `0–31` und `0–63` mit Live-Filter.
- Klick auf eine Zeile übernimmt den Wert direkt in den Umwandler.
- **Selbsttest / Quiz:** Zufällige Aufgaben (Dezimal, Binär, Hex) mit Punkteanzeige.

### 3. Taschenrechner & Spezial-Module
- **Wissenschaftlicher Rechner (fx-991DEX-Stil):** `DEG` / `RAD` / `GRAD`, `SHIFT`, Speicher (`STO`, `RCL`, `M+`, `MC`), Trigonometrie, Logarithmen, Potenzen, Fakultät und Tastaturkürzel (`Enter`, `Esc`, `Backspace` im Rechner-Tab).
- **Verlauf & Export:** Klickbare Rechenhistorie, Löschen und CSV-Export (`nibblecalc-history.csv`).
- **Spezial-Rechner:**
  - Subnetting & CIDR (IPv4)
  - Bitwise & Zweierkomplement (inkl. `ROL`, `ROR`, `Popcount`)
  - Einheiten & Datenraten (SI / IEC)
  - Modulare Arithmetik (inkl. `ggT`, `kgV`, modulares Inverses, Primzahlcheck)
  - Kombinatorik (`nPr`, `nCr`)
  - Lineare Algebra (`2×2` Determinante & Spur)

### 4. Designs & Hell-/Dunkel-Modus
Alle fünf Design-Stile unterstützen **Hell** und **Dunkel** sowie ein einzeiliges, nicht springendes Header-Menü:
1. **Terminal / CLI**
2. **Hardware-Lab**
3. **Tactile Braun**
4. **Bento-Grid**
5. **Glass-Minimal**

## Nutzung

1. `index.html` in einem modernen Browser öffnen (kein Build-Schritt erforderlich).
2. Über das Dropdown oben rechts den gewünschten Design-Stil wählen und mit `☀️ Hell` / `🌙 Dunkel` umschalten.
3. Optional einen Hash-Link teilen, um Zustand und Darstellung zu reproduzieren.

## Hinweise
- Im Projekt-Header sind die Matrikelnummern `3021404` und `3039113` hinterlegt.
- Die Clipboard-Funktion setzt je nach Browser einen sicheren Kontext (`https://` oder `localhost`) voraus.