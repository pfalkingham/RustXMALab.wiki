If you only need 2D marker positions, for example from a single camera, you can skip undistortion and calibration. RustXMALab then tracks markers in each camera's images and exports their 2D positions. You get no 3D points and no rigid-body motion.

> A dataset made this way can never be given a calibration later. If you might want 3D data, make a normal dataset ([Create a Dataset](Create-a-Dataset)).

## Steps

1. Click **New trial without calibration** on the start window, or choose **File › New trial without calibration**. If the open dataset has unsaved changes, you are asked whether to save them.
2. Confirm that you want a trial without calibration. The question warns that a calibration cannot be added afterwards.
3. In the dialog that opens, type a name under **Name** (it starts as "Trial 1").
4. Set **Number of cameras** with **-** and **+**.
5. For each camera, under **Videopaths**, choose its recording with one of the two buttons:
   - the folder button (**Load Directory**) takes every image in a folder (`.png`, `.tif`, `.bmp`, `.jpg`, `.jpeg`), in natural order;
   - the video button opens a movie (`.cine`, `.avi`, `.mp4`, `.mov`) or lets you pick image files.

   To use a trial from the XMA Portal instead, click **Load XMA Portal file** (see [Data from the XMA Portal](Data-from-the-XMA-Portal)).
6. Click **Ok**. The new dataset opens in the **Marker tracking** workspace. If you click **Cancel** instead, nothing changes.

![The dialog for a trial without calibration](images/dialog-new-trial-without-calibration.png)

## Then

Place and track points as in any trial (see [Create or Import Points](Create-or-Import-Points) and [Tracking Points](Tracking-Points)). Without a calibration there are no epipolar lines, no 3D points and no reprojection errors. Export the result with **File › Export › 2D Points** (see [Export](Export)). Save the dataset with **File › Save dataset**.

Multi-camera tracking needs at least two calibrated cameras, so it is not available in a dataset without calibration (see [Multi-Camera Tracking](Multi-Camera-Tracking)).
