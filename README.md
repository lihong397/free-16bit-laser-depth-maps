# Free 16-Bit Laser Engraving & CNC Depth Map Starter Pack

**4 genuine 16-bit single-channel grayscale PNG depth maps (65,536 height levels)** + **4 watertight binary `.STL` 3D relief meshes** + **starting LightBurn & xTool F1 Ultra parameters** — free for personal and commercial test engraving (CC0 / Public Domain sample assets).

Created by **[Depthva (aidepthmap.com)](https://aidepthmap.com/?utm_source=github.com)**.

![Depthva 16-Bit Depth Map Starter Pack](./cover-preview.png)

## Why True 16-Bit Depth Maps Matter for 3D Laser & CNC Engraving

Standard 8-bit grayscale images only have 256 brightness steps (`0–255`), which creates visible contour **stair-stepping (banding)** on curved surfaces like brass coins, wooden plaques, and portrait reliefs.

Every `*-16bit.png` file in this repository is a **verified 16-bit single-channel grayscale PNG** (`colorType = 0`, `bitDepth = 16`, up to 65,536 height levels) with pure `#000000` zeroed background so your laser never wastes passes engraving background noise.

> Want to check whether any depth map is genuinely 16-bit (or convert 8-bit PNGs with smooth 16-bit interpolation)? Try the free browser-based **[16-Bit Depth Map Bit-Depth Inspector & Converter](https://aidepthmap.com/16-bit-depth-map-generator?utm_source=github.com)**.

## Direct Downloads (CC0 Free Sample Pack)

| Subject | Recommended Target | True 16-Bit PNG | Watertight `.STL` |
| :--- | :--- | :--- | :--- |
| **Viking Wolf Medallion** | 40mm Brass / Challenge Coin | [`01-viking-wolf-brass-coin-16bit.png`](./01-viking-wolf-brass-coin-16bit.png) | [`01-viking-wolf-brass-coin.stl`](./01-viking-wolf-brass-coin.stl) |
| **Heraldic Lion Crest** | 40mm Brass / Copper Coin | [`02-lion-emblem-brass-coin-16bit.png`](./02-lion-emblem-brass-coin-16bit.png) | [`02-lion-emblem-brass-coin.stl`](./02-lion-emblem-brass-coin.stl) |
| **Mountain Pavilion Relief** | 100mm Walnut / Hardwood CNC & Diode | [`03-walnut-wood-bas-relief-16bit.png`](./03-walnut-wood-bas-relief-16bit.png) | [`03-walnut-wood-bas-relief.stl`](./03-walnut-wood-bas-relief.stl) |
| **Golden Retriever Portrait** | 60mm Slate / Wood / 3D Print | [`04-golden-retriever-portrait-16bit.png`](./04-golden-retriever-portrait-16bit.png) | [`04-golden-retriever-portrait.stl`](./04-golden-retriever-portrait.stl) |

## Starting Machine Parameters (Baseline Reference)

### 1. LightBurn 3D Sliced (30W–60W MOPA / Fiber Laser — 40mm Brass Coin)
- **Image Mode:** `3D Sliced`
- **Passes:** `128–256`
- **Speed:** `1500–2000 mm/s`
- **Power:** `85–95%`
- **Frequency:** `45–60 kHz` (cleaning pass every 25–30 layers at `2500 mm/s`, `30%`, `100 kHz`)
- **Line Interval:** `0.025 mm`
- Full walkthrough: **[LightBurn 3D Sliced Engraving Guide](https://aidepthmap.com/blog/lightburn-3d-engraving?utm_source=github.com)**

### 2. xTool F1 Ultra (20W Fiber IR — 40mm Brass Coin)
- **Mode:** `3D Emboss` (XCS)
- **Power:** `90%` | **Speed:** `1200 mm/s` | **Layers:** `150–200` | **Frequency:** `40–50 kHz`
- Full walkthrough: **[xTool F1 Ultra 3D Emboss Guide](https://aidepthmap.com/blog/xtool-3d-engraving?utm_source=github.com)**

### 3. CNC Router & 3D Printing (`.STL` Files)
- Import any `.stl` directly into **Vectric Aspire**, **Carveco**, **Carbide Create Pro**, **Bambu Studio**, **PrusaSlicer**, or **Cura**.
- All `.STL` files are **watertight (manifold) with a solid flat base** — ready to slice or toolpath immediately.
- Full CNC guide: **[CNC Bas-Relief Depth Map Guide](https://aidepthmap.com/blog/cnc-bas-relief-depth-map-guide?utm_source=github.com)**

## Generate Custom Depth Maps & 3D Reliefs From Your Own Photos

- **[AI Depth Map Generator](https://aidepthmap.com/?utm_source=github.com)** — Turn any photo into a clean `#000000`-background depth map with instant 3D material preview (Brass / Walnut / Plaster / Lithophane).
- **[3D Relief Generator (Photo & Text to Bas-Relief)](https://aidepthmap.com/3d-relief-generator?utm_source=github.com)** — Create 4K–8K coin medallions, wood plaques, and portrait bas-reliefs from photos or text prompts.
- **[Depth Map for Laser Engraving](https://aidepthmap.com/depth-map-for-laser-engraving?utm_source=github.com)** — Export smooth 16-bit grayscale PNGs tuned for LightBurn & xTool.
- **[Free Depth Map to STL Converter](https://aidepthmap.com/depth-map-to-stl?utm_source=github.com)** — 100% browser-based, no sign-up required; set exact width/height/base in millimeters and export watertight binary `.STL`.
- **[Best AI Depth Map Generators Comparison (2026)](https://aidepthmap.com/blog/best-ai-depth-map-generators?utm_source=github.com)** — Technical benchmark comparing 16-bit export, background removal, and STL workflows.

## License

All 4 sample depth maps and `.STL` models in this starter pack are released under **CC0 1.0 Universal (Public Domain)** — test, engrave, carve, and 3D print freely!

## Deutsch (German Guide & Tools)

Die vollständige deutschsprachige Dokumentation findest du in **[README.de.md](./README.de.md)**.

- **[3D-Lasergravur Tiefenkarte (16-Bit PNG)](https://aidepthmap.com/de/depth-map-for-laser-engraving?utm_source=github.com)** – LightBurn 3D Sliced & xTool F1 Ultra XCS 3D Emboss
- **[Tiefenkarte aus Foto erstellen (KI)](https://aidepthmap.com/de?utm_source=github.com)** · **[3D-Relief Generator](https://aidepthmap.com/de/3d-relief-generator?utm_source=github.com)** · **[Bild in STL umwandeln (kostenlos & lokal)](https://aidepthmap.com/de/depth-map-to-stl?utm_source=github.com)**
- **[3D Lithophan-Generator (DSGVO-lokal, 5 Formen)](https://aidepthmap.com/de/lithophane-maker?utm_source=github.com)** · **[16-Bit-PNG-Prüfer](https://aidepthmap.com/de/16-bit-depth-map-generator?utm_source=github.com)**
- Deutsche Praxis-Anleitungen: **[xTool F1 Ultra](https://aidepthmap.com/de/blog/xtool-3d-engraving?utm_source=github.com)** · **[LightBurn 3D Sliced](https://aidepthmap.com/de/blog/lightburn-3d-engraving?utm_source=github.com)** · **[CNC Vectric & Estlcam](https://aidepthmap.com/de/blog/cnc-bas-relief-depth-map-guide?utm_source=github.com)** · **[Lithophan Slicer-Profile](https://aidepthmap.com/de/blog/lithophane-slicer-settings-bambu-cura-prusa?utm_source=github.com)**

## Português do Brasil (Guia Completo e Ferramentas 16-Bit)

Este pacote gratuito (**CC0 1.0 — uso pessoal e comercial liberado**) inclui **4 mapas de profundidade PNG de 16 bits reais** (`Color Type = 0`, 65.536 níveis contínuos sem efeito escada/banding) e **4 malhas `.STL` binárias 2-Manifold estanques** (0 arestas abertas, base plana em `Z = 0`) prontas para **LightBurn 3D Sliced**, **xTool F1 Ultra (XCS 3D Emboss)**, lasers fibra MOPA (30W–60W), CNC (**Vectric Aspire / Carveco / Estlcam**) e impressão 3D.

- **[Depth Map para Gravação a Laser 3D (16-Bit)](https://aidepthmap.com/pt-BR/depth-map-for-laser-engraving?utm_source=github.com)** — Amostras grátis + parâmetros LightBurn 3D Sliced, MOPA (limpeza a cada 5–15 camadas, ângulo 37°) e xTool F1 Ultra
- **[Transformar Imagem em STL Grátis (PNG/JPG para STL 2-Manifold)](https://aidepthmap.com/pt-BR/depth-map-to-stl?utm_source=github.com)** — 100% local no navegador (0 upload, sem cadastro), escala exata em mm
- **[Verificador PNG 16-Bit Real (IHDR + IDAT) e Conversor Anti-Banding](https://aidepthmap.com/pt-BR/16-bit-depth-map-generator?utm_source=github.com)** — Audite profundidade nominal vs efetiva (>256 níveis) para laser, CNC, Blender e Unreal Engine
- **[Litofania 3D Online Grátis (Prévia LED 2700K–6500K + IA)](https://aidepthmap.com/pt-BR/lithophane-maker?utm_source=github.com)** — 6 formatos incluindo Arco autoportante (90°–180°)
- **[Transformar Imagem em 3D e Baixo-Relevo IA até 4K](https://aidepthmap.com/pt-BR/3d-relief-generator?utm_source=github.com)** — Moedas de latão e placas CNC de madeira com fundo preto puro `#000000`
- **[Depth Map Generator IA (Mapa de Profundidade)](https://aidepthmap.com/pt-BR?utm_source=github.com)** — Converta fotos comuns em mapas de altura 16-bit com prévia 3D PBR
