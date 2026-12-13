<div align="center">

<img src="assets/openpad-mark.svg" alt="OPENPAD wordmark" width="580" />

<br />

<img src="assets/hero.gif" alt="OPENPAD V1 3MF CAD hero preview and conceptual OLED companion" width="880" />

### `SMALL KEYS. BIG PERSONALITY.`

**An open-source, ESP32-S3 Mini macropad pairing monochrome industrial hardware with playful pixel-art feedback.**

![Stage](https://img.shields.io/badge/STAGE-DESIGN_%26_PROTOTYPING-E53935?style=for-the-badge&labelColor=111114)
![MCU](https://img.shields.io/badge/MCU-ESP32--S3_MINI-18181B?style=for-the-badge&labelColor=111114)
![Layout](https://img.shields.io/badge/LAYOUT-3x4_%2B_ROTARY_%2B_SLIDER-18181B?style=for-the-badge&labelColor=111114)
![Connectivity](https://img.shields.io/badge/V1_LINK-WIRED_USB-18181B?style=for-the-badge&labelColor=111114)

</div>

> [!NOTE]
> **Current Status — Design & Prototyping:** OPENPAD is an active personal hobby and open-source hardware project. The 3D enclosure and keycap models (`.3mf`) are drafted, while the custom PCB, firmware, browser configurator, and assembled physical unit are **not yet completed or tested**.

---

## The Idea

Most compact macropads are either utilitarian black boxes or overly complex desk ornaments. **OPENPAD** is a personal hardware project built to bring an open-source macropad from an initial sketch to a tactile, everyday desk instrument—combining restrained monochrome surfaces, exposed geometric rhythm, and a small pixel-art display that gives the device character.

Rather than locking customization behind cloud accounts or proprietary drivers, OPENPAD V1 is designed around a straightforward wired USB workflow: mechanical switches, a rotary encoder, a linear slide potentiometer, and a 128 × 64 monochrome OLED working together with a planned local-first browser configurator.

---

## Planned V1 Hardware Specification

The table and architecture diagram below describe the **current planned V1 hardware target**.

<div align="center">
  <img src="assets/hardware-overview.svg" alt="OPENPAD V1 planned hardware architecture" width="880" />
</div>

<br />

| Subsystem | Planned V1 Specification | Role / Notes |
| :--- | :--- | :--- |
| **Controller** | **ESP32-S3 Mini** | Main MCU for key scanning, analog inputs, display, RGB, and USB |
| **Mechanical Keys** | **12 × Outemu Blue** (`3 × 4` matrix) | Clicky tactile mechanical switches |
| **Display** | **0.96" Monochrome OLED** (`128 × 64`) | On-device profile, status, and pixel-art animations |
| **Addressable RGB** | **8 × WS2812B LEDs** | Per-profile lighting and visual presets |
| **Rotary Input** | **1 × Rotary Encoder** | Stepped dial for scrolling, zooming, or level control |
| **Linear Input** | **1 × Slide Potentiometer** | Continuous analog fader |
| **System Control** | **1 × Capacitive Touch Input** | Planned mode/profile or system trigger |
| **V1 Connectivity** | **Wired Only** (USB) | Programmable keyboard actions & device config *(subject to firmware implementation and validation)* |

<br />

<div align="center">

| <img src="assets/feature-icons/keys.svg" width="44" alt="Keys" /> | <img src="assets/feature-icons/display.svg" width="44" alt="Display" /> | <img src="assets/feature-icons/encoder.svg" width="44" alt="Encoder & Slider" /> | <img src="assets/feature-icons/rgb.svg" width="44" alt="RGB" /> | <img src="assets/feature-icons/profiles.svg" width="44" alt="Profiles" /> |
| :---: | :---: | :---: | :---: | :---: |
| **3 × 4 Matrix**<br />12× Outemu Blue | **128 × 64 OLED**<br />0.96" Monochrome | **Dial + Fader**<br />Encoder & Slider | **8 × WS2812B**<br />Addressable RGB | **Multi-Profile**<br />Local-First Config |

</div>

---

## 3D CAD & Physical Parts

The enclosure and keycap geometry are the most developed artifacts in the project today. The exploded animation below is rendered directly from the five `.3mf` CAD files in the workspace.

<div align="center">
  <img src="assets/exploded-view.gif" alt="Exploded 3D CAD assembly rendered from OPENPAD 3MF files" width="800" />
</div>

<br />

<div align="center">
  <img src="assets/parts-board.svg" alt="OPENPAD 3MF CAD parts inventory" width="880" />
</div>

<details>
<summary><strong>Inspect 3MF File Inventory & Extracted Dimensions</strong></summary>

| File | Objects | Bounding Box (`X × Y × Z mm`) | Mesh Complexity |
| :--- | :--- | :--- | :--- |
| `enclosur GRAY.3mf` | Main Enclosure Body (`1`) | `73.10 × 121.72 × 25.09` | `13,320` triangles |
| `Enclosure BLACK.3mf` | Bottom Cover (`1`) | `73.10 × 120.00 × 5.00` | `8,852` triangles |
| `Enclosure Knobcase RED.3mf` | Top Ring + Rotary Hole Cover (`2`) | `121.14 × 73.10 × 8.00` / `18.35 × 19.31 × 8.00` | `25,650` triangles |
| `KEYCAPSET SIMPLE BLACK.3mf` | 12 × Keycaps + 1 × Knob (`13`) | `18.10 × 18.10 × 9.35` (cap) / `15.00 × 15.30 × 18.24` (knob) | `39,646` triangles |
| `KEYCAPSET SIMPLE RED.3mf` | 4 × Accent Keycaps + 1 × Accent Knob (`5`) | `18.10 × 18.10 × 9.35` (cap) / `15.00 × 15.30 × 18.24` (knob) | `15,742` triangles |

</details>

---

## OLED Personality & Feedback *(Conceptual)*

The 0.96" `128 × 64` monochrome OLED is intended to turn a utilitarian macropad into an expressive desk companion—showing active profiles, analog dial/slider levels, and playful pixel-art states.

<div align="center">
  <img src="assets/oled-sprites.gif" alt="Conceptual 128x64 monochrome OLED pixel sprite preview" width="760" />
</div>

> *Note: The OLED frames above are conceptual design previews illustrating the intended visual direction, not captures from running firmware.*

---

## Planned Software Direction

The software stack is currently in the **planning and design phase**. The intended V1 workflow focuses on speed, portability, and zero cloud dependency:

- **Browser-Based, Local-First Configurator** — Configure keymaps and device behavior directly from a local web interface with no mandatory account or cloud service.
- **Visual Key Mapping Editor** — Assign key actions, macros, rotary encoder steps, and slider behavior on an interactive 3 × 4 layout.
- **Multi-Profile Manager** — Store and switch between multiple task-specific profiles (e.g., coding, media, design).
- **File-Based Import / Export** — Back up, share, and restore configurations as portable local files.
- **On-Device Feedback** — Sync active profile indicators, OLED pixel animations, and 8-LED WS2812B RGB presets.

*These capabilities are design goals for V1 and are pending PCB bring-up, firmware implementation, and validation.*

---

## Build Roadmap & Current Status

<div align="center">
  <img src="assets/build-roadmap.svg" alt="OPENPAD V1 build roadmap" width="880" />
</div>

| Area | Current State |
| :--- | :--- |
| **3D Enclosure & Keycaps (`.3mf`)** | Drafted in workspace (`5` `.3mf` part files) |
| **V1 Hardware Specification** | Defined (ESP32-S3 Mini, 3×4 Outemu Blue, OLED, RGB, Encoder, Slider, Touch) |
| **PCB Schematic & Layout** | Planned — not yet finalized or fabricated |
| **Firmware (USB HID / OLED / RGB)** | Planned — not yet implemented or tested |
| **Browser Configurator** | Planned — not yet implemented or tested |
| **Physical Prototype Assembly** | Pending PCB and component bring-up |
  
---

<div align="center">
  <img src="assets/signRev2White.svg" alt="OPENPAD V1 build roadmap" width="300" />
</div>