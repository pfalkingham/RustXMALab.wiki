This page says what RustXMALab is for, how it relates to XMALab, how to cite it, and under what licence it is given.

## What it is for

RustXMALab measures how bones move from X-ray video, the method called XROMM (X-ray Reconstruction of Moving Morphology). Small radio-opaque markers, usually metal beads, are fixed in the bones. Two or more X-ray cameras film the animal from different directions. The program then:

1. removes the distortion of the X-ray images,
2. works out where each camera stands (calibration),
3. follows each marker through the video in every camera (marker tracking) and turns the matching points into 3D positions,
4. groups the markers of each bone into a rigid body and computes the bone's position and orientation in every frame,
5. helps you check the quality of the result,
6. exports the 3D points, the bone movements and the camera descriptions for animation programs such as Maya or Blender and for your own analysis.

It can also be used with ordinary light cameras, and with a single camera when only 2D points are wanted.

## How it relates to XMALab

XMALab was written by Benjamin Knörlein at Brown University and is the program most XROMM labs use. RustXMALab is a new program, written from scratch in the Rust language by Peter Falkingham, that does the same work:

- **The same window.** The window, its menus, panels, buttons and shortcuts were rebuilt control by control from XMALab 3, so anyone who knows XMALab will find their way. The look (colours, fonts) is that of the toolkit it is built with, not XMALab's.
- **The same files.** It opens XMALab 3 projects (`.xma`), and XMALab 3 opens projects saved by RustXMALab.
- **The same numbers, except where XMALab was wrong or could be improved.** Known faults of XMALab 3 are corrected, and a few things work differently on purpose: the filter cutoff, images deeper than 8 bits, and a new way of tracking with all cameras together. [Coming from XMALab 3](Coming-from-XMALab-3) lists every difference.

RustXMALab is not made by XMALab's authors. Report its faults to RustXMALab, not to them (see [Reporting Faults](Reporting-Faults)).

## Citing it

Work that uses this program should cite the paper that describes and validates XMALab:

Knörlein, B. J., Baier, D. B., Gatesy, S. M., Laurence-Chasen, J. D. and Brainerd, E. L. (2016). Validation of XMALab software for marker-based XROMM. *Journal of Experimental Biology* 219, 3701–3711. [https://doi.org/10.1242/jeb.145383](https://doi.org/10.1242/jeb.145383)

When you report results, also say which program and version produced them. For filtered data, say that the cutoff is the -3 dB cutoff of the two-pass filter (see [Filtering](Filtering)).

## Licence

RustXMALab is free software under the GNU General Public License, version 3 only (GPL-3.0-only), the same licence as XMALab. XMALab's own notice (copyright 2015 Brown University) applies to it as well: among its conditions, the name of Brown University may not be used to advertise or promote the program without the university's written permission, and the software comes with no warranty. The full text is in the files `LICENSE` and `NOTICE.md` of the program's source (and of the Linux archive that `cargo xtask dist` makes), and **View › About**, **RustXMALab license** shows XMALab's notice; `NOTICE.md` also lists the other works whose code was taken into it.

## Where the source is

The source code, the releases and the issue tracker are at [https://github.com/pfalkingham/RustXMALab](https://github.com/pfalkingham/RustXMALab). To build the program yourself, see [Building from Source](Building-from-Source).
