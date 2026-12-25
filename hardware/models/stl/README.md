# Printable parts

Every file in this folder is ready to slice, with one exception: **turn `InterfaceRing.stl` over
first**. It stands on its narrow neck; print it with the wide rim's flat face on the bed. Quantities and build order are in the
[assembly guide](../../../docs/assembly-guide.md); the [BOM](../../../docs/BOM.md) is the shopping
list for everything you cannot print.

| File | What it is |
| :--- | :--- |
| `Pillar.stl` | Upright of the vertical cage, three per tool; each carries two of the bearing sets the tool rod runs on |
| `SpacerFat.stl` | The "fat" spacer, ⌀10.8 body on a ⌀8 spigot. One per bearing set |
| `SpacerThin.stl` | The "thin" spacer, same three diameters. One per bearing set |
| `StopperV.stl` | Split clamp collar for an 8 mm rod, M3 cross screw |
| `AlignerH.stl` | Horizontal stop |
| `InterfaceRing.stl` | The ring the tool head couples to, with a knurled band round its neck, a knurled rim and a plain curved flare under the rim (Step 11) |
| `Plate_STEADY_HAND_TOOL.stl` | Name plate (Optional Step 13) |
| `Plate_HALFMARBLE_logo.stl` | Logo plate (Optional Step 13) |
| `InterfaceTweezers.stl` | Tweezer head |
| `InterfaceVacuumPen.stl` | Manual vacuum pen head |
| `InterfaceTemplate.stl` | The blank — start your own tool head from this one |
| `MagnetPusherNBody.stl`, `MagnetPusherNLetterFront.stl`, `MagnetPusherNLetterBack.stl` | The **N** magnet pusher: body and its two inlay letters (red). Seats magnets north face out — base pockets, ring bottom faces, the cage dock |
| `MagnetPusherSBody.stl`, `MagnetPusherSLetterFront.stl`, `MagnetPusherSLetterBack.stl` | The **S** magnet pusher: body and its two inlay letters (blue). Seats magnets south face out — tool heads, ring top faces |
| `MagnetPusherSleeve.stl` | Sleeve for a pusher's tip: print two, one for each pusher. How to use them: the [magnets guide](../../../docs/magnets.md) |
| `MagnetReference.stl`, `MagnetReferenceLetterN.stl`, `MagnetReferenceLetterS.stl` | The magnet reference: a ⌀10 × 30 mm cylinder with a magnet in each end and its two inlay letters (red N, blue S), to check which way round a seated magnet is. Not yet printed or tried. How to use it: the [magnets guide](../../../docs/magnets.md#7-the-checks) |
| `MagnetCouponMouthUp.stl`, `MagnetCouponMouthDown.stl` | The two magnet coupons: 25 magnet seats each, ⌀3.70 to ⌀4.18 mm, to check how your printer prints the ⌀4 seats before you print the parts. How to read them: the [magnets guide](../../../docs/magnets.md#1-dial-in-your-printer-first-the-two-magnet-coupons) |
| `MagnetRigPuck.stl`, `MagnetRigPusher.stl`, `MagnetRigCap.stl` | The magnet rig: a puck that sits in a base tool pocket, a pusher and its flat cap. An optional guide for seating the base's magnets, not yet used on a printed base. How to use it: the [magnet rig](../../../docs/magnets.md#9-the-magnet-rig-the-bases-tool-pockets-guided) |

Adapters for third-party tools are one level up, in [`3rdParty/`](../3rdParty). [`3mf/`](../3mf) holds one
file, the third-party vacuum pen. Print plates for the tool's own parts are
not here yet: they come on funding.

## Not in this folder yet: the carriage, the base and the weight cups

Eight printable parts are still to come, so you will not find them here:

| Part | Where it is used |
| :--- | :--- |
| Horizontal cage | Assembly guide, Steps 5–6 |
| Vertical cage — three parts | Steps 7–8 |
| Base — the printed cup and screw-in top, filled with steel shot to 785 g | Step 1 |
| Weight cup and its screw-on lid, two of each | [Print list](../../../docs/print.md) |

**Every 3D model will be published when the campaign funds** — that is the commitment, and it is
part of what backing it pays for.

They are documented in the meantime, so the design is not a black box while you wait:

- the [assembly guide](../../../docs/assembly-guide.md) shows how the carriage and the base go
  together, in the order you would build them;
- the [BOM](../../../docs/BOM.md) lists what goes inside them — including the ballast, 1/4 in steel
  balls or about 2 mm cast steel shot, filled by weight;
- the [magnets guide](../../../docs/magnets.md) is the whole specification a
  tool head has to match. Nothing about it waits on the campaign, so a tool head of your own
  design is something you can build today, with `InterfaceTemplate.stl` as the starting blank.

[The campaign is on Crowd Supply.](https://www.crowdsupply.com/halfmarble/steady-hand-tool)
