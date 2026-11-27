A dataset is the project file (`.xma`) that holds your cameras, their undistortion and calibration, and the trials you track. This page explains how to make one from files on your own computer. To start from an XMA Portal download, see [Data from the XMA Portal](Data-from-the-XMA-Portal). If you have no calibration, see [New Trial without Calibration](New-Trial-without-Calibration). If another program has already calibrated your cameras, see [Calibration from another Program](Calibration-from-another-Program).

## What you need

- **One undistortion grid image per X-ray camera** (see [Undistortion of X-ray Images](Undistortion-of-X-ray-Images)). Light (video) cameras do not need one.
- **One or more images of the calibration object for each camera.** A calibration video works too (`.avi`, `.cine`, `.mp4`, `.mov`), but calibration from video has not yet been tried on real data.
- **For a calibration cube**, two small text files that describe it: the **frame specification** (`.csv`, the x, y, z position of every bead) and the **reference points** file (`.ref`, which names the four beads you will click first). See [Building a Calibration Object](Building-a-Calibration-Object) for what goes in them.
- **For a checkerboard**, nothing but its size (see [Calibration with a Checkerboard](Calibration-with-a-Checkerboard)).

## Steps

1. Click **New dataset** on the start window, or choose **File › New dataset** (Ctrl+N on Windows and Linux, Command+N on macOS). If the open dataset has unsaved changes, you are asked whether to save them first. The open dataset stays open until the new one has been created, so **Cancel** loses nothing.
2. Under **Cameras**, set **Number of cameras** with **-** and **+**. The dialog starts with two cameras.
3. For each camera:
   1. Choose **XRay Camera** or **Light Camera**.
   2. Tick **Flip images horizontally** if this camera's images are mirrored.
   3. Next to **Calibration image(s)**, click **...** and select the calibration image or images (`.png`, `.jpg`, `.bmp`, `.tif`) or a video. The number of files appears in brackets.
   4. For an X-ray camera, keep **Undistortion grid** ticked, click its **...** and choose the grid image. A light camera has no grid.
4. Under **CalibrationTarget**, choose the object you filmed:
   - **Cube**: click **...** next to **Frame specifications** and choose the `.csv` file, then click **...** next to **Reference points** and choose the `.ref` file. The reference file must name exactly four beads, or **Ok** rejects it and clears the box.
   - **Checkerboard**: fill in **Nb squares horizontal**, **Nb squares vertical** and **Squaresize**. All three are required.
5. Click **Ok**. The dataset is built in the background (the Progress panel shows "Create new dataset"). It opens in the **Undistortion** workspace if any camera has a grid, and otherwise in **Calibration**.
6. Save it with **File › Save dataset** (Ctrl+S, or Command+S on macOS). A new dataset has no file until you save it, and the window title shows a `*` while there are unsaved changes.

![The New dataset dialog with two X-ray cameras and a cube](images/dialog-new-dataset.png)

*The New dataset dialog: one box per camera, then the calibration object.*

If something is missing or a file cannot be read, a message says what is wrong. The dialog stays open with what you entered, so you can correct it.

## Units

RustXMALab does not assume any unit. Your 3D results are in whatever unit the frame specification file uses, or the unit you give the checkerboard's **Squaresize**. Use the same unit throughout a study.

## Next

Undistort the X-ray cameras ([Undistortion of X-ray Images](Undistortion-of-X-ray-Images)), then calibrate ([Calibration with a Calibration Object](Calibration-with-a-Calibration-Object) or [Calibration with a Checkerboard](Calibration-with-a-Checkerboard)), then add a trial ([Create a Trial](Create-a-Trial)).
