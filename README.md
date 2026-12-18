# Pi USB Cam

Modular, 3D-printed camera enclosures and mounts for behavioral video recording, designed by the Glover Lab at UIC. The v2 design integrates the Raspberry Pi and camera in one enclosure and supports adjustable camera and infrared illumination positioning.

![Pi USB Cam v2 installed above a behavioral chamber](docs/images/installed-hero.jpg)

> [!IMPORTANT]
> For new builds using Show-me webcam firmware, the original v2 listing recommends Raspberry Pi Zero W (first generation). Raspberry Pi 4 Model B hardware revision 1.5 and later is reported incompatible with that firmware; the Pi 4 case is retained for existing compatible setups. The 2022 paper predates this compatibility change.

## Downloads

[Download v2 (ZIP)](https://github.com/ejgloverlab/pi-usb-cam/archive/refs/tags/v2.zip) · [All versions](https://github.com/ejgloverlab/pi-usb-cam/releases)

| Files | Purpose |
| --- | --- |
| [Print-ready STL files](print/) | Individual parts for slicing and printing |
| [Shapr3D project](cad/pi-usb-cam.shapr) | Native editable design checkpoint |
| [STEP model](cad/pi-usb-cam.step) | CAD exchange and reference for hardware dimensions |

### Choose the parts

| Configuration | Parts |
| --- | --- |
| Raspberry Pi Zero enclosure | [Top](print/pi-zero-case-top.stl), [bottom](print/pi-zero-case-bottom.stl) |
| Raspberry Pi 4 enclosure | [Top](print/pi-4-case-top.stl), [bottom](print/pi-4-case-bottom.stl) |
| Separate IR LED enclosure | [Top](print/led-case-top.stl), [bottom](print/led-case-bottom.stl), [3 cm socket](print/led-socket-3cm.stl) |
| Adjustable mount | [Ball](print/ball.stl), [nut](print/nut.stl), [knob](print/knob.stl), [7 cm Pi arm](print/pi-arm-7cm.stl), [7 cm Pi socket](print/pi-socket-7cm.stl) |
| Box mount | [Mount](print/box-mount.stl), [arm](print/box-mount-arm.stl) |
| Tape mount | [Base](print/tape-mount-base.stl), [180° ring, d16.5](print/tape-mount-ring-180deg-d16.5.stl), [screw](print/tape-mount-screw.stl) |
| Cable management | [Cable clip](print/cable-clip.stl) |

The modular system supports multiple mounting arrangements. Select parts and quantities for your installation; the full set is not required for every build.

## Build & use

### Camera and firmware

Use the [published Pi USB Cam paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC9522465/) for camera electronics, firmware setup, and use:

- **Build the camera** and **Figure 2** — camera components and connections.
- **Figure 3** — setup and camera configuration.
- **Figure 4** and its Extended Data Figures 4-1 and 4-2 — independent IR LED wiring and illumination.
- **Figures 9–11** — example experimental mounting arrangements.

The original design uses the Arducam day-night vision camera. The paper describes v1 hardware; use the files and instructions in this repository for v2 printed parts.

### Print

| Setting | Recommendation |
| --- | --- |
| Material | PLA |
| Layer height | 0.2 mm |
| Orientation | Retain the supplied STL orientation |
| Infill | At least 40% gyroid for stability |
| Supports | As needed; use support interfaces where practical |

The original v2 listing records a BCN3D SIGMA printer. Use the written recommendation of at least 40% gyroid infill for stability.

### Assemble

![CAD model showing articulated camera and LED mounts](docs/images/cad-assembly-side.png)

The v2 enclosure integrates the Pi and camera, provides access to 3.3 V and ground for separate IR illumination, and uses a ball-and-socket joint for fine angular adjustment. The camera arm uses Hirth joints with 30° increments for repeatable placement. Assorted screws and nuts are required; use the editable CAD or STEP model to determine the hardware dimensions.

The September 27, 2025 revision separates the M2 fasteners holding the LED boards against the top enclosure from the M2.5 screw that closes the enclosure and secures the ball joint. Detailed illustrated assembly guidance is planned. For IR LED electrical wiring, follow Figure 4 and its supplementary figures in the paper; the newer enclosure geometry is not covered by that original figure.

![Example installation on a behavioral chamber](docs/images/installed-overview.jpg)

## Versions

- **v2** — integrated camera housing, interchangeable Pi enclosure options, articulated camera/LED mounts, and simplified cable routing.
- **v1** — historical files associated with the 2022 publication. [View archived v1](https://github.com/ejgloverlab/pi-usb-cam/tree/v1) · [Download v1 (ZIP)](https://github.com/ejgloverlab/pi-usb-cam/archive/refs/tags/v1.zip).

## Citation & attribution

Hou, S., & Glover, E. J. (2022). Pi USB Cam: A Simple and Affordable DIY Solution That Enables High-Quality, High-Throughput Video Capture for Behavioral Neuroscience Research. *eNeuro*, 9(5). [doi:10.1523/ENEURO.0224-22.2022](https://doi.org/10.1523/ENEURO.0224-22.2022).

[Glover Lab](https://www.ejgloverlab.com/3dprints) · [Original v2 listing](https://www.thingiverse.com/thing:6876821) · [Historical Pi 4 case](https://www.thingiverse.com/thing:5366056) · [Pi Zero case](https://www.thingiverse.com/thing:5526281) · [IR LED case](https://www.thingiverse.com/thing:5383865) · [G-clamp](https://www.thingiverse.com/thing:5383893).

## License

The v2 designs and GloverLab-authored repository material are licensed under [Creative Commons Attribution–NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/). See [LICENSE](LICENSE). Upstream attribution and applicable terms for historical designs are preserved in the v1 documentation.

## Contributing

Edit the authoritative CAD project in its authoring application; export the editable checkpoint and matching print files together. Keep filenames stable and commit both CAD and corresponding print changes in one revision. Use GitHub Issues to track gaps and pull requests to propose changes.
