# Pi USB Cam — v1 (archive)

Original 3D-printed camera cases, IR LED enclosure and modular mounting tools associated with the 2022 Pi USB Cam paper. For new designs, use v2 in the repository root.

![Original Pi USB Cam enclosure and rod mount](docs/images/pi-4-camera/Side_view_rod_mount_Pic.jpg)

## Overview

The system supports Arducam day-night vision cameras for behavioral recording. The modular mounts accommodate rods, flat surfaces, ring stands and wire shelves. The Pi Zero case also includes a variant for the Raspberry Pi HQ camera. Separate IR LEDs can be positioned to reduce flare when filming through reflective surfaces.

For new Show-me webcam builds, use Pi Zero W (gen 1); Pi 4B hardware revision 1.5 and later is not supported by the firmware used in this project.

The original filenames are retained to match the published paper. Printable parts are in `print/` and available SolidWorks sources are in `cad/`. Native G-clamp source was not located in the retained archive.

## Print

- PLA; 0.4 mm nozzle and 0.2 mm layer height.
- The original camera and LED listings used 20% infill. The G-clamp can use up to 100% for additional strength; higher infill may make screw insertion harder.
- Use supports and support interfaces where required. Print camera mounting arms with their narrow sides on the bed to avoid support inside the ribbon-cable channel.
- Camera mount joint clearance is 0.2 mm; the original IR LED mount joint clearance is 0.4 mm.

## Assembly & use

For camera hardware, installation, configuration and IR LED wiring, follow the paper below (Figs. 2–4 and supplementary wiring instructions). Table 2 identifies printed components. The original mount system is modular; choose the parts and quantities appropriate to your setup.

### Pi 4 camera and mount

![Original Pi 4 rod mount](docs/images/pi-4-camera/Side_view_rod_mount_CAD.jpg)

- Camera case: 4 sets of M2.5 × 22 mm screws and nuts.
- Each joint: 1 set of M2.5 × 22 mm screw and nut; use the adjustment knob to house the nut.
- Each ring: 1 additional set of M2.5 × 16 mm screw and nut.
- Thread the ribbon cable through the arms before connecting it to the camera.
- Use the ring for a 16 mm rod, a base with removable strips for a flat surface, or the G-clamp for a ring stand or wire shelf.

### Pi Zero camera

![Pi Zero case](docs/images/pi-zero-camera/HQ_Pic.jpg)

- Secure the camera board to the top case with 4 sets of M2.5 screws and nuts (10–16 mm).
- Use another 4 sets of M2.5 × 25 mm screws and nuts to close the case and secure the Pi Zero.
- GPIO, heat sink, microSD and micro-USB access are retained.

### IR LED enclosure and mount

![Original IR LED mount](docs/images/ir-led/LED_box_mount_Pic.jpg)

- The enclosure houses the two IR LED boards supplied with the Arducam day-night camera. Refer to Figure 4 of the paper for separate illumination, wiring and heat sinks.
- LED case: 2 sets of M2.5 × 16 mm screws and nuts.
- Each mounting joint: 1 set of M2.5 × 22 mm screw and nut.

### G-clamp

![Original G-clamp](docs/images/g-clamp/G-Clamp.jpg)

- Available in 28 mm and 40 mm widths.
- Insert the screw into the clamp before attaching the press.
- For a round rod, seat it in the grooves of the clamp and press.

## Updates

- **2022-09-22:** Added the 40 mm G-clamp.
- **2022-09-23:** Reduced Pi 4 camera mount joint clearance from 0.4 to 0.2 mm.

## Citation & license

Hou, S., & Glover, E. J. (2022). Pi USB Cam: A Simple and Affordable DIY Solution That Enables High-Quality, High-Throughput Video Capture for Behavioral Neuroscience Research. *eNeuro*, 9(5). [Paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC9522465/).

GloverLab — original CC BY-NC licensing. Camera mount design inspired by hamkers; G-clamp remixed from 247generator. See `NOTICE` for original listings and upstream attribution.
