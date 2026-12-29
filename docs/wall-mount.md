# HomePuck: wall mount for acoustic slat panels

An optional add-on that hangs HomePuck on an acoustic slat panel without screws or glue. A small lock turns behind two slats, and a holder slides on top of it.

| | |
|---|---|
| ![HomePuck in its dock on the dock shelf](images/photos/wall-dock.jpg) | ![HomePuck in the 0 degree holder](images/photos/wall-display.jpg) |
| ![HomePuck in the 15 degree holder](images/photos/wall-15deg.jpg) | ![Empty dock shelf on the panel](images/photos/wall-shelf.jpg) |

![Holders at 0, 5, 10 and 15 degrees and the dock shelf on a slat panel](images/wall/wall-options.png)

## Choose your parts

Print **one lock and one holder or shelf**. The lock is the same for all of them, so you can change the angle later by printing only a new holder.

| File | Use it when | Screen from the slats |
|---|---|---|
| `wall_lock.stl` | Always needed | |
| `wall_holder_0deg.stl` | The display is at eye level | 39 mm |
| `wall_holder_5deg.stl` | The display is a little below eye level | 43 mm |
| `wall_holder_10deg.stl` | The display is clearly below eye level | 48 mm |
| `wall_holder_15deg.stl` | The display is low on the wall | 51 mm |
| `wall_dock_shelf.stl` | You want the charging dock on the wall | 60 mm |

> **Test status:** the lock, the 0° and 15° holders and the dock shelf are printed and work as intended. The 5° and 10° holders use the same lock and the same fit, but they have only been checked in the 3D model.

The tilted holders turn the screen up towards you. In every holder the screen and the USB-C port stay free, so you can also charge the display on the wall with a cable.

## Check your panel first

| | |
|---|---|
| Gap between the slats | 13 mm |
| Slat thickness, from the felt to the front | 10 mm |
| Slat width | 27 mm. Wider is fine too |
| Room behind each slat for the lock | About 11.5 mm on both sides of the gap |

The wings of the lock go between the slat and the felt. If the felt is glued all the way to the edge of the slat, loosen it at that spot with a thin knife. **Print the lock first** and try it before you print the holder.

## Print

All files are already turned the right way. The same settings work for every part:

| Setting | Value |
|---|---|
| Printer and nozzle | Bambu Lab H2C, 0.4 mm |
| Material | PLA Matte. PETG should work too |
| Layer height | 0.2 mm |
| Walls | 3, Arachne |
| Top and bottom layers | 5 and 3 |
| Infill | 15 %, gyroid |
| Supports | None |
| Brim | Auto, 5 mm. The lock stands on a narrow edge, so check that it gets a brim |
| Plate | Textured PEI. Print each holder together with its lock |

| File | Material, about |
|---|---|
| `wall_lock.stl` | 6 g |
| `wall_holder_0deg.stl` | 24 g |
| `wall_holder_5deg.stl` | 27 g |
| `wall_holder_10deg.stl` | 30 g |
| `wall_holder_15deg.stl` | 33 g |
| `wall_dock_shelf.stl` | 33 g |

Use PETG if the wall gets warm, for example in direct sun.

## Step 1. Lock

<img src="images/wall/wall-1-lock.png" alt="Lock pushed into the gap, turned 90 degrees clockwise and locked" width="820">

1. Hold the lock with its beveled edge to the left and push it into the gap until the plate is against the slats.
2. Turn it 90° clockwise until it stops. The beveled edge is now up.

<img src="images/photos/wall-lock.jpg" alt="Lock in place between two slats, beveled edge up" width="410">

Do not force it. If it does not turn, the wings are caught in the felt.

## Step 2. Holder

<img src="images/wall/wall-2-holder.png" alt="Holder above the lock, sliding down" width="450"> <img src="images/photos/wall-holder.jpg" alt="Empty 0 degree holder on the panel" width="370">

Slide the holder or the shelf down over the lock until it stops. The ridge on its back goes into the same gap and keeps it straight.

Press it down lightly before you put the display on. Friction alone keeps the lock at its height. If it slides, press the felt back against the slats or move to another spot.

## Step 3. Display

<img src="images/wall/wall-3-display.png" alt="Display above a tilted holder, USB-C port down" width="560">

Lower the display into the holder from above, USB-C port down. To take it off, lift it about 3 cm. With a tilted holder, lift along the tilt first and then pull it towards you, so that it does not touch the slats.

## Dock shelf

Do steps 1 and 2 with `wall_dock_shelf.stl`, then add the dock.

<img src="images/wall/wall-4-cable.png" alt="USB-A plug going straight down through the opening in the shelf" width="410"> <img src="images/wall/wall-5-dock.png" alt="Dock going down onto the shelf, inside the rim" width="410">

1. Drop the other end of the dock cable straight down through the opening. Plugs up to 16 × 8 mm fit.
2. Lower the dock onto the shelf inside the 2 mm rim, cable side towards the wall. The cable goes into the slot in the back plate.
3. Lower the display into the dock.

The dock stands loose on the shelf. **Hold the dock with one hand when you lift the display**, and lift in the direction of the dock.

The round recesses on the back of the shelf are for two Ø 7 mm rubber feet. They give more grip if the shelf slides on the slats.

> Do not lean on the holder or on the front edge of the shelf. They are meant for the weight of the display and the dock only.
