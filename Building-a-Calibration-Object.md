A calibration cube is a rigid object with metal beads at precisely known positions. Four of the beads are marked with lead shapes so they can be identified in an X-ray image. This page describes a cube you can build from Lego and the two text files that tell RustXMALab about any cube.

## A Lego calibration cube

J.D. Laurence-Chasen designed two cubes built from Lego bricks, each with 64 beads:

| Cube | Bead spacing (x, y, z) |
|---|---|
| Large | 64, 64 and 57.6 mm |
| Small | 40, 40 and 38.4 mm |

The construction manual and each cube's frame specification and reference files can be downloaded from XMALab's own wiki: [How to build a calibration object](https://github.com/XROMMPackages/xmalab/wiki/How-to-build-a-calibration-object).

Those files were written for XMALab, and RustXMALab reads the same formats (below). Before you rely on them, open them in a text editor and check that they match the descriptions on this page.

## The frame specification file (`.csv`)

This file lists the position of every bead:

- **First line: a header.** Its content is not used, with two exceptions. If it contains the word `white`, the beads are taken to be white (bright) instead of dark. If its first three comma-separated fields start with `s` and it has more than three fields, the numbers after each `s` scale x, y and z.
- **Every following line: one bead**, as `x,y,z`, optionally followed by `,name`. Numbers use a full stop for decimals. A line with fewer than three fields is an error, and RustXMALab names the line. Do not leave a blank last line.
- The beads are numbered from 1 in the order of these lines.
- Use any unit (mm or cm). All 3D results of the dataset are in that unit.

For example:

```
x y z
0,0,0
0,0,6.5
0,0,13
```

## The reference points file (`.ref`)

This file names the four marked beads, one per line, as the bead's number (its line in the frame specification, counting from 1), a space, and a short name made of letters, digits and spaces (up to 20 characters):

```
26 circle
43 rectangle
42 triangle
34 pentagon
```

The file must contain exactly four such lines, or the **New dataset** dialog refuses it. Write the numbers without leading zeros: as in XMALab, a number such as `026` is read as an octal number (22). The order of the lines is the order of the **references** rows in the Calibration Toolbox, which is the order in which you click the beads (see [Calibration with a Calibration Object](Calibration-with-a-Calibration-Object)).

When you save a dataset, copies of both files are stored with the project, in its `CalibrationObject` folder.
