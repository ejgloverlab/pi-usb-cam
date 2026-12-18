# Pi USB Cam — v1

Original camera enclosures, IR LED housings and modular mounts associated with the 2022 Pi USB Cam publication. This historical snapshot contains the lab's retained v1 files; newer developments are in v2.

![Original Pi USB Cam enclosure and rod mount](docs/images/pi-4-camera/Side_view_rod_mount_Pic.jpg)

> [!IMPORTANT]
> For new builds running Show-me webcam firmware, the lab's later Thingiverse notice recommends Raspberry Pi Zero W (first generation); Pi 4B board hardware revision 1.5 and later is reported incompatible. The Pi 4 parts are retained for historical and compatible installations.

## Downloads

Original v1 filenames are retained to make the files directly recognizable from the paper and original build instructions.

| Assembly | Print-ready files | Editable CAD |
| --- | --- | --- |
| Pi 4 camera enclosure and mounts | [STL](print/pi-4-camera/) | [SolidWorks](cad/pi-4-camera/) |
| Pi Zero camera enclosure | [STL](print/pi-zero-camera/) | [SolidWorks](cad/pi-zero-camera/) |
| IR LED enclosure and mounts | [STL](print/ir-led/) | [SolidWorks](cad/ir-led/) |
| G-clamp | [STL](print/g-clamp/) | Native source not located in retained v1 folder |

## Build & use

For camera electronics, firmware setup, configuration and IR LED wiring, follow the [original paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC9522465/): Figure 2 for construction, Figure 3 for camera setup, and Figure 4 with its extended data for separate IR LED wiring. Table 2 identifies original printable components.

### Print

The original listings describe PLA and a 0.2 mm layer height; the camera and IR LED listings specify printing with a 0.4 mm nozzle. Use support interfaces where possible to improve joint fit and overhang quality. The original listings generally report 20% infill; the clamp can use higher density where strength is needed. Exact settings and hardware quantities depend on the chosen configuration.

### Pi 4 camera and mount

![CAD drawing of original Pi 4 rod mount](docs/images/pi-4-camera/Side_view_rod_mount_CAD.jpg)

The original design supports 16 mm rods, flat surfaces using a base and removable strips, and ring stands or shelves with the G-clamp. Print the arms with their narrow sides facing the bed to avoid support inside the ribbon-cable channel. Joint clearance was reduced to 0.2 mm on September 23, 2022.

- Camera case: four M2.5 × 22 mm socket-head screws and nuts.
- Each articulated joint: one M2.5 × 22 mm screw/nut; fit the nut into the adjustment knob.
- Each ring: one additional M2.5 × 16 mm screw/nut.
- Route the camera flex cable through the arm's channel before connecting it to the camera board.

[Original Pi 4 instructions](https://www.thingiverse.com/thing:5366056)

### Pi Zero camera

![Original Pi Zero camera with HQ camera configuration](docs/images/pi-zero-camera/HQ_Pic.jpg)

The case includes variants for the Arducam day-night camera and Raspberry Pi HQ camera. It provides access to the GPIO, heat sink, microSD card and micro-USB port, and works with the original mount system.

Secure the camera board to the top case with four M2.5 screws/nuts (10–16 mm). Close the enclosure and secure the Pi Zero with four M2.5 × 25 mm screws/nuts.

[Original Pi Zero instructions](https://www.thingiverse.com/thing:5526281)

### IR LED enclosure

![IR illuminator installed on the behavioral chamber](docs/images/ir-led/LED_box_mount_Pic.jpg)

Separate illumination reduces reflections and flare when recording through transparent surfaces; see Figure 4 of the paper for wiring, positioning and heat-sink guidance. The original enclosure uses two M2.5 × 16 mm screw/nut sets; each mounting joint uses one M2.5 × 22 mm set. The original IR LED joint clearance was 0.4 mm.

[Original IR LED instructions](https://www.thingiverse.com/thing:5383865)

### G-clamp

![Original G-clamp](docs/images/g-clamp/G-Clamp.jpg)

The original clamp is available in 28 mm and 40 mm widths; the larger was added September 22, 2022. Increase infill toward 100% for greater clamp strength as appropriate, noting the published warning that higher infill may make screw insertion more difficult. Insert the screw first, then attach the press; seat a round support rod in the corresponding groove.

[Original G-clamp instructions](https://www.thingiverse.com/thing:5383893)

## Citation & attribution

Hou, S., & Glover, E. J. (2022). Pi USB Cam: A Simple and Affordable DIY Solution That Enables High-Quality, High-Throughput Video Capture for Behavioral Neuroscience Research. *eNeuro*, 9(5). [doi:10.1523/ENEURO.0224-22.2022](https://doi.org/10.1523/ENEURO.0224-22.2022).

GloverLab's original camera mounts were inspired by [Raspberry Pi CAM Mount with integrated cable management](https://www.thingiverse.com/thing:2842300) by hamkers and redesigned for lab requirements. The G-clamp is remixed from [Adjustable Super Clamp](https://www.thingiverse.com/thing:3075868) by 247generator.

## License

The four original GloverLab Thingiverse listings linked above identify the designs as Creative Commons Attribution–NonCommercial (CC BY-NC). Preserve original attribution and applicable upstream license terms. The supplied listing snapshots do not identify a numbered license version.
