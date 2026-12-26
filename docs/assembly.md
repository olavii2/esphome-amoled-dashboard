# HomePuck: print and assemble

## Print

All files are already turned the right way.

| File | Quantity | Supports |
|---|---|---|
| `case_lid.stl` | 1 | No |
| `case_base.stl` | 1 | Yes, inside the battery bay only |
| `case_battery_cover.stl` | 1 | No |
| `dock_body.stl` | 1 | No |
| `dock_bottom_plate.stl` | 1 | No |
| `dock_clamp_frame.stl` | 1 | No |
| `dock_clamp_jaws.stl` | 1 (both jaws) | No |
| `dock_plug_gauge.stl` | 1 (assembly tool, not part of the finished dock) | No |

The lid and the base belong together: a key in the lid fits into a slot in the base. A lid with the key does not go on a base without the slot, see [Older prints](#older-prints).

Recommended settings:

| Setting | Value |
|---|---|
| Printer and nozzle | Bambu Lab H2C, 0.4 mm |
| Material | PLA Matte. PETG should work too |
| Layer height | 0.2 mm |
| Walls | 2, Arachne |
| Top and bottom layers | 5 and 3 |
| Infill | 15 %, grid |
| Supports | `case_base.stl` only: normal, on build plate only |
| Support interface | PETG with 0 mm top Z distance |
| Plates | Case: lid, base and battery cover. Dock: the other five files |

PETG between the support and the PLA part makes the support easy to remove. **If you print with one material only, set the support interface to the same material and use the default top Z distance.** With 0 mm the support would stick to the part.

Only two surfaces need support: the ceiling of the battery bay and the narrow ledge where the battery cover sits. In Bambu Studio, choose **normal (manual)** and paint them. With automatic supports the slicer may also fill the screw holes.

Remove all support material, also from the connector openings, so that nothing can rub the battery wires.

Size: case 53 × 62 × 31.5 mm. In the dock 59 × 68 × 85 mm.

## Before you start

You need eight M3 × 10 countersunk screws, a screwdriver and a multimeter. The screws cut their own thread in the plastic: drive them in straight and stop when they are snug.

1. **Install the software first.** Do the [first installation](software.md) over USB while the board is still loose, because the BOOT and PWR buttons are inside the finished case. Later updates go over Wi-Fi.
2. **Check the battery polarity.** Measure the battery plug with a multimeter and compare it with the + and − marks next to the **BAT** connector on the board. Do it now, while you can see the marks. If the polarity is reversed, do not connect the battery.

> **Battery warning.** Battery plugs are not wired the same way by every seller. A reversed battery can damage the board and is a fire risk. Never press, bend or puncture the cell, and do not leave the first charge unattended.

## Part 1: Case

![Case parts](images/case_exploded.png)

### Step 1. Put the display in the lid

<img src="images/assembly/case-1-display.png" alt="Display above the lid, USB-C port in line with the opening" width="560">

Lay the lid on a soft cloth, screen side down. Lower the display into it glass first, with the USB-C port at the opening in the side of the lid.

### Step 2. Push the base on

<img src="images/assembly/case-2-base.png" alt="Base above the lid, posts on both sides of the USB-C port" width="560">

Turn the base so that its two small posts go on either side of the USB-C port. The key inside the rim of the lid then meets the slot in the base, opposite the port. Press evenly until the base clicks.

<img src="images/assembly/case-2-key.png" alt="Key inside the rim of the lid and slot in the collar of the base, both opposite the USB-C side" width="640">

**Check:** the display does not rock, the lid does not turn, and the USB-C port is centered in its opening.

<img src="images/photos/case-front.jpg" alt="Photo: lid and base together, USB-C port in its opening" width="560">

### Step 3. Connect the battery

<img src="images/assembly/case-3-connector.png" alt="Battery bay from behind with the BAT, SPK and header positions" width="560">

Push the battery plug into **BAT** through the opening in the battery bay. Seen as in the picture, with the 8-pin header at the top, BAT is at the bottom left and SPK at the bottom right. They look alike, so read the marking on the board. SPK is for an optional speaker.

The dock also works without a battery. In that case, skip to step 4 and close the cover.

### Step 4. Close the battery cover

<img src="images/assembly/case-4-battery.png" alt="Battery, cover and two screws above the battery bay" width="480">

1. Lay the battery in the bay. Keep the wires beside or under the cell, away from the two screw holes.
2. Put the cover on with its ribs towards the battery. It should lie flat without force. If it does not, move the wires.
3. Fasten it with two M3 × 10 screws. Do not use longer screws.

<img src="images/photos/case-back.jpg" alt="Photo: battery cover closed with two screws" width="560">

## Part 2: USB-C plug clamp

The dock holds an ordinary USB-C cable. The plug is squeezed between two jaws in a small frame, and the **plug gauge** sets how far the plug sticks out. The gauge is only a tool: you take it off before the clamp goes into the dock. Keep it in case you change the cable.

The clamp fits straight plugs with a housing of about 8.5–13 × 4.5–9 mm. The rigid part, from the front of the housing to where the cable bends freely, can be 25 mm at most. Angled plugs do not fit.

### Step 5. Put the jaws in the frame

<img src="images/assembly/dock-1-jaws.png" alt="Two jaws going into the clamp frame from below" width="560">

1. Hold the frame with its sloped end up and slide both jaws in from below, sloped ends up. The V grooves face each other and the round recesses face the screw holes.
2. Turn an M3 × 10 screw into each side, just until its tip sits in the recess. The jaws now stay in place but leave room for the plug.

### Step 6. Set the plug depth with the gauge

<img src="images/assembly/dock-2-gauge.png" alt="Gauge above the clamp frame, USB-C plug below it" width="460">

1. Press the gauge onto the sloped end of the frame, hollow side down. It sits flat only one way round.
2. Push the USB-C plug into the frame from below, between the jaws, until its metal tip goes through the slot in the gauge.
3. Keep pushing until the plastic housing of the plug stops against the inside of the gauge.

This is how it looks cut in half:

<img src="images/assembly/dock-3-depth.png" alt="Cross-section: gauge on the frame, plug housing against the gauge, metal tip through the slot" width="620">

### Step 7. Tighten the clamp

1. Hold the plug against the gauge and tighten the two side screws in turns, half a turn at a time, so that the plug stays in the middle.
2. Stop when the plug no longer moves by hand. Too much force can crack the frame.
3. Pull the gauge off.

<img src="images/assembly/dock-4-clamped.png" alt="Finished clamp with the plug housing slightly above the frame" width="520">

**Check:** the plastic housing stands about 1.8 mm above the frame, and the metal tip is straight and centered.

## Part 3: Dock

![Dock parts](images/dock_exploded.png)

### Step 8. Put the clamp in the dock

<img src="images/assembly/dock-5-insert.png" alt="Clamp going into the upside-down dock, cable towards the channel" width="560">

1. Turn the dock upside down.
2. Lower the clamp into the opening with the metal tip first. The flat side of the frame faces the cable channel, and the side with the chamfered edges faces the front. It does not go in the other way round.
3. Press the cable into the channel so that it comes out at the back.

### Step 9. Close the bottom

<img src="images/assembly/dock-6-plate.png" alt="Bottom plate with two pillars and four screws above the dock" width="520">

1. Put the bottom plate on with its two pillars going into the opening. They keep the clamp from sinking when you push the display down.
2. Make sure the cable is not pinched, then fasten the plate with four M3 × 10 screws.
3. Add four Ø 7 mm rubber feet in the round recesses if you like.

The finished dock from the front and from behind:

<img src="images/photos/dock-front.jpg" alt="Photo: finished dock, metal tip of the plug standing up in the middle" width="410"> <img src="images/photos/dock-back.jpg" alt="Photo: finished dock from behind, cable coming out at the bottom" width="410">

### Step 10. Try it

<img src="images/assembly/dock-7-seated.png" alt="Cross-section of the display in the dock" width="520">

Lower the display into the dock, USB-C port down and screen to the front. It should slide onto the plug without force and lift off with one hand. Connect the cable to a USB charger and check that the display gets power.

<img src="images/photos/docked.jpg" alt="Photo: display in the dock" width="560">

## If something does not fit

| Problem | What to do |
|---|---|
| The base does not click onto the lid | Turn it so that the posts are beside the USB-C port and the key is at the slot, and remove leftover support material. A base printed before this change has no slot, see [Older prints](#older-prints) |
| The metal tip does not go through the gauge | Clean the slot with a knife. The gauge must sit flat on the frame |
| The display does not go all the way down | The plug sticks out too far. Take the clamp out and repeat steps 6 and 7 |
| The display goes down but gets no power | The plug sits too low or has slipped. Repeat steps 6 and 7, and try the cable directly in the display |
| The plug is to one side of the port | Take the clamp out, loosen the screws, center the plug with the gauge and tighten both sides equally |
| The bottom plate does not close | The rigid part of the plug is too long, or the cable is not in its channel |

The side screws cannot be reached while the clamp is in the dock. Remove the bottom plate and take the clamp out to adjust it.

## Older prints

In the first version the lid could turn on the base and cover the USB-C port. To fix a case you have already printed, print the new lid and base. The battery cover and the dock stay the same.

<img src="images/update-key-and-slot.png" alt="New lid with a key and new base with a slot, both marked in orange" width="410"> <img src="images/update-key-fit.png" alt="The key of the lid drops into the slot of the base, with a cut through the closed joint" width="410">

You can also keep the old base: print only the new lid and file a slot into the round collar of the base, opposite the two posts. The slot is 4.4 mm wide, 1.1 mm deep and as high as the collar. Take the battery and the display out first, and remove all plastic dust before you put them back. An old lid fits the new base, but it can still turn.
