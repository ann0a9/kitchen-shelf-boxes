# Kitchen shelf boxes for the Bambu Lab A1

SolidCraft designs created on 2026-12-07 for a narrow kitchen bottle rack. This repository preserves all 26 design and instruction files produced in the session.

![Latest design: continuous bins with sliding joints](outputs/V3_Kisten_Vorschau.png)

## Shelf dimensions

Clear internal dimensions: **115 mm wide × 345 mm deep**. Five shelves: one with 117 mm clearance, three with 134 mm, and one with 132 mm.

## Versions

| Version | Design | Assembly |
| --- | --- | --- |
| V1 — unprefixed files | Two independent boxes per shelf, each 111 × 169 mm | No connection |
| V2 | Two boxes per shelf with matching holes | Two M3×12 screws, nuts and four washers per pair |
| V3 | One continuous 111 × 340 mm bin per shelf, printed in two parts | Integral vertical T-slot joints and overlapping floor tongue; no separate fasteners or glue |

All original files retain their names in [outputs/](outputs/). `.sc` files are editable SolidCraft projects, `.step` files are CAD exports, `.stl` files are individual printable parts, and `.png` files are previews.

## Latest version: V3

[Download the complete print package](outputs/V3_Kisten_Druckpaket.zip) · [Print and assembly instructions (German)](outputs/V3_Druck_und_Montage.txt) · [SolidCraft project](outputs/V3_Kisten_Steckverbindung.sc) · [STEP](outputs/V3_Kisten_Steckverbindung.step)

| Shelf clearance | Finished bin height | Front parts | Rear parts |
| --- | --- | --- | --- |
| 117 mm | 107 mm | [1× front](outputs/V3_Kiste_107mm_Vorn.stl) | [1× rear](outputs/V3_Kiste_107mm_Hinten.stl) |
| 134 mm, three shelves | 124 mm | [3× front](outputs/V3_Kiste_124mm_Vorn.stl) | [3× rear](outputs/V3_Kiste_124mm_Hinten.stl) |
| 132 mm | 122 mm | [1× front](outputs/V3_Kiste_122mm_Vorn.stl) | [1× rear](outputs/V3_Kiste_122mm_Hinten.stl) |

Print the [front fit coupon](outputs/V3_Passprobe_Vorn.stl) and [rear fit coupon](outputs/V3_Passprobe_Hinten.stl) first. Nominal joint clearance is 0.3 mm per side. The short coupons check the joint profile; full-height parts can have additional friction or warping.

Import each STL separately, center it on the plate and place it on its floor, with the opening upward. Use 100% scale. Front parts have a 111 × 170 mm footprint; rear parts including the joint projections are 111 × 178.7 mm. Rear parts and the rear coupon require local build-plate supports under the projecting rails and floor tongue. Remove supports from mating surfaces before assembly. No sliced print job or G-code is supplied.

Assemble outside the shelf: align the rear part above the front part and slide both T-rails downward into their slots. The connection resists separation in the pulling direction but remains removable upward; it is not a locking snap fit. Support both halves when lifting a loaded bin out completely. The overlapping floor creates a small internal step; the joint is not watertight.

The V3 SolidCraft project also retains the hidden V2 bodies and hidden fit coupons. The V3 STEP export contains only the three assembled V3 sizes.

## Earlier versions

- V1: [SolidCraft](outputs/Kuechenregal-Kisten.sc), [STEP](outputs/Kuechenregal-Kisten.step), [preview](outputs/Kisten-Vorschau.png).
- V2: [SolidCraft](outputs/V2_Kisten_verbunden.sc), [STEP](outputs/V2_Kisten_verbunden.step), [assembly instructions](outputs/V2_Montage.txt), [preview](outputs/V2_Kisten_Vorschau.png).
- V1/V2 quantities: two 107 mm boxes, six 124 mm boxes and two 122 mm boxes.

## Validation

CAD volumes and dimensions were checked. V3 assembled positions were checked for interference, height changes were tested, and exported STL meshes were checked for closed edges. No physical printing, fit or load testing has been performed. Test the coupons and then one complete bin before printing the full set.

`SHA256SUMS` records checksums of the original session deliverables. The repository contains design artifacts and instructions, not a verbatim chat transcript.
