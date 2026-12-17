# Open Aluminum Engineering Plans — Frame & Tether

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25312597.svg)](https://doi.org/10.5281/zenodo.25312597) [![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC_BY--NC--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)


Free, fabrication-ready **4040 and 8080 extruded-aluminum engineering plans** published by [Frame & Tether](https://frameandtether.com/open-plans) under **CC BY-NC-SA 4.0** for personal DIY builds.

Every open plan in this repository includes:
- Complete **extrusion cut lists & bills of materials** (`.csv` + `.xlsx`)
- **Millimeter hole, slot, and miter coordinates** (with T-nut pre-load maps)
- **Printable multi-page PDF assembly manuals** (`.pdf`)
- **Verified clearance, bolt-depth, and structural boundary notes**

---

## Published Open Plans

| # | Plan | Profile System | Assembled Size (mm) | Key Engineering Spec | Direct Files |
|---|---|---|---|---|---|
| **01** | [**Foldable 4040 Stealth Bench**](plans/01-foldable-4040-stealth-bench/) | EU 4040 Heavy (Slot 8, wall ≥ 2.2 mm) | `1200 × 560 × 480` (folds to `175 mm`) | Zero-interference 40 mm recessed 3-notch steel rack (`34 < 40 mm`), 26-item BOM, 8 × DIN 580 M8 anchors | [README](plans/01-foldable-4040-stealth-bench/README.md) · [PDF](plans/01-foldable-4040-stealth-bench/foldable-4040-stealth-bench-manual.pdf) · [CSV](plans/01-foldable-4040-stealth-bench/foldable-4040-stealth-bench-bom.csv) · [XLSX](plans/01-foldable-4040-stealth-bench/foldable-4040-stealth-bench-bom.xlsx) |
| **02** | [**8080 9-Ring Portal Gantry**](plans/02-8080-9-ring-portal-gantry/) | EU 8080 Heavy (Slot 8 / Slot 10, wall ≥ 3.0 mm) | `2080 × 833.1 × 2140` (`1920 × 2060` clear opening) | Zero-shortage `2 × 6000 mm` 45° back-to-back stock nesting (88.8% yield), 105-T-nut map, split `M8×20`/`M8×16` bolt-depth rule, 16-item BOM | [README](plans/02-8080-9-ring-portal-gantry/README.md) · [PDF](plans/02-8080-9-ring-portal-gantry/8080-9-ring-portal-gantry-manual.pdf) · [CSV](plans/02-8080-9-ring-portal-gantry/8080-9-ring-portal-gantry-bom.csv) · [XLSX](plans/02-8080-9-ring-portal-gantry/8080-9-ring-portal-gantry-bom.xlsx) |

---

## Visual Previews

### Open Plan #01 — Foldable 4040 Stealth Bench (Rev 2.0)
<p>
  <a href="plans/01-foldable-4040-stealth-bench/README.md">
    <img src="plans/01-foldable-4040-stealth-bench/images/01-incline.webp" width="48%" alt="Foldable 4040 stealth bench raised to 30 degrees">
    <img src="plans/01-foldable-4040-stealth-bench/images/02-flat-stealth.webp" width="48%" alt="Foldable 4040 stealth bench closed flat in stealth mode">
  </a>
</p>

- Interactive web edition (13 languages): [https://frameandtether.com/open-plans/foldable-4040-stealth-bench](https://frameandtether.com/open-plans/foldable-4040-stealth-bench)
- Plain-text Markdown edition: [https://frameandtether.com/open-plans/foldable-4040-stealth-bench.md](https://frameandtether.com/open-plans/foldable-4040-stealth-bench.md)

### Open Plan #02 — 8080 9-Ring Portal Gantry (Rev 2.0)
<p>
  <a href="plans/02-8080-9-ring-portal-gantry/README.md">
    <img src="plans/02-8080-9-ring-portal-gantry/images/01-studio-hero.webp" width="48%" alt="Black anodized EU 8080 9-ring portal gantry in a dark architectural studio">
    <img src="plans/02-8080-9-ring-portal-gantry/images/02-iso-front-left.webp" width="48%" alt="Isometric CAD rendering of the 8080 9-ring portal gantry">
  </a>
</p>

<p>
  <img src="plans/02-8080-9-ring-portal-gantry/images/04-blueprint-orthographic.webp" width="100%" alt="Orthographic dimensions, 45-degree miter geometry, and T-slot bolt depth stack-up">
</p>

- Interactive web edition (13 languages): [https://frameandtether.com/open-plans/8080-9-ring-portal-gantry](https://frameandtether.com/open-plans/8080-9-ring-portal-gantry)
- Plain-text Markdown edition: [https://frameandtether.com/open-plans/8080-9-ring-portal-gantry.md](https://frameandtether.com/open-plans/8080-9-ring-portal-gantry.md)

---

## Programmatic Access for AI Agents & Planning Tools

Both open plans (all BOM rows, millimeter coordinates, assembly steps, and direct download URLs in 13 languages) are also served via our public, zero-auth **Model Context Protocol (MCP)** server and REST API:
- **MCP Endpoint (Streamable HTTP)**: `https://tools.frameandtether.com/mcp` (`get_open_plans` tool)
- **REST Endpoint**: `POST https://tools.frameandtether.com/v1/open-plans`
- **MCP Open-Source Repo**: [frameandtether/frame-and-tether-mcp](https://github.com/frameandtether/frame-and-tether-mcp)
- **Full Site AI Index**: [https://frameandtether.com/llms.txt](https://frameandtether.com/llms.txt)

---

## Custom Studio Fabrication

Prefer not to source laser-cut steel racks, precision mitered 8080 extrusions, custom anodizing, or leather upholstery yourself? Request a custom quote with your room dimensions and preferred finish at [https://frameandtether.com/contact](https://frameandtether.com/contact?type=defined#inquiry).

## License & Safety Disclaimer

Released under [CC BY-NC-SA 4.0](LICENSE). Personal DIY builds and attributed non-commercial adaptations are free; commercial manufacture or resale requires written permission from Frame & Tether. Always verify local alloy grade, wall thickness, bolt depth, torque, and anchoring before applying loads.
