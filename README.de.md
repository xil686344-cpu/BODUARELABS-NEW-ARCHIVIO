[🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | 🇩🇪 **Deutsch**

# ★ Archivio

![Archivio: einfügen, ablegen, verleihen, finden](docs/screenshot-archivio-de.png)

![Archivio-Demo: einfügen, ablegen, verleihen, suchen — Schritt für Schritt](docs/demo-archivio-de.gif)

Web-App, deine **lokale Dokumentenablage mit Fundstellen**: Text einfügen, Aktenzeichen und Datum automatisch erkennen — Raum/Regal/Kiste notieren, damit du das Original findest, Verleih im Blick (wer hat was), Monats- + Typ-Diagramme, Tag-Suche und CSV-Export. Alles bleibt auf deinem Gerät. Läuft auf **Mac, PC, iOS und Android**. ★ BoduareLabs ©.

## Funktionen

- 🧾 Texteingabe-Auswertung: Titel, Daten (DE + ISO), Protokolle/Codes (Prot./AZ/Nr.)
- 📦 Fundstelle pro Dokument: Raum / Regal / Kiste — kein Original geht verloren
- 🤝 Verleih: Status + Person, Rückgabe per Tipp, Reiter Verliehen mit wer-hat-was
- ⚠️ Warnung vor sensiblen Daten (IBAN, Telefone, Steuernummern) vor dem Speichern
- 📤 CSV-Export, 🌐 5 UI-Sprachen, null Abhängigkeiten, installierbar, 100 % offline

## Schnellstart

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Archivio.git
cd BoduareLabs-NEW-Archivio
```

1. Öffne `index.html` (oder `python3 server.py`).
2. + Neu: Text einfügen, Auswerten drücken, Fundstelle angeben, Speichern.
3. Verliehen zeigt wer-hat-was; Archiv zeigt Summen und Diagramme; Suche filtert nach Text oder Tag.

## Datenschutz

Alles bleibt auf deinem Gerät (localStorage). Interne Doku auf Italienisch.

## Monterey auf Mac Pro 2013 (Trashcan): TIPPS und WORKAROUNDS

Gedacht für diesen Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — 6-Kern-Xeon, 64 GB RAM, doppelte AMD FirePro D500 — mit macOS Monterey (12.x)**, dem letzten offiziellen macOS für dieses Gerät. Catalina wird weiterhin unterstützt: unten zusätzliche Hinweise für Monterey.

- **Browser**: Auf Monterey aktuelles Chrome oder Firefox (Safari 16 reicht für Basics; Mikro und Diktat laufen auf Chrome am besten). Alles läuft lokal: `index.html` öffnen oder `python3 server.py 808X`, dann http://localhost:808X.
- **Mikrofon**: Im Browser in Systemeinstellungen → Datenschutz & Sicherheit erlauben; Diktat nutzt die Browser-Stimme.
- **Installierbar und offline**: Auf iPhone/Android Teilen → Zum Home-Bildschirm; auf Mac/PC als Offline-Seite. Kein Konto, keine Cloud.
- **WORKAROUND Ports**: Falls der Port belegt ist, ändern (`python3 server.py 8085`) oder die andere App schließen — der Trashcan Pack nutzt 8081–8098.

## Lizenz

**MIT © 2026 BoduareLabs** — Volltext in [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
