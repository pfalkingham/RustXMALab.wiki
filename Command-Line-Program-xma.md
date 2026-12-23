This page introduces `xma`, the command-line program that comes with RustXMALab, and gives one example of each of its commands. It is for people who want to process projects without the window, for example many trials in a script.

## What it is for

`xma` reads and writes the same project files (`.xma`) as the window program, without opening a window. It can report what a project holds, recompute it, export its results, apply a list of edits, track markers, build and calibrate a project from raw files, undistort and denoise images, and import XMA Portal downloads. It gives the same numbers as the window for the same request.

It is in the same download as `rustxmalab`. Run it in a terminal (Terminal on macOS and Linux, PowerShell or Command Prompt on Windows, where it is `xma.exe`). Two ways to get help:

    xma --help
    xma track --help

The second form works for every command and lists every option; this page shows only the main ones. In the options of `xma`, frames, markers, cameras and trials are numbered from 1, as in the window. In the scripts of `edit` and `calibrate` they are numbered from 0.

## Commands

**`info`**: what a project contains: cameras, calibration, trials, markers and rigid bodies, and the settings that change results with where each came from.

    xma info project.xma

**`recompute`**: open a project as the window does, report what changed, and save it if you ask. `--all` recomputes every trial.

    xma recompute project.xma --all -o project_recomputed.xma

**`export`**: write one of the **File › Export** files: `points2d`, `points3d`, `rigid-bodies`, `distances`, `precision`, `reprojection`, `mayacams`, `lut`, `events`, `trial-images` or `all-trials`. This writes the 3D points filtered at 25 Hz into the folder `exports`:

    xma export project.xma --out exports points3d --cutoff 25

**`edit`**: apply a list of edits, written in a text file one per line, to a project; each is applied as one step of the window would be. `xma edit --script-help` prints the format and every operation. Scripts number from 0: `marker=3` is marker 4.

    xma edit project.xma --script edits.txt -o project_edited.xma

**`track`**: track markers as the track buttons of the Marker tracking workspace do: one marker, the selected markers or all markers; one step or a whole run; forward (the default) or with `--backward`. This tracks all markers from frame 1 to frame 50:

    xma track project.xma --start 1 --kind all --to 50 -o project_tracked.xma

`--kind multi` (all markers) and `--kind multi-selected` use multi-camera tracking (see [Multi-Camera Tracking](Multi-Camera-Tracking)); `--multi name=value,...` changes its settings, which `xma track --help` lists. For example, the method without the three options that the window ticks at start:

    xma track project.xma --start 1 --kind multi -o project_tracked.xma --multi split_touching=0,stat_links=0,distance_placement=0

**`calibrate`**: build and calibrate a project from raw files with a script: create the dataset from the grid and calibration images and the cube's files, compute the undistortion, click the reference points, calibrate, add trials and save. `xma calibrate --help` lists the script's operations. Scripts number from 0. `ExportMayaCams2 dir=mayacams` writes the MayaCams 2.0 files into that folder within the one given with `--out-dir`.

    xma calibrate --script calibrate.txt -o calibrated.xma

**`denoise`**: the Trial dialog's **Denoise Images**: write denoised copies of every camera's frames, and with `-o` save the project linked to them.

    xma denoise project.xma --out denoised -o project_denoised.xma

**`import-portal`**: import a file downloaded from the XMA Portal. A project archive becomes a new dataset; a trial archive (`.xmatrial`) becomes a new trial of the project given with `--project`, or a dataset without calibration. The Portal itself is never contacted.

    xma import-portal trial.xmatrial --project project.xma -o project_with_trial.xma

**`undistort`**: **File › Undistort sequence**: write undistorted copies of image folders and videos, one TIFF per frame, with a camera's undistortion grid. `--camera` applies to the items after it, `-o` to the items before it.

    xma undistort project.xma --camera 1 --video Camera1.avi -o undistorted1

**`parity`**: compare RustXMALab with reference results recorded from XMALab 3 and write a report. It is used to test the program and needs the developers' reference data; you will not normally need it.

    xma parity pig_clean_format2 --report parity.md

## Settings and the XMALab 3 mode

The settings that change results (triangulation method, rigid-body options and so on) are read from the project; where the project has none, XMALab's defaults are used. Each can be given on the command line instead, for example `--triangulation 4` or `--default-marker-threshold 5`; the help of each command lists them. A project saved by `xma` stores the settings it was computed with.

`recompute`, `export`, `edit`, `calibrate`, `track`, `undistort`, `denoise` and `import-portal` take `--xmalab3-compat`, which gives XMALab 3's numbers exactly, its faults and its filter cutoff included. Use it to continue a study analysed with XMALab 3. The window has no such switch.

## Exit status

`xma` ends with 0 when it succeeded, 1 on an error, 2 when the command line was wrong, and 3 when `parity` found a difference, so a script can test whether each step worked. `edit` and `calibrate` also end with 1 when an operation of the script was not applied, `export trial-images` and `all-trials` when an image or file was not written, and every command that saves a project when a file of it could not be stored; the rest is saved all the same. With `--xmalab3-compat` a refused operation, a skipped image or a file that a save could not store gives 0.
