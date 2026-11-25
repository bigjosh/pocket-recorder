# Pocket Recorder + USB-C & SWD Debug Adapters — Hardware Release `v2.2.0`

Complete, verified, PCBWay-ready production files for **all three boards**:
1. **Pocket Recorder Main Board (`v1.4.0`)** — 4-layer `30.0 × 48.0 mm` (`R1.5 mm`), `1.6 mm` Matte-Black ENIG, **46 populated parts (24 BOM lines)**, **1.60 mm max component height** (`−20%` vs `v1.3.0`), `0` ERC / `0` DRC / `0` real DRC warnings / `0` unrouted.
2. **Magnetic Snap-On USB-C Adapter (`v1.0.0`)** — 2-layer `30.0 × 14.5 mm` (`R1.5 mm`), `1.6 mm` Matte-Black ENIG, `0.0000 mm` verified mating alignment, `0` ERC / `0` DRC / `0` unrouted.
3. **Magnetic Snap-On USB-C + 1.8 V SWD Debug Adapter (`v1.0.0`)** — 2-layer `30.0 × 21.5 mm` (`R1.5 mm`), `1.6 mm` Matte-Black ENIG, `15` populated parts (`7` BOM lines), onboard `1.8 V` `VTref` LDO, `100%` SMT headers (zero through-hole protrusions in the recorder overlap zone), `0.0000 mm` verified mating alignment across all 7 spring fingers + both magnet holes, `0` ERC / `0` DRC / `0` real DRC warnings / `0` unrouted.

---

## What's New in `v2.2.0`

### Main Recorder (`v1.4.0`)
- **Pre-Fab `MK1` (`TDK T5837` / `MMICT5837-00-012`) Pinout & Footprint Fix:** Replaced with the exact official TDK `DS-000447` Rev 1.1 Figs. 3, 18, 19 & 20 7-pad `B.Cu` land pattern (`1=DATA`, `2=SELECT→GND`, `3=GND acoustic seal ring` `ID 1.025 / OD 1.625 mm` around `Ø0.60 mm` port hole, `4/5=NC`, `6=CLK`, `7=VDD→+1V8` wired directly to `C25`).
- **Low-Profile Side-Eject microSD Socket (`J1`: `GCT MEM2075-00-140-01-A`, `1.40 mm` height):** Replaced the `1.85 mm` inward-loading Molex socket with a `1.40 mm` push-push GCT socket rotated `90°` at `(19.80, 30.10)` so the seated microSD card sits flush at the right board edge (`x = 30.00 mm`) and ejects `+3.1 mm` outward. Exact Rev B1 footprint and `Ø0.95 mm` locating-post holes verified to clear the front gold thumbprint and arrow artwork.
- **Side-Emitting RGB LED + Flush Light Port (`D2`: `Kingbright APFA3010SEEZGKQBKC` + `H_LED`):**
  - Replaced the `2.00 mm` reverse-mount LED with Kingbright's `1.00 mm` tall right-angle RGB LED (`3.0 × 1.5 × 1.00 mm`, Common Anode, `0.00 mm` underside protrusion, verified against Kingbright datasheet + KiCad's official footprint).
  - Placed `D2` at `(18.75, 45.95)` (`rot=180°`) so its clear semicircular lens sits at `y = 44.70 mm` (**`1.90 mm`** from the edge of the `Ø0.60 mm` light-port pinhole `H_LED` at `(18.75, 42.50)`), facing straight into a flat via-free diffuser zone bordered by a white `B.SilkS` reflector ring.
  - **Board Max Component Height Reduced `2.00 mm → 1.60 mm`:** `U1` (`1.60 mm`) > `J1` (`1.40 mm`) > `U5` (`1.30 mm`) > `L1/L2` & `D2` (`1.00 mm`) > `MK1` (`0.98 mm`).
- **Clean Re-Route & Polish:** Rotated `U7` (`TXS02612RTWR`) `90°` for planar 1:1 3.3 V SDMMC bus entry into `J1`, aligned `U5` 3D model, and cleaned all routing to **`684` segments**, **`150` vias**, **`1,162.3 mm`** total copper length, **`USB_DP`/`USB_DM` = `19.59 mm` (`0.001 mm` skew)**, **`0` ERC / `0` DRC / `0` real DRC warnings / `0` unrouted**, and **100% tented front vias** in `F.Mask`.

### NEW: Magnetic Snap-On USB-C + 1.8 V SWD Debug Adapter (`v1.0.0`)
- Extends the magnetic USB-C adapter (`30.0 × 21.5 mm`) to engage all **7 front ENIG pads** (`GND`, `D+`, `D-`, `5V`, `SWDIO`, `NRST`, `SWCLK`) using `7× Harwin S7241-45R` gold spring fingers plus dual `Ø3.15 mm` N52 alignment magnets (`0.0000 mm` verified mating error).
- Provides both a standard **10-pin 1.27 mm ARM Cortex Debug header** (`J2`: Samtec `FTSH-105-01-L-DV-K`, SMT) and a **5-pin `0.1"` (`2.54 mm`) SWD breakout** (`J3`: Samtec `TSM-105-01-L-SV`, SMT) with zero through-hole leads poking onto `B.Cu`.
- Integrates an onboard **`1.8 V` `VTref` LDO (`U1`: `AP2112K-1.8TRG1` powered from `VBUS_5V`)** feeding Cortex Debug Pin 1 (`VTref`) so ST-LINK V3 / J-Link / CMSIS-DAP probes automatically level-shift SWD I/O to `1.8 V` without loading the recorder battery.

---

## Board Renders

### 1. Pocket Recorder Main Board (`v1.4.0`, 4-Layer, `30.0 × 48.0 mm`)
| Front (Outward Face) | Back (Parts Side — 46 Parts, Max `1.60 mm` H) |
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
- **`pocket_recorder_full_hardware_release_v2.2.0.zip`**:
  - `01_pocket_recorder_4L/`: `pocket_recorder_pcbway_gerbers.zip`, unpacked Gerbers + separate `PTH.drl`/`NPTH.drl`, `pocket_recorder_bom.csv` (**46 populated parts, 24 BOM lines**), `pocket_recorder_cpl.csv` (**46 SMD rows**), KiCad `.kicad_pro`/`.kicad_sch`/`.kicad_pcb`, custom 3D models (`microSD_GCT_MEM2075.wrl`, `LED_Kingbright_APFA3010.wrl`), `verify_report.json`, and top/bottom flat + iso renders (`renders/`)
  - `02_usb_c_adapter_2L/`: `usb_adapter_pcbway_gerbers.zip`, unpacked Gerbers + separate `PTH.drl`/`NPTH.drl`, `usb_adapter_bom.csv` (7 populated parts), `usb_adapter_cpl.csv`, KiCad `.kicad_pro`/`.kicad_sch`/`.kicad_pcb`, custom 3D model, and top/bottom flat + iso renders (`renders/`)
  - `03_usb_debug_adapter_2L/`: `usb_debug_adapter_pcbway_gerbers.zip`, unpacked Gerbers + separate `PTH.drl`/`NPTH.drl`, `usb_debug_adapter_bom.csv` (15 populated parts, 7 BOM lines), `usb_debug_adapter_cpl.csv` (15 rows), KiCad `.kicad_pro`/`.kicad_sch`/`.kicad_pcb`, custom 3D model, and top/bottom flat + iso renders (`renders/`)
  - `renders/`: All 12 high-resolution top & bottom (flat + isometric) 3D renders across all three boards
  - `docs/`: `system_block_diagram.svg`, `rtc_schematic.svg`, `RELEASE_v2.2.0.md`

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
| Min Drill | `0.20 mm` (via), `0.60 / 0.95 / 3.15 mm` NPTH | `0.25 mm` (via), `0.65 / 3.15 mm` NPTH | `0.25 mm` (via), `0.65 / 3.15 mm` NPTH |
| Impedance Control | `90 Ω` diff pair (`USB_DP`/`USB_DM`, `In2.Cu` ref `In1.Cu`) | Not required (`~6 mm` trace) | Not required (`~6 mm` trace) |
