# Pi USB Cam

3D-printed camera cases and adjustable mounts for behavioral neuroscience video recording.

![Pi USB Cam v2](docs/images/installed-hero.jpg)

## Overview

- Integrated Raspberry Pi and Arducam day-night camera enclosure, with interchangeable Pi Zero and Pi 4 options.
- Adjustable camera and IR LED mounts, ball-and-socket joints, 30° Hirth-joint increments and cable clips.
- **For new Show-me webcam builds, use Raspberry Pi Zero W (gen 1).** Pi 4B hardware revision 1.5 and later is not supported by the firmware used in this project.

The current printable files are in `print/`; editable Shapr3D and STEP files are in `cad/`. The original v1 design is in `archive/v1/`.

## Print

- PLA, 0.2 mm layer height, default part orientation.
- At least 40% gyroid infill for stability.
- Use support interfaces where practical.

## Assembly & use

![Camera and LED mounting assembly](docs/images/cad-assembly-side.png)

- Choose the camera case and mounting parts appropriate for your installation.
- Refer to the CAD model for screw and nut sizes.
- Follow the paper below (Figs. 2–4 and associated supplementary material) for camera construction, firmware, configuration and IR LED wiring. The paper predates v2's enclosure design.
- Detailed illustrated v2 LED enclosure assembly instructions are pending.

## Updates

- **2025-09-27:** Revised LED case: M2 screws and nuts secure the LED boards to the top; a separate M2.5 screw joins the enclosure halves and ball joint.

## Citation & license

Hou, S., & Glover, E. J. (2022). Pi USB Cam: A Simple and Affordable DIY Solution That Enables High-Quality, High-Throughput Video Capture for Behavioral Neuroscience Research. *eNeuro*, 9(5). [Paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC9522465/).

GloverLab — CC BY-NC 4.0 International. See `LICENSE`.
