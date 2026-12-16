# Mechanical Design & Calculations

Mechanical CAD models, engineering drawings, CNC machining STEP files, 3D-printable STL meshes, and kinematics/stability calculation diagrams for the differential-drive line-tracking AGV.

<p align="center">
  <img src="../docs/images/agv_prototype.jpg" alt="Assembled AGV Prototype" width="520">
</p>

> **Attribution:** All mechanical CAD, drawings, and calculation files in this folder are sourced from [`hubertto05/Custom-Line-Tracking-AGV`](https://github.com/hubertto05/Custom-Line-Tracking-AGV).

## Folder structure

| Path | Content |
|---|---|
| `cad/` | SolidWorks master assembly (`laprapxe.SLDASM`), engineering drawing (`xekit.SLDDRW`, `*.DWG`), custom `.SLDPRT` parts, COTS models (JGA25-370 motors, wheels, caster, 18650 battery holder, OLED, TCS34725, fasteners, standoffs), and full assembly STEP exports (`xe kiệt có vỏ.STEP`, `cuoi.STEP`, etc.) |
| `machining/` | CNC / aluminum machining STEP files (`basemoi.STEP`, `gacambien.STEP`, `gadongco.STEP`, `parttanggapin.STEP`, `truotcambien.STEP`) |
| `3d-printed/` | 3D-printable STL meshes (`base.STL`, `chepin.STL`, `gacambien.STL`, `gadongco.STL`, `napchepiun.STL`, `parttanggapin.STL`, `thunghang.STL`, `truotcambien.STL`) |
| `calculations/` | Kinematics and tipping stability free-body diagrams (`donghocxekit.pdf`, `donghocbanhxe.pdf`, `canhlat.pdf`, `ptichlat.pdf`, `vekit.dwg`) |

## Opening the CAD assembly

1. Open `cad/laprapxe.SLDASM` in SolidWorks (keep all `.SLDPRT` and `.STEP` files together inside `cad/` so assembly mates and references resolve automatically).
2. Engineering assembly drawings can be opened via `cad/xekit.SLDDRW` (SolidWorks) or `cad/laprapxe.DWG` / `cad/xekitmoi.DWG` (AutoCAD).
