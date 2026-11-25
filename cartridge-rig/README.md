# Cartridge rig

Film transport test rig with a removable cartridge. The rings, throat rollers
and both spools sit in a cartridge (base plate + two posts + cap). You wrap the
film around the outside of the cartridge, lower it into the body and fix the
cap with two thumbscrews.

Design: `cartridge-rig.sc` (SolidCraft). Renders: `cartridge.png` (cartridge
out of the body), `section.png` (section through the assembly).

![Exploded view](exploded-view.png)

`exploded-view.png` is rendered from `cartridge-rig-exploded.sc`, a copy of the
design with all hardware modelled and moved apart. That copy is frozen: it does
not follow parameter changes in `cartridge-rig.sc`, and it predates the
pull-up spool pins (it still shows fixed pegs under the cap).

## Film path

![Film path](film-path.svg)

`film-path.svg`: the film path seen from above, to scale.

## Printed parts

| Part | File | Qty | Print orientation |
|---|---|---|---|
| Body | `stl/Body.stl` | 1 | floor on the bed |
| Cartridge base | `stl/CartridgeBase.stl` | 1 | plate on the bed, posts up |
| Top cap | `stl/TopCap.stl` | 1 | top face on the bed |
| Bottom ring | `stl/BottomRing.stl` | 1 | ledge/flange on the bed |
| Top ring | `stl/TopRing.stl` | 1 | upside down, inward ledge on the bed |
| Thumb knob | `stl/ThumbKnob_x2.stl` | 2 | flat face on the bed, pocket up |
| Spool pin | `stl/SpoolPin_x2.stl` | 2 | upright, D-shaped end on the bed, tip up |
| Spool pin knob | `stl/SpoolKnob_x2.stl` | 2 | top face on the bed, holes up |
| Throat roller | `../transport-rig/stl/ThroatRoller_x2.stl` | 2 | upright, coned end down |
| Spool shaft | `../transport-rig/stl/SpoolShaft_x2.stl` | 2 | stem down |
| Knob | `../transport-rig/stl/Knob_x2.stl` | 2 | as before |
| GoPro mount plate | `../transport-rig/stl/MountPlate.stl` | 1 | disc on the bed, prongs up |
| Pinhole clamp | `../transport-rig/stl/PinholeClamp.stl` | 1 | flat |
| Lens cap | `../transport-rig/stl/LensCap.stl` | 1 | top face on the bed |

No supports needed. All parts in PLA.

## Hardware

| Item | Qty | Where |
|---|---|---|
| 623 bearing (3 × 10 × 4 mm) | 7 | 2 in each throat roller (4), under the bottom ring (3) |
| M3 threaded rod, 80 mm (no cutting needed) | 2 | throat roller axles: threaded into the base, through the roller, through the cap |
| M3 nut (dome/acorn nut looks tidier) | 2 | on top of the cap, one per rod |
| M3 × 6 cap screw | 5 | mount plate into the floor (3), pinhole clamp into the cap (2) |
| M3 × 8 cap screw | 3 | bottom-ring bearings, from above into the base |
| M3 × 10 cap screw | 2 | cap into the two cartridge posts |
| M3 × 12 cap screw | 2 | thumbscrews: through knob and cap into the body |
| M3 washer, 6.8 mm OD | 12 | under every nut and screw head except the thumbscrews (2 + 3 + 3 + 2 + 2) |
| Magnet 5 × 1 mm | 12 | stacked 2 per pocket: 2 pockets in the cap top, 2 in the lens cap (8); single: 1 in each spool pin knob, 1 in the cap under it (4) |
| Felt washer, ~20 mm OD, 6 mm hole | 1 | supply brake, between supply knob and floor |
| Can aluminium foil, max. 12 mm wide (11 × 11 mm) | 1 | pinhole, under the clamp; wider foil stops the lens cap from sealing |
| Cord, ~2.5 mm | 1 | lens cap to the GoPro mount |
| Superglue (optional) | – | if a screw head sits loose in its thumb knob |
| 120 spool | 2 | one with film (or scrap film / paper for the test), one empty take-up |

All M3 screws self-tap into 2.5 mm holes in the plastic; no other nuts needed.

## Assembly notes

- Press a 623 bearing into each end of both throat rollers.
- Bottom ring: lay it on the base, then fit the three bearings on their M3 × 8
  screws with a washer on top. The ring's inner ledge sits under the bearings,
  so nothing falls out.
- Top ring: snap it over the keeper collar on the underside of the cap. If it
  is too tight, sand the keeper edge lightly.
- Thumb knobs: press an M3 × 12 screw head into each knob pocket.
- Spool pins: glue one magnet into each of the two small pockets in the cap
  top next to the spool positions, and one into each pin knob. Check the
  polarity first: knob and cap magnet must attract. Push each pin up from
  under the cap (collar first into the recess in the stub, flat side toward
  the middle of the cap) and press its knob onto the D-shaped end until it
  bottoms out. The collar keeps the pin from coming out; the magnets hold it
  down.
- Rods: screw each rod into the base until its end is flush with the underside
  of the base, not further. The base floats only 0.3 mm above the body floor,
  so a rod sticking out below would lift the cartridge. About 3.4 mm of an
  80 mm rod then sticks out above the nut; that is fine, it can't shade the
  image.
- Cartridge: put rollers in, spools on the base, screw rods into the base, lay the cap on
  and fix it with the two M3 × 10 screws into the posts and the rod nuts.
- Knobs: push the spool shafts up through the floor, felt washer under the
  supply knob, press the knobs on.

## Loading

1. Undo the two thumbscrews (2–3 turns; leave them in the cap) and lift the
   cartridge out by the cap.
2. Changing spools: pull a spool pin knob up (3 mm, it stops at the collar)
   and hold it. The pin tip disappears into the stub, and the spool slides
   out sideways, away from the rollers. Slide the new one in, centre it and
   let go: the magnet snaps the pin back into the spool end. Move the empty
   supply spool to the take-up side the same way.
3. Thread the leader from the supply spool round its roller, wrap the film
   around the outside of the rings (between the ring flanges) and back through
   the other roller to the take-up spool.
4. Turn the take-up spool by its flange until the film is taut; hold the supply
   spool with a finger (there is no brake outside the body).
5. Lower the cartridge into the body. If it stops about 3 mm short, turn the
   knobs until the keys drop into the spool slots.
6. Tighten the thumbscrews.
