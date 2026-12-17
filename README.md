# Trefoil Flange Plate / 三叶法兰板

Parametric three-lobed plate reconstructed from a single 2D reference drawing, modeled as a native SolidWorks 2025 part (`*.SLDPRT`) with a neutral STEP export.

![SolidWorks 2025 isometric preview](docs/preview_iso.png)

## Overview

- **Geometry:** three-lobed (`D3` symmetric) plate with four Ø15 mm through holes
- **Outer profile:** six tangent arcs, all R10 mm — three convex lobe arcs and three concave valley arcs, alternating at 60° arc-center spacing
- **Centers:** all six arc centers lie on a 20 mm radius circle around the part center; the three lobe centers (and hole centers) are 120° apart
- **Thickness:** 7 mm (assumed — see [Assumptions](#assumptions-and-uncertainties))
- **Edges:** 1 mm × 45° chamfer on the top and bottom outer edges (assumed from the 1 mm inner contour in the drawing)
- **Envelope:** 50.00 × 54.64 × 7.00 mm
- **Solid volume:** 4339.32 mm³ (verified from the saved SolidWorks part)
- **Material / tolerance:** not specified in the reference drawing

More geometry: see [docs/dimensioned_top.png](docs/dimensioned_top.png).

![Dimensioned top view](docs/dimensioned_top.png)

## Files

| Path | Description |
| --- | --- |
| [`cad/Trefoil_Plate_7mm.SLDPRT`](cad/Trefoil_Plate_7mm.SLDPRT) | Native SolidWorks 2025 part. Feature tree: sketch → extrusion 7 mm → top-edge chamfer → bottom-edge chamfer. Suppress/delete the two chamfer features for the plain plate. |
| [`cad/Trefoil_Plate_7mm.step`](cad/Trefoil_Plate_7mm.step) | STEP AP203 export from SolidWorks 2025 for other CAD systems. |
| [`docs/preview_iso.png`](docs/preview_iso.png) | SolidWorks 2025 isometric preview. |
| [`docs/dimensioned_top.png`](docs/dimensioned_top.png) | Dimensioned top-view diagram with the interpreted arc structure. |
| [`LICENSE`](LICENSE) | CERN Open Hardware Licence Version 2 — Strongly Reciprocal (`CERN-OHL-S-2.0`). |

## Verified in SolidWorks 2025

The native file was built and reopened with **SOLIDWORKS Premium 2025 SP1.2** (revision `33.1.2`):

- 1 solid body
- feature tree: 1 sketch, 1 extrusion, 2 chamfer features
- 50 edges (6 outer arcs × 4 elevation levels, 8 hole circles, 18 straight edges)

Open `cad/Trefoil_Plate_7mm.SLDPRT` directly in SolidWorks 2025 (File → Open). It should also open in newer SolidWorks releases. For SolidWorks 2024 or earlier, use the STEP file, or export STEP from SolidWorks 2025; native `.SLDPRT` files are not backward-compatible.

A free STEP viewer can be used to inspect `cad/Trefoil_Plate_7mm.step` without SolidWorks.

## Geometry interpretation

| Item | Value | Basis |
| --- | --- | --- |
| Lobe centers `L0, L1, L2` | `(20, 0)`, `(-10, 17.3205)`, `(-10, -17.3205)` mm | 20 mm from part center, 120° apart |
| Valley centers `V0, V1, V2` | `(10, 17.3205)`, `(-20, 0)`, `(10, -17.3205)` mm | 60° offset from lobe axes; 20 mm from center |
| Outer arcs | 3 convex R10 arcs at lobe centers + 3 concave R10 arcs at valley centers | Alternating centers are 20 mm apart, so each convex/concave pair is tangent |
| Through holes | Ø15 at the part center and at each lobe center | Central hole is dimensioned by symmetry/scale of the reference drawing; lobe holes are marked `3×Ø15` |
| Second contour | 1 mm inward offset (R9 on lobes, R11 on valleys) | Modeled as 1×45° chamfer on both outer faces |

## Assumptions and uncertainties

The source drawing contains a single view and does not fully define the solid. The following choices were made explicitly and should be confirmed before manufacturing:

1. **`7` interpreted as plate thickness (assumed).** In the source image, `7` sits at a neck between two outlines that actually scale to about 1 mm apart, so it cannot be that 1 mm band. A single view cannot show thickness; 7 mm is the most consistent use of the value. A side/section view is needed to confirm it.
2. **1 mm inner contour interpreted as 1×45° chamfer on top and bottom outer edges (assumed).** It matches the drawing's offset contour exactly. If the original part instead has a raised or recessed rim, replace the two chamfer features with that step and confirm the step height.
3. **Central hole is Ø15 (inferred).** It scales to the same radius as the three marked Ø15 holes, but has no separate diameter callout in the image.
4. **Units are millimetres (assumed standard mechanical drawing convention).** No unit note or title block is visible.
5. **Material, tolerances, surface finish, and hole fit are unspecified.** Default SolidWorks material is used in the file; the volume is geometric only. This model is a geometry reconstruction, not a released production drawing.
6. **No unshown features were added:** no counterbores, threads, fillets on hole edges, keyways, slots, or ribs beyond the drawing's contours.
7. The reference image is not redistributed in this repository because its source/license is unknown. Only previews of this reconstructed 3D model are included.

## Modeling steps (SolidWorks 2025)

1. **New part:** create a part in millimetres (template `gb_part.prtdot` used here), sketch on the Front Plane.
2. **Construction layout:** draw a construction circle R20 at the origin; place six center points on it at 0°, 60°, 120°, 180°, 240°, 300°. Use 0°, 120°, 240° as lobe/hole centers and 60°, 180°, 300° as concave arc centers.
3. **Outer profile:** draw three convex R10 arcs centered at the lobe centers, sweeping 240° (from tangent point to tangent point), and three concave R10 arcs centered at the valley centers, sweeping 120°. Add tangent constraints. All six arcs are radius 10; adjacent centers are 20 apart, so the arcs meet tangentially.
4. **Holes:** draw Ø15 circles at the origin and at the three lobe centers. (The delivered part uses one combined sketch for the outer profile and all four holes.)
5. **Extrude:** blind extrusion 7 mm (one-sided from the Front Plane; bottom face lies on the Front Plane).
6. **Chamfer top outer edge:** select the six top outer arcs; use Chamfer → Angle-Distance, 1 mm × 45°, tangent propagation on. This produces the 1 mm offset contour at the top face.
7. **Chamfer bottom outer edge:** repeat on the six bottom outer arcs.
8. **Save:** save as `cad/Trefoil_Plate_7mm.SLDPRT`; export `cad/Trefoil_Plate_7mm.step`.

## Clone

```bash
git clone https://github.com/huoguoweijiba59/trefoil-flange.git
```

## License

Design files and documentation are licensed under the **CERN Open Hardware Licence Version 2 — Strongly Reciprocal** (`CERN-OHL-S-2.0`). See [`LICENSE`](LICENSE) for the full text.

You may use, study, modify, and redistribute the design under the terms of that licence. If you distribute a modified design or a product based on it, the licence's reciprocal obligations apply.
