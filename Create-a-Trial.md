A trial is one recording: the video or image sequence of each camera, taken with the calibration of the dataset. This page shows how to add one so that its markers can be tracked.

## Before you start

The cameras must be calibrated (see [Calibration with a Calibration Object](Calibration-with-a-Calibration-Object)), or the dataset must have been made with **New trial without calibration** (see [New Trial without Calibration](New-Trial-without-Calibration)). Until then the Toolbox of the **Marker tracking** workspace only says "You first have to calibrate your cameras".

Each camera needs either a folder of images (`.png`, `.tif`, `.bmp`, `.jpg`, `.jpeg`) or a video file (`.cine`, `.avi`, `.mp4`, `.mov`). Uncompressed and MJPEG AVI, `.cine` files and image sequences are read directly. H.264, HEVC and other compressed videos need the free programs `ffmpeg` and `ffprobe` installed on your computer (on the `PATH`, or next to the `rustxmalab` program); nothing of FFmpeg is built into RustXMALab.

## Adding the trial

1. Choose **Marker tracking** in the **Workspace** list at the top of the window.
2. Open the dialog in one of three ways: the **Add Trial** button that the Toolbox shows while the dataset has no trial, the **+** beside the **Trial** list in the bar at the top, or the **Add trial** button in the middle of the window while the dataset has no trial.
3. The dialog **Select videopaths for new trial** opens. Under **Name**, keep the name offered ("Trial 1", "Trial 2", ...) or type your own. Two trials cannot have the same name, and "Default" is kept for the Default trial.
4. Under **Videopaths** there is one box per camera, named after the camera. In each box, either:
   - press the folder button (**Load Directory**) and choose the folder that holds that camera's images. All images of the folder are taken, in natural order (`frame2` before `frame10`); or
   - press the film button and choose the video file (or pick several image files yourself).

   The box then shows the folder or file, and the number of files after **Video path**.
5. Press **Ok**. The new trial becomes the active trial and opens in the Marker tracking workspace.

If something is wrong (no name, a camera without files, cameras with different numbers of frames), an error message says what, and the dialog stays open so you can correct it.

![The New trial dialog](images/dialog-new-trial.png)

*One box per camera: the folder button reads an image sequence, the film button a video.*

## A trial from the XMA Portal

The XMA Portal exports a trial as an `.xmatrial` file (zipped image sequences per camera, with the frame rate and other metadata). In the same dialog:

1. Press **Load XMA Portal file** and answer the question about where the data is extracted: into your workspace folder if you set one, otherwise next to the dataset's file (or next to the Portal file).
2. Choose the `.xmatrial` (or `.zip`) file. You are asked whether to delete it after the import; it is deleted only if the import succeeded.
3. The extraction runs with a progress bar. The dialog comes back with the trial's name and each camera's files filled in.
4. Press **Ok**. The trial takes the frame rate from the Portal file.

Image sequences (JPG) are faster to step through and track than compressed video, which is why the Portal offers them. See also [Data from the XMA Portal](Data-from-the-XMA-Portal).

## The trial's settings

The cog beside the **Trial** list opens the trial's own dialog (**Trial : <name>**):

- **Recording Speed (fps/Hz) :** the frame rate, used for time in the plots and for filtering. Set it if your trial did not come from the Portal.
- **Cutoff Frequency (Hz) :** and **interpolate in 3D**: see [Filtering](Filtering) and [Untrackable Markers and Interpolation](Untrackable-Markers-and-Interpolation).
- **Reference Calibration :** which calibration image set the trial uses.
- **Change Trial Data** reopens the trial dialog to point a camera at other files.
- **Force Update Trial** recomputes the whole trial.
- **Delete Trial** removes the trial after a question.

![The trial's settings](images/dialog-trial.png)

Every change made here is one undo step (**Edit › Undo**), and nothing is written when you only open the dialog and press **Cancel**. Unlike XMALab 3, the frame rate is stored exactly as you type it.

## Good to know

- A dataset can hold many trials. The **Trial** list in the top bar switches between them.
- A trial imported from another dataset (**File › Import**) gets a free name, such as "Trial 1 (2)", when this dataset already has a trial of that name.
- **Add Default Trial** in the same dialog makes a "Default" trial that holds no images: a template of markers and rigid bodies that other trials can be linked to (the **from default** box and **Apply to trials** button in the Points window).
- When a trial's images have moved, RustXMALab searches the project's folder and its subfolders for them, as XMALab does, and asks for the folder if it still cannot find them.
- Hiding a camera with the camera cog at the top right means its images are not loaded while it is hidden, so stepping and playing are faster.

Next: [Create or Import Points](Create-or-Import-Points).
