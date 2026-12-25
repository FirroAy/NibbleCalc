# NibbleCalc (`0xF`)

Zahlensystem-Umwandler, Lerntabellen & Taschenrechner als Single-Page-Webanwendung (`index.html`).

Matrikelnummern: `3021404`, `3039113`

## Features

- **Mobil-optimiert & Touch-freundlich**: Responsives Layout für Smartphones, 2×2-Navigation auf kleinen Screens, größere Tasten und Safe-Area-Unterstützung

- **Bidirektionaler Zahlensystem-Umwandler**
  - Unterstützt Binär (Basis 2), Oktal (Basis 8), Dezimal (Basis 10), Hexadezimal (Basis 16) und Base32 (Basis 32)
  - BigInt-präzise Umrechnung in beide Richtungen inklusive Live-Übersicht, Präfix-Erkennung (`0b`, `0o`, `0x`), Kopieren und Leeren
- **Lerntabellen & Referenz**
  - Tabellen für die Wertebereiche `0–15`, `0–31` und `0–63` mit Suchfilter
  - Klick auf eine Zeile lädt den Wert direkt in den Umwandler
  - Kompakte Spickzettel zu Zweierpotenzen, Hex-Nibbles und Präfixen
- **Taschenrechner**
  - Wissenschaftlicher Rechner (fx-991DEX-orientiert) mit `SHIFT`, `DEG`/`RAD`/`GRAD`, Speicher (`STO`, `RCL`, `M+`, `MC`), `Ans` und Tastatursteuerung
  - Weitere Spezialrechner über das Dropdown: Subnetting & CIDR (IPv4), Bitwise & Zweierkomplement, Einheiten & Datenraten (SI/IEC), Modulare Arithmetik (ggT/kgV), Kombinatorik sowie Lineare Algebra (2×2)

## Nutzung

1. `index.html` direkt in einem modernen Browser öffnen (kein Build-Schritt erforderlich).
2. Über die Tabs oben zwischen **Umwandler**, **Lerntabelle**, **Beides** und **Taschenrechner** wechseln.
