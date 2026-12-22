# Kostenloses 16-Bit Lasergravur-, CNC- & 3D-Druck-Tiefenkarten-Starterpaket (CC0)

> [English README](./README.md) · **Deutsch (README.de.md)**

**4 echte 16-Bit-Einzelkanal-Graustufen-PNG-Tiefenkarten (65.536 Höhenstufen, Color Type 0)** + **4 wasserdichte 2-Manifold-Binär-`.STL`-3D-Reliefs (0 offene Kanten)** + **praxiserprobte Startwerte für LightBurn 3D Sliced, xTool F1 Ultra XCS 3D Emboss & Estlcam / Vectric CNC** – 100 % kostenlos für private und kommerzielle Testgravuren (CC0 1.0 / Public Domain).

Erstellt von **[Depthva (aidepthmap.com/de)](https://aidepthmap.com/de?utm_source=github.com)**.

![Depthva 16-Bit Tiefenkarten Starterpaket](./cover-preview.png)

## Warum echte 16-Bit-Tiefenkarten (Color Type 0) für Laser & CNC entscheidend sind

Herkömmliche 8-Bit-Graustufenbilder besitzen nur 256 Helligkeitsstufen (`0–255`). Beim tiefen Lasergravieren (128–256 Durchgänge) oder 3D-CNC-Fräsen entstehen dadurch sichtbare **Höhenlinien-Treppen (Banding)** auf runden Flächen wie Messingmünzen, Porträts oder Walnuss-Holzreliefs.

Jede `*-16bit.png`-Datei in diesem Paket ist eine **verifizierte 16-Bit-Einzelkanal-Graustufen-PNG** (`Color Type = 0`, `Bit Depth = 16`) mit reinem `#000000`-Hintergrund (Höhenwert 0), damit der Laser keine Zeit mit Hintergrundrauschen verschwendet.

> Sie möchten prüfen, ob eine Tiefenkarte wirklich 16-Bit enthält oder nur hochskaliertes 8-Bit ist? Nutzen Sie den kostenlosen, lokalen **[16-Bit-PNG-Prüfer & Konverter](https://aidepthmap.com/de/16-bit-depth-map-generator?utm_source=github.com)** direkt im Browser (ohne Upload).

## Direkter Download (CC0 Gratis-Testpaket)

| Motiv | Empfohlene Anwendung | Echte 16-Bit-PNG | Wasserdichte `.STL` |
| :--- | :--- | :--- | :--- |
| **Wikinger-Wolf-Medaillon** | 40 mm Messingmünze (xTool F1 Ultra / MOPA) | [`01-viking-wolf-brass-coin-16bit.png`](./01-viking-wolf-brass-coin-16bit.png) | [`01-viking-wolf-brass-coin.stl`](./01-viking-wolf-brass-coin.stl) |
| **Löwen-Wappen-Relief** | 40 mm Messing- / Kupfermünze | [`02-lion-emblem-brass-coin-16bit.png`](./02-lion-emblem-brass-coin-16bit.png) | [`02-lion-emblem-brass-coin.stl`](./02-lion-emblem-brass-coin.stl) |
| **Bergpavillon-Flachrelief** | 100 mm Walnuss / Hartholz CNC & Diode | [`03-walnut-wood-bas-relief-16bit.png`](./03-walnut-wood-bas-relief-16bit.png) | [`03-walnut-wood-bas-relief.stl`](./03-walnut-wood-bas-relief.stl) |
| **Golden-Retriever-Porträt** | 60 mm Schiefer / Holz / 3D-Druck | [`04-golden-retriever-portrait-16bit.png`](./04-golden-retriever-portrait-16bit.png) | [`04-golden-retriever-portrait.stl`](./04-golden-retriever-portrait.stl) |

## Praxiserprobte Startwerte (Laser, CNC & 3D-Druck)

### 1. xTool F1 Ultra (20 W Faserlaser IR – 40 mm Messingmünze)
- **Modus:** `3D Emboss` in xTool Creative Space (XCS)
- **Leistung:** `88–95 %` | **Tempo:** `800–1.100 mm/s` | **Ebenen:** `128–256` | **Frequenz:** `30–50 kHz`
- **Reinigungsdurchgang:** Alle 20 Ebenen zum Entfernen von Messingschlacke
- Komplette deutsche Anleitung: **[xTool F1 Ultra 3D-Gravur Anleitung](https://aidepthmap.com/de/blog/xtool-3d-engraving?utm_source=github.com)**

### 2. LightBurn 3D Sliced (30 W–60 W MOPA / Faserlaser)
- **Bildmodus:** `3D Sliced` · **Durchgänge:** `200–256` · **Zeilenabstand:** `0,03–0,05 mm` · **Winkelschritt:** `37°`
- **Reinigungsdurchgang:** Alle 15–20 Schichten (`2.500–2.800 mm/s`, `35 %`, `100–120 kHz`)
- Komplette deutsche Anleitung: **[LightBurn 3D-Gravur Anleitung](https://aidepthmap.com/de/blog/lightburn-3d-engraving?utm_source=github.com)**

### 3. CNC-Fräsen (Estlcam, Vectric Aspire / VCarve, Carveco) & 3D-Druck
- Alle `.STL`-Dateien sind **wasserdicht (2-Manifold, 0 offene Kanten)** mit sauberer Basisplatte – sofort bereit für **Estlcam**, **Vectric VCarve/Aspire**, **Bambu Studio**, **UltiMaker Cura** und **PrusaSlicer**.
- Komplette deutsche CNC-Anleitung: **[CNC 3D-Relief fräsen (Vectric & Estlcam)](https://aidepthmap.com/de/blog/cnc-bas-relief-depth-map-guide?utm_source=github.com)**

## Eigene Tiefenkarten, 3D-Reliefs, Lithophane & STLs online erstellen

- **[Tiefenkarte aus Foto erstellen (KI)](https://aidepthmap.com/de?utm_source=github.com)** – Depth Anything V2 + echte 16-Bit-PNG + Live-3D-Vorschau (Messing, Walnuss, Gips).
- **[3D-Lasergravur Tiefenkarte (16-Bit PNG)](https://aidepthmap.com/de/depth-map-for-laser-engraving?utm_source=github.com)** – Anti-Banding-Glättung & Presets für LightBurn und xTool F1 Ultra.
- **[3D-Relief & Flachrelief Generator](https://aidepthmap.com/de/3d-relief-generator?utm_source=github.com)** – 4K-Messingmünzen, Medaillen und Holztafeln aus Fotos oder Text.
- **[Bild in STL umwandeln (100 % kostenlos & lokal)](https://aidepthmap.com/de/depth-map-to-stl?utm_source=github.com)** – Ohne Anmeldung, ohne Server-Upload, wasserdichte 2-Manifold-STL mit Millimeter-Maßen.
- **[Kostenloser 3D Lithophan-Generator (DSGVO-lokal)](https://aidepthmap.com/de/lithophane-maker?utm_source=github.com)** – 5 Formen, Live-LED-Vorschau (2700K/4000K/6500K), optionales KI-Freistellen & aufrechte Z=0-STL ([Slicer-Guide für Bambu, Cura & Prusa](https://aidepthmap.com/de/blog/lithophane-slicer-settings-bambu-cura-prusa?utm_source=github.com)).
- **[Beste KI-Tiefenkarten-Generatoren 2026 im Vergleich](https://aidepthmap.com/de/blog/best-ai-depth-map-generators?utm_source=github.com)**

## Lizenz

Alle 4 Beispiel-Tiefenkarten und `.STL`-Modelle stehen unter **CC0 1.0 Universal (Public Domain)** – frei nutzbar für private und gewerbliche Testgravuren und 3D-Drucke.
