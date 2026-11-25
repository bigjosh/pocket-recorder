# Pocket Recorder + USB-C & SWD Debug Adapters — Hardware Release `v2.2.1`

Complete, verified, PCBWay-ready production files for **all three boards**:
1. **Pocket Recorder Main Board (`v1.4.1`)** — 4-layer `30.0 × 48.0 mm` (`R1.5 mm`), `1.6 mm` Matte-Black ENIG, **46 populated parts (24 BOM lines)**, **1.60 mm max component height**, **zero extra front-face holes** (pegless `GCT MEM2090-00-145-00-A` microSD socket), `0` ERC / `0` DRC / `0` real DRC warnings / `0` unrouted.
2. **Magnetic Snap-On USB-C Adapter (`v1.0.0`)** — 2-layer `30.0 × 14.5 mm` (`R1.5 mm`), `1.6 mm` Matte-Black ENIG, `0.0000 mm` verified mating alignment, `0` ERC / `0` DRC / `0` unrouted.
3. **Magnetic Snap-On USB-C + 1.8 V SWD Debug Adapter (`v1.0.0`)** — 2-layer `30.0 × 21.5 mm` (`R1.5 mm`), `1.6 mm` Matte-Black ENIG, `15` populated parts (`7` BOM lines), onboard `1.8 V` `VTref` LDO, `100%` SMT headers, `0.0000 mm` verified mating alignment across all 7 spring fingers + both magnet holes, `0` ERC / `0` DRC / `0` real DRC warnings / `0` unrouted.

---

## What's New in `v2.2.1` (over `v2.2.0`)
- **Spotless Front Face — Pegless microSD Socket (`J1`: `GCT MEM2090-00-145-00-A`, `1.45 mm` height):**
  - Swapped `J1` from `MEM2075-00-140-01-A` (which required two `Ø0.95 mm` locating-peg through-holes visible on the front face) to GCT's pegless sibling **`MEM2090-00-145-00-A`** (`1.45 mm` height, still shorter than `U1`'s `1.60 mm`, push-push, stocked at Mouser 15k+ & DigiKey 5.5k+).
  - Exact official GCT Rev A Page 2 footprint (8 front-edge signal pins, CD switch pad, 6 perimeter GND shield tabs, **zero through-holes**), placed at `(19.30, 30.10)` so the locked microSD card sits flush at the right edge (`x = 29.98 mm`) and ejects `+3.5 mm` outward.
  - Both datasheet `B.Cu` Solder Keep Out Areas are kept 100% free of vias and `B.Cu` copper; `In2.Cu` routes cleanly underneath over solid `In1.Cu` GND.
  - The outward front face now has **only the 4 intended holes**: dual top-corner `Ø3.15 mm` N52 magnet holes (`MH1`/`MH2`) and dual bottom `Ø0.60 mm` ports (`MK1` mic & `H_LED` light port) dead-center (`0.000 mm` offset) inside the padlock circles.
- **Full Re-Route & Polish:** `725` polished segments, `166` vias (100% tented in `F.Mask`), `USB_DP`/`USB_DM` = `19.59 mm` (`0.001 mm` skew), **`0` ERC / `0` DRC / `0` real DRC warnings / `0` unrouted**.

---

## Board Renders

### 1. Pocket Recorder Main Board (`v1.4.1`, 4-Layer, `30.0 × 48.0 mm`)
| Front (Outward Face — Spotless) | Back (Parts Side — 46 Parts, Max `1.60 mm` H) |
|---|---|
| ![Pocket Recorder Front](../docs/renders/recorder_front_iso.png) | ![Pocket Recorder Back](../docs/renders/recorder_back_iso.png) |

### 2. Magnetic Snap-On USB-C Adapter (`v1.0.0`, 2-Layer, `30.0 × 14.5 mm`)
| Top (USB-C Side) | Bottom (Mating Face) |
|---|---|
| ![USB-C Adapter Top](../docs/renders/usb_adapter_top_iso.png) | ![USB-C Adapter Bottom](../docs/renders/usb_adapter_bottom_iso.png) |

### 3. Magnetic Snap-On USB-C + 1.8 V SWD Debug Adapter (`v1.0.0`, 2-Layer, `30.0 × 21.5 mm`)
| Top (USB-C + SWD Headers + 1.8 V LDO) | Bottom (7-Finger Mating Face) |
|---|---|
| ![Debug Adapter Top](../docs/renders/usb_debug_adapter_top_iso.png) | ![Debug Adapter Bottom](../docs/renders/usb_debug_adapter_bottom_iso.png) |

---

## Included Production Files
- **`pocket_recorder_full_hardware_release_v2.2.1.zip`**:
  - `01_pocket_recorder_4L/`: `pocket_recorder_pcbway_gerbers.zip`, unpacked Gerbers + separate `PTH.drl`/`NPTH.drl`, `pocket_recorder_bom.csv` (**46 populated parts, 24 BOM lines**), `pocket_recorder_cpl.csv` (**46 SMD rows**), KiCad `.kicad_pro`/`.kicad_sch`/`.kicad_pcb`, custom 3D models (`microSD_GCT_MEM2090.wrl`, `LED_Kingbright_APFA3010.wrl`), `verify_report.json`, and top/bottom flat + iso renders (`renders/`)
  - `02_usb_c_adapter_2L/`: `usb_adapter_pcbway_gerbers.zip`, unpacked Gerbers + separate `PTH.drl`/`NPTH.drl`, `usb_adapter_bom.csv` (7 populated parts), `usb_adapter_cpl.csv`, KiCad `.kicad_pro`/`.kicad_sch`/`.kicad_pcb`, custom 3D model, and top/bottom flat + iso renders (`renders/`)
  - `03_usb_debug_adapter_2L/`: `usb_debug_adapter_pcbway_gerbers.zip`, unpacked Gerbers + separate `PTH.drl`/`NPTH.drl`, `usb_debug_adapter_bom.csv` (15 populated parts, 7 BOM lines), `usb_debug_adapter_cpl.csv` (15 rows), KiCad `.kicad_pro`/`.kicad_sch`/`.kicad_pcb`, custom 3D model, and top/bottom flat + iso renders (`renders/`)
  - `renders/`: All 12 high-resolution top & bottom (flat + isometric) 3D renders across all three boards
  - `docs/`: `system_block_diagram.svg`, `rtc_schematic.svg`, `RELEASE_v2.2.1.md`

## PCBWay Fabrication Specs
| Setting | Main Recorder (`01_pocket_recorder_4L`) | USB-C Adapter (`02_usb_c_adapter_2L`) | Debug Adapter (`03_usb_debug_adapter_2L`) |
|---|---|---|---|
| Layers | **4-Layer** (`F.Cu / In1.Cu / In2.Cu / B.Cu`) | **2-Layer** (`F.Cu / B.Cu`) | **2-Layer** (`F.Cu / B.Cu`) |
| Dimensions | `30.0 × 48.0 mm` (`R1.5 mm`) | `30.0 × 14.5 mm` (`R1.5 mm`) | `30.0 × 21.5 mm` (`R1.5 mm`) |
| Thickness | `1.6 mm` FR4 | `1.6 mm` FR4 | `1.6 mm` FR4 |
| Surface Finish | **ENIG (Immersion Gold)** | **ENIG (Immersion Gold)** | **ENIG (Immersion Gold)** |
| Solder Mask | **Matte Black** (tented vias) | **Matte Black** (tented vias) | **Matte Black** (tented vias) |
| Silkscreen | White (`F.SilkS` icons + `B.SilkS`) | White (`F.SilkS` + `B.SilkS`) | White (`F.SilkS` + `B.SilkS`) |
| Min Track / Space | `5 mil / 5 mil` (`0.127 mm`) | `6 mil / 6 mil` (`0.15 mm`) | `6 mil / 6 mil` (`0.15 mm`) |
| Min Drill | `0.20 mm` (via), `0.60 / 3.15 mm` NPTH | `0.25 mm` (via), `0.65 / 3.15 mm` NPTH | `0.25 mm` (via), `0.65 / 3.15 mm` NPTH |
| Impedance Control | `90 Ω` diff pair (`USB_DP`/`USB_DM`, `In2.Cu` ref `In1.Cu`) | Not required (`~6 mm` trace) | Not required (`~6 mm` trace) |
