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
- Follow the paper below (Figs. 2–4 and associated supplementary material) for camera construction, firmware, configuration and the original IR LED setup. The paper predates v2's enclosure design.
- For the revised LED unit, follow the wiring instructions below. Detailed enclosure assembly instructions are still pending.

## IR LED wiring (v2)

The two original Arducam IR LED boards are wired in parallel using a short 22 AWG red/black harness and a 2-pin connector.

<img src="docs/images/led-wiring-back.jpg" alt="Rear view of the IR LED unit and separated wiring harness" width="500">

1. With power disconnected, prepare the harness with four ring terminals: two for positive (red) and two for ground (black). At one terminal of each polarity, crimp the supply lead and the jumper to the second board together into a single appropriately sized ring terminal. Insulate the crimps with heat-shrink tubing.
2. Secure the red ring terminals to the two board pads marked `+` and the black terminals to the pads marked `−`. The boards are rotated 180° relative to one another, so the matching terminals are diagonally opposite in the rear view. Do not wire positive to negative.
3. Route the two-pin connector through the enclosure opening. Fit heat sinks to the backs of both LED boards and keep the wires clear of the enclosure fasteners.
4. The published setup powers these original boards from the Pi's 3.3 V and ground header pins (e.g., physical pins 1 and 6). Verify the board rating, actual supply voltage and connector polarity before applying power; do not substitute 5 V without confirming compatibility. Check for shorts and test illumination under low-light conditions.

<img src="docs/images/led-wiring-front.jpg" alt="Front view showing the two LED lenses, photosensors and mounting screws" width="500">

See Fig. 4 and Extended Data Figs. 4-1 and 4-2 of the paper below for the original connector and wire-crimping guidance.

## Additional views

<img src="docs/images/installed-overview.jpg" alt="Pi USB Cam installation overview" width="300"> <img src="docs/images/installed-rear.jpg" alt="Pi USB Cam installation rear view" width="300">

<img src="docs/images/cad-assembly-front.png" alt="Camera and LED mounting assembly front view" width="300">

## Updates

- **2025-09-27:** Revised LED case: M2 screws and nuts secure the LED boards to the top; a separate M2.5 screw joins the enclosure halves and ball joint.

## Citation & license

Hou, S., & Glover, E. J. (2022). Pi USB Cam: A Simple and Affordable DIY Solution That Enables High-Quality, High-Throughput Video Capture for Behavioral Neuroscience Research. *eNeuro*, 9(5). [Paper](https://pmc.ncbi.nlm.nih.gov/articles/PMC9522465/).

GloverLab — CC BY-NC 4.0 International. See `LICENSE`.
