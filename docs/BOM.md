# Steady Hand Tool

**A stabilizing pick-and-place arm for precision SMD assembly.**

[![Project Status](https://img.shields.io/badge/Status-Open%20Source-green.svg)](https://halfmarble.com/blogs/news/steady-hand-tool)
[![License: CERN-OHL-S-2.0](https://img.shields.io/badge/License-CERN--OHL--S--2.0-blue.svg)](../LICENSE)

---

## 🛒 Bill of Materials (BOM)

The Steady Hand Tool is designed for easy sourcing. You can find the links and visual references for each component below.

### 🏗️ Structural Hardware

| Image | Item | Specification | Purpose |
| :---: | :--- | :--- | :--- |
| <img src="images/rods.jpg" width="100"> | [**Carbon Fiber Rods**](https://www.amazon.com/dp/B0CXP6992R) | 8mm Diameter x 300mm | 2 horizontal rails, 1 vertical mast, 1 vertical tool rod. **4 required** |
| <img src="images/bearings.jpg" width="100"> | [**MR128ZZ Bearings**](https://www.amazon.com/dp/B075CM2XNJ) | 8 x 12 x 3.5mm | Frictionless carriage movement. **14 required** |
| <img src="images/magnets.jpg" width="100"> | [**Magnets**](https://www.amazon.com/dp/B08NZS7WBK) | 4mm x 2mm Neodymium | Magnetic tool coupler interface. **Orientation matters** — see the [magnets guide](magnets.md). **78 required**, buy at least 90. ⚠️ **Dangerous if swallowed, and to people with implanted electronic devices**: read [magnet safety](magnets.md#magnet-safety) first |
| <img src="images/weights.jpg" width="100"> | [**Steel balls**](https://www.amazon.com/dp/B00JZ18B1A) | 1/4 inch | Round steel shot, about **660 g** per base: fills the printed base to **785 g** with its 24 magnets seated. |
| <img src="images/cast-steel-shot.jpg" width="100"> | [**Cast steel shot**](https://www.amazon.com/dp/B09G3LBN26) | S-780, about 2 mm | Option, in place of the steel balls: about **660 g** per base, filled by weight to **785 g** with its 24 magnets seated. |

**Magnet count, broken down:** 24 in the base (four tool pockets, six each), 12 in the two tool
heads (tweezers and vacuum pen, six each), 12 in the interface ring (six on the bottom face and six
on the top), 6 in the vertical cage, 6 in the AlignerH, 6 in the StopperV and 12 in the two weight
cups (six each) — 78 in total. The tips of the two magnet pushers take 4 more, the optional magnet
reference 2 and the optional magnet rig 2, which makes 86. Buy 90; they are small, and one will find the floor. That is enough for one
tool. Only if you make the three master parts for checking several kits
([magnets guide](magnets.md#5-the-one-time-set-up), step 6) do you need 24 more.

### 🔩 Fasteners

| Image | Item | Specification | Purpose |
| :---: | :--- | :--- | :--- |
| <img src="images/fasteners.jpg" width="100"> | [**M3 Hardware**](https://www.amazon.com/dp/B0GZVTMPPP) | Socket head, 12.9 alloy steel, black oxide. Needed: 33 x M3 16mm, 2 x M3 8mm, and 29 M3 nuts. The kit holds 30 x M3 16mm: **buy at least 5 more M3 16mm** | Structural assembly of the arm and the base's rod clamp |

**One M3x16 and its nut go into the base**, where they close the clamp on the vertical mast; every other one goes into the arm. The step-by-step breakdown is in the
[assembly guide](assembly-guide.md#-preparation-fasteners-sorting).

If you run out of **M3 x 16mm** bolts, you can easily replace them with the next longest one you have in parts like **Base**, **InterfaceRing** or **Bearing sets**. Do not do this in the vertical cage plates or the horizontal cage's centre set bolts.

### 🧩 Fasteners and magnets per part

Where each fastener and magnet above goes. **Qty** is how many of the part one tool has; the
printed parts are in the [print list](print.md).

| Part | Qty | M3 8mm | M3 16mm | M3 nuts | Magnets |
| :--- | :---: | :---: | :---: | :---: | :---: |
| Horizontal cage | 2 | – | 12 for the pair | 12 for the pair | – |
| Pillar | 3 | – | 2 each = 6 | 2 each = 6 | – |
| Vertical cage, bottom | 1 | – | 3 | – | 6 |
| Vertical cage, middle | 1 | – | 3 | 3 | – |
| Vertical cage, top | 1 | – | 3 | – | – |
| AlignerH (horizontal stop) | 1 | – | 2 | 2 | 6 |
| StopperV (vertical stop) | 1 | – | 1 | 1 | 6 |
| Interface ring | 1 | – | 2 | 2 | 12 |
| Tool head (tweezers) | 1 | 2 | – | 2 | 6 |
| Tool head (vacuum pen) | 1 | – | – | – | 6 |
| Weight cup | 2 | – | – | – | 6 each = 12 |
| Base | 1 | – | 1 | 1 | 24 |
| **Total** | | **2** | **33** | **29** | **78** |

- 14 of the 33 M3x16 go through the bearing sets: 8 in the two horizontal cages and 6 in the
  pillars. Of the cages' other 4, two join the two cages to each other and one in each cage
  clamps the vertical mast.
- The 3 M3x16 of the **Vertical cage, bottom** and the 3 M3x16 of the **Vertical cage, middle** form
  their own thread in the pillars and take no nut.
- The 3 M3x16 of the **Vertical cage, top** go in from that part and pass into the
  **Vertical cage, middle**, where their nuts sit.
- The M3x16 and nut of the **Base** close the rod clamp inside the **BaseBottom** on the vertical
  mast. Tighten it only until the mast has no wobble but still turns by hand, and check that before
  any shot goes into the open BaseBottom; the clamp ends up under the shot.
  See [Step 1 of the assembly guide](assembly-guide.md#step-1-base).
- The M3x8 and their nuts clamp the tweezers. A vacuum-pen or template head takes none.
- The interface ring stays on the tool; the tool heads come off it.

### 🔧 Tools

| Image | Item | Specification | Purpose |
| :---: | :--- | :--- | :--- |
| <img src="images/tweezers.jpg" width="100"> | [**Reverse Tweezers**](https://www.amazon.com/dp/B07V8SLF2T) | Reverse action (self-closing) — squeeze to open | Holding SMD parts during placement |
| <img src="images/vacuum-pen.jpg" width="100"> | [**Squeeze-Bulb Vacuum Pen**](https://www.amazon.com/dp/B09LLV9CW2) | A set of two pens: use the squeeze-bulb pen, not the push-button one, with its probes and suction cups | Picking up SMD parts; used with the vacuum-pen tool head |
| <img src="images/tools.jpg" width="100"> | [**Ball-Hex Drivers**](https://www.amazon.com/dp/B0021O1A1G) | Metric Allen Key Set | Recommended for assembly |
