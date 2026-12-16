# Open Plan #02 — 8080 9-Ring Portal Gantry (Rev 2.0)

> **Web Specification (13 Languages)**: [https://frameandtether.com/open-plans/8080-9-ring-portal-gantry](https://frameandtether.com/open-plans/8080-9-ring-portal-gantry)  
> **Downloads**: [5-Page PDF Manual](8080-9-ring-portal-gantry-manual.pdf) · [Excel BOM (.xlsx)](8080-9-ring-portal-gantry-bom.xlsx) · [CSV Cut List (.csv)](8080-9-ring-portal-gantry-bom.csv)  
> **License**: CC BY-NC-SA 4.0 (Personal DIY builds)

| Metric | Specification |
|---|---|
| **Assembled footprint** | `2080 × 833.1 × 2140 mm` (`2080 × 841.1 × 2144 mm` w/ 4 mm caps) |
| **Clear opening** | `1920 × 2060 mm` (`997.8 mm` between D brace tips) |
| **Extrusion stock** | `2 × 6000 mm` EU 8080 Heavy bars (`10.66 m` used, `88.8%` yield) |
| **Fasteners & T-nuts** | `105` elongated slide-in T-nuts (`48 × M8×20` + `48 × M8×16` + `9` rings) |
| **Anchor points & mass** | `9 × DIN 580 M8` (Slot 10 may use M10) · `~63.6 kg` total (`~39 kg` upper portal lift) |
| **BOM items** | `16` |

<p>
  <img src="images/01-studio-hero.webp" width="32%" alt="8080 9-ring portal gantry in a dark architectural studio">
  <img src="images/02-iso-front-left.webp" width="32%" alt="Front-left isometric CAD view">
  <img src="images/03-iso-front-right.webp" width="32%" alt="Front-right isometric CAD view">
</p>

### Orthographic Blueprint, 45° Miter Geometry & Bolt Depth Stack-Up
<p>
  <img src="images/04-blueprint-orthographic.webp" width="100%" alt="Orthographic dimensions, 45-degree miter geometry, and 12.2 mm T-slot bolt stack-up check">
</p>

### Two-Bar 6000 mm Cutting & Back-to-Back 45° Stock Nesting Plan
<p>
  <img src="images/05-stock-nesting-plan.webp" width="100%" alt="Two-bar 6000 mm stock nesting plan with 88.8 percent yield">
</p>

---

## Engineering Highlights & Structural Boundaries

### Single-slot-system rule (Slot 8 or Slot 10)
Order all 8080 extrusions, slide-in T-nuts, tabbed gussets, and end caps in one matching 40-series slot system—either EU Slot 8 (8.2 mm slot, 40.0 mm pitch, wall >= 3.0 mm) or Bosch Rexroth Slot 10 (10.0 mm slot, 40.0 mm pitch). Never mix Slot 8 and Slot 10 parts, and never substitute 45-series brackets.

### Zero-bottoming split bolt lengths
EU 8080 slot depth is 12.2 mm. Cast 90-degree gussets F have 9 to 11 mm flanges requiring M8 x 20 bolts, while extruded 45-degree acute gussets G have 6 to 8 mm flanges requiring M8 x 16 bolts. Using M8 x 20 inside G bottoms out on the slot floor and falsely mimics full torque.

### Two-bar 6000 mm back-to-back 45-degree nesting
Total effective centerline extrusion length is 10.66 m. Bar #1 yields all straight cuts (2 x B + 2 x C = 5802 mm). Bar #2 cuts A plus mirrored 45-degree back-to-back braces (2 x D + 4 x E = 5062 mm nested), leaving about 938 mm spare for offcut trial cuts and wrench-clearance checks.

### Beam stiffness vs. front-face eye-bolt and tipping limits
Top braces D shorten the effective span to 1111 mm (0.61 mm mid-span deflection under 2000 N centered static load). However, horizontal front-face DIN 580 eye bolts act in cantilever shear on single T-slot lips (light or moderate static duty <= 40 kg/ring), and the empty 63.6 kg frame tips at ~120 N horizontal top pull. For heavy or overhead dynamic loads, upgrade to 4 mm+ wrap-around steel clevis saddle plates with axial bottom rigging and floor or wall anchoring.

---

## Bill of Materials & Cut List (16 Items · EU 40-Series 8080 Slot 8)

| Code | Part Name | Material & Specification | Size (mm) | Qty | Machining & Assembly Notes |
| --- | --- | --- | --- | --- | --- |
| A | Top beam | EU 8080 heavy 6063-T5/T6 black anodized, wall >= 3.0 mm, Slot 8 | 1920.0 | 1 | 90-degree square cuts (+/-0.5 mm); pre-load 17 T-nuts |
| B | Vertical posts | EU 8080 heavy 6063-T5/T6 black anodized, Slot 8 | 2060.0 | 2 | 90-degree square cuts (+/-0.5 mm); pre-load 20 T-nuts per post |
| C | Foot base bars | EU 8080 heavy 6063-T5/T6 black anodized, Slot 8 | 833.1 | 2 | 90-degree square cuts; flush with E tips; 12 T-nuts per foot |
| D | Top diagonal braces | EU 8080 heavy 6063-T5/T6 black anodized, Slot 8 | 652.1 L / 492.1 S | 2 | Mirrored 45-degree (+/-0.2 deg); leg 348.0 mm; 4 T-nuts each |
| E | Bottom diagonal braces | EU 8080 heavy 6063-T5/T6 black anodized, Slot 8 | 532.5 L / 372.5 S | 4 | Mirrored 45-degree (+/-0.2 deg); leg 263.4 mm; 4 T-nuts each |
| F | 90-degree double-slot gussets | Die-cast black aluminum 8-hole gusset, 40 mm pitch, Slot 8 tabs | 80 x 80 x 78 | 6 | 2 top + 4 base; 8 bolts each (48 total); 9 to 11 mm flange |
| G | 45-degree acute gussets | 8080 45-degree 4-hole gusset (or 24 x 4040 45-degree 2-hole twin-mounted) | 85 x 85 x 78 | 12 | 12 acute corners; 4 bolts per corner (48 total); bolt >= 55 mm from tip |
| H1 | 90-degree bracket bolts | Grade 10.9/8.8 black ISO 4762 socket head cap screw | M8 x 20 | 48 | For 9 to 11 mm cast F flanges; protrusion <= 11.0 mm |
| H2 | 45-degree bracket bolts | Grade 10.9/8.8 black ISO 4762 socket head cap screw | M8 x 16 | 48 | For 6 to 8 mm extruded G flanges; prevents slot-floor bottoming |
| H3 | Bracket washer sets | Black carbon steel DIN 125 flat + DIN 127 spring lock washer | M8 (OD16 x 1.6) | 96 | One flat washer plus one spring lock washer per bracket bolt |
| N1 | Heavy slide-in T-nuts | Elongated carbon steel slide-in T-nut, 20 to 22 mm, Slot 8 | M8 · Slot 8 | 105 | 96 bracket + 9 eye-bolt = 105 exact (order 115 for spares) |
| J1 | Forged eye bolts | 304 stainless steel forged DIN 580 closed eye bolt (Slot 10 may use M10) | M8 x 16-18 | 9 | 5 top + 4 post; >= 10 mm engagement; no bent-wire rings |
| J2 | Oversized fender washers | 304 stainless steel DIN 9021 heavy fender washer | M8 (OD24 x 2.0) | 9 | Bridges 8.2 mm slot lips to spread load and protect finish |
| J3 | Clocking shim pack | 304 stainless steel precision shims (18 x 0.5 mm + 18 x 1.0 mm) | M8 (OD18) | 1 set | Clocks all 9 eye bolts strictly vertical at full torque |
| K | 8080 square end caps | Black PA66 nylon push-in cap with 4.0 mm flange, Slot 8 | 80 x 80 x 4 | 6 | 2 post tops + 4 foot ends; install last after all T-nuts |
| P | Anti-slip base pads | 70A EPDM/NBR rubber strip with 3M adhesive backing | 825 x 76 x 3 | 2 | Underside of both C feet; protects flooring and increases grip |

---

## Millimeter Miter Geometry, 9 Ring Coordinates & 105-T-Nut Pre-Load Map

| Component | Coordinates (mm) | Slot Position & Function |
| --- | --- | --- |
| D · Top brace (x2) | Short 492.1 / Long 652.1 mm | Mirrored 45-degree cuts; inner leg mark 348.0 mm; leaves 997.8 mm clear span on A |
| E · Base brace (x4) | Short 372.5 / Long 532.5 mm | Mirrored 45-degree cuts; inner leg mark 263.4 mm; outer tips flush with C ends |
| Top rings #1-#5 | X = 192, 576, 960, 1344, 1728 mm | Beam A upper front slot (Z = 2120 mm); uniform 384 mm pitch centered at 960.0 mm |
| Post rings (x4) | Z = 520, 1695 mm from floor | Posts B front inner slot (440 / 1615 mm above C top); 63.5 mm clear above E tip |
| A · T-nut preload (17) | Bottom 6+6 / Front upper 5 | Bottom slots: L-Fx2, L-Gx1, R-Gx1, R-Fx2; front upper slot: 5 eye-bolt nuts |
| B · T-nut preload (40) | 20 per post (6+6+3+5) | Front inner slot bottom-to-top MUST be Fx2 -> Gx1 -> Low Ring -> High Ring |
| C · T-nut preload (24) | 12 per foot (6 per top slot) | Top slots front-to-back: Front Gx1, Front Fx2, Back Fx2, Back Gx1 |
| D & E · T-nut preload (24) | 4 per brace (2 per short-face slot) | One T-nut at each 45-degree end for acute gusset G; bolt >= 55 mm from vertex |

---

## Six-Step Assembly Sequence

1. **Trial-cut offcut and verify bolt depth** — Cut one 90-degree block and one 45-degree sample from Bar #2's ~938 mm spare tail. Test-tighten F with M8 x 20 and G with M8 x 16 to confirm zero rocking, zero slot-floor marks, and clear 6 mm hex-key access before batch-cutting D and E.

2. **Pre-load all 105 slide-in T-nuts** — Slide all 105 heavy 20 to 22 mm T-nuts into their mapped slots and hold with painter's tape. Double-check both B posts' front inner slot reads Fx2 -> Gx1 -> Low Ring -> High Ring from bottom to top.

3. **Flat-assemble upper portal and top braces D** — Support both B posts face-up on four level blocks at 1920 mm inner width (2080 mm outer), insert beam A flush, and fit 2 x F. Square diagonals within 1.5 mm, mark 348.0 mm inner legs, seat 2 x D with 4 x G, torque all 32 upper bolts alternately (18 to 22 N.m), and witness-mark.

4. **Set foot bases C and two-person controlled lift** — Apply 3 mm EPDM pads under both C feet, scribe 80 mm post-landing marks at midpoint (416.55 +/- 40 mm), and align C parallel at 2000.0 mm centers. With two people, lift the ~39 kg upper portal onto C, add temporary anti-tip props, and snug 4 x F.

5. **Install 4 x base braces E and final-torque base** — Mark 263.4 mm up post front and back faces and along C top faces. Seat all 4 x E braces (lower long-edge tips flush with C ends) with 8 x G. Verify plumbness within 1.5 mm/m and zero foot rock, torque all 64 base bolts alternately, witness-mark, then remove props.

6. **Clock 9 eye bolts and press-fit 6 end caps** — Center Top Ring #3 at X = 960.0 mm, space #1/#2/#4/#5 at 384 mm pitch, and set post rings at Z = 520 and 1695 mm. Use OD24 x 2.0 mm fender washers plus 0.5 and 1.0 mm clocking shims so every ring locks vertical at full torque (>= 10 mm engaged). Tap on all 6 end caps last.

---

## Pre-Load Safety Inspection Checklist

- [ ] Hardware complete: 11 extrusions, 6 x F gussets, 12 x G sets, 9 forged DIN 580 rings, 6 end caps, and 2 EPDM pads with zero forced gaps.
- [ ] Geometry verified: outer width 2080 +/- 1.5 mm, clear opening 1920 +/- 1.5 mm, foot center pitch 2000 +/- 1.5 mm, and all four E tips flush with C ends.
- [ ] All 96 gusset bolts (48 x M8 x 20 and 48 x M8 x 16) torqued cleanly with zero cross-threading, zero slot bottoming, and witness-paint lines marked.
- [ ] All 9 eye bolts engaged at least 10 mm into steel T-nuts and clocked vertical using shims rather than loosened threads.
- [ ] Zero foot rocking when pushing post tops; EPDM pads seated flat on floor (add ballast or floor/wall tie-downs if lateral loads apply).
