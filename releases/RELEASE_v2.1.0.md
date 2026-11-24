# Pocket Recorder + Magnetic USB-C Adapter — Hardware Release `v2.1.0`

Complete, verified, PCBWay-ready production files for **both boards**:
1. **Pocket Recorder Main Board (`v1.3.0`)** — 4-layer `30.0 × 48.0 mm` (`R1.5 mm`), `1.6 mm` Matte-Black ENIG, **simplified 46-part architecture** (`-13` parts, `-1` IC, `-1` power rail, `-3` BOM SKUs, `-45` vias vs. `v1.2.0`), `0` ERC / `0` DRC / `0` unrouted.
2. **Magnetic Snap-On USB-C Adapter (`v1.0.0`)** — 2-layer `30.0 × 14.5 mm` (`R1.5 mm`), `1.6 mm` Matte-Black ENIG, `0.0000 mm` verified mating alignment, `0` ERC / `0` DRC / `0` unrouted.

---

## What's New in `v2.1.0` (Main Board `v1.3.0`)
- **46 Populated Parts (Down from 59, −22%):**
  - **Unified Switched 3.3 V Rail (`+3V3_SW`):** Merged `U6` (`VDDUSB` LDO) into `U5` (`AP2112K-3.3TRG1`, `3.3 V / 600 mA`, `V_IH = 1.5 V`, in stock at DigiKey) feeding `TXS02612` (`U7`), microSD (`J1`), and `STM32U5` `VDDUSB` (`U1.48`). Drops 1 active IC + 1 power rail while keeping `0 µA` sleep draw during recording.
  - **Zero-Resistor RTC Interface (`U2: RV-3032-C7`):** Removed `R8–R11`. `I2C_SCL`, `I2C_SDA`, and `RTC_INT` use STM32 internal `~40 kΩ` pull-ups (`I2C1 ≤ 100 kHz`), and `VBACKUP` ties directly to `GND` (factory PMU defaults `BSM=00`, `TCE=0`). See [`docs/rtc_schematic.svg`](../docs/rtc_schematic.svg).
  - **Direct `BOOT0` Tie:** Removed `R7`; `U1.60 (PH3-BOOT0)` ties directly to `GND` (SWD flashing via `TP_SWDIO`/`TP_SWCLK`/`TP_NRST` unaffected).
  - **Redundant Passive Prune & Value Consolidation (24 unique BOM lines, down from 28):**
    - Removed `C4`, `C10`, `C11`, `C13`, `C15`, `C20`, `C26` (relocated `C24` to `(19.6, 19.6)` right next to `U1.48 VDDUSB`).
    - Consolidated `C5` (`4.7 µF → 10 µF`), `C27` (`10 nF → 100 nF`; wait `≥ 35 ms` after `VBAT_EN` low before ADC sample), and `R12` (`47 kΩ → 100 kΩ`; `2.50 V` `VBUS_DET` on 5.5 V-tolerant `PA0`).
- **Fresh Full-Board Route + 2-Stage Trace Cleanup:**
  - `686` track segments (down from `1,324` original / `815` polished `v1.2.0`)
  - `157` vias (down from `202` in `v1.2.0`)
  - `USB_DP`/`USB_DM`: `19.585 mm` / `19.586 mm` (**`0.001 mm` skew** over solid `In1.Cu` GND)

---

## Board Renders

### 1. Pocket Recorder Main Board (`v1.3.0`, 4-Layer, 30.0 × 48.0 mm)
| Front (Outward Face) | Back (Parts Side — 46 Parts) |
|---|---|
| ![Pocket Recorder Front](../docs/renders/recorder_front_iso.png) | ![Pocket Recorder Back](../docs/renders/recorder_back_iso.png) |

### 2. Magnetic Snap-On USB-C Adapter (`v1.0.0`, 2-Layer, 30.0 × 14.5 mm)
| Top (USB-C Side) | Bottom (Mating Face) |
|---|---|
| ![USB-C Adapter Top](../docs/renders/usb_adapter_top_iso.png) | ![USB-C Adapter Bottom](../docs/renders/usb_adapter_bottom_iso.png) |

---

## Included Production Files
- **`pocket_recorder_full_hardware_release_v2.1.0.zip`**:
  - `01_pocket_recorder_4L/`: `pocket_recorder_pcbway_gerbers.zip`, unpacked Gerbers + separate `PTH.drl`/`NPTH.drl`, `pocket_recorder_bom.csv` (**46 populated parts, 24 BOM lines**), `pocket_recorder_cpl.csv` (**46 SMD rows**), KiCad `.kicad_pro`/`.kicad_sch`/`.kicad_pcb`, custom 3D model, `verify_report.json`
  - `02_usb_c_adapter_2L/`: `usb_adapter_pcbway_gerbers.zip`, unpacked Gerbers + separate `PTH.drl`/`NPTH.drl`, `usb_adapter_bom.csv` (7 populated parts), `usb_adapter_cpl.csv`, KiCad `.kicad_pro`/`.kicad_sch`/`.kicad_pcb`, custom 3D model
  - `renders/`: High-resolution flat and isometric 3D renders of both faces of both boards

## PCBWay Fabrication Specs
| Setting | Main Recorder (`01_pocket_recorder_4L`) | USB-C Adapter (`02_usb_c_adapter_2L`) |
|---|---|---|
| Layers | **4-Layer** (`F.Cu / In1.Cu / In2.Cu / B.Cu`) | **2-Layer** (`F.Cu / B.Cu`) |
| Dimensions | `30.0 × 48.0 mm` (`R1.5 mm`) | `30.0 × 14.5 mm` (`R1.5 mm`) |
| Thickness | `1.6 mm` FR4 | `1.6 mm` FR4 |
| Surface Finish | **ENIG (Immersion Gold)** | **ENIG (Immersion Gold)** |
| Solder Mask | **Matte Black** (tented vias) | **Matte Black** (tented vias) |
| Silkscreen | White (`F.SilkS` icons + `B.SilkS`) | White (`F.SilkS` + `B.SilkS`) |
| Min Track / Space | `5 mil / 5 mil` (`0.127 mm`) | `6 mil / 6 mil` (`0.15 mm`) |
| Min Drill | `0.20 mm` (via), `0.60 mm` & `3.15 mm` NPTH | `0.25 mm` (via), `0.65 mm` & `3.15 mm` NPTH |
| Impedance Control | `90 Ω` diff pair on `USB_DP`/`USB_DM` (`In2.Cu` ref `In1.Cu`) | Not required (`~6 mm` trace) |
