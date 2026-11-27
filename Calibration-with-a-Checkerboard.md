Light (video) cameras are usually calibrated with a flat checkerboard, filmed in many positions. This page explains how to set up and calibrate a dataset from checkerboard images.

> RustXMALab's checkerboard calibration has been checked only on rendered images, because no real checkerboard set was available. On those it agrees with XMALab 3 to about 4 parts in a million. Try it on a copy of your data first.

## Before you start

- Film the board in **at least 10 positions**, one image per camera for each position, taken at the same moment. Cover each camera's whole field of view across the set, and vary the tilt and position of the board.
- Count the board's **inner corners**: the points where four squares meet, which is the number of squares minus one in each direction.
- Decide which corner of the board you will click first, and **click that same physical corner in every camera** (see "Two or more cameras" below).
- If the board's z axis should point up in your results, choose an axis under **Invert an axis during checkerboard calibration so that z is up** (**View › Settings**, **Calibration**) **before** you create the dataset. The board is built with the setting in force at that moment, and the dataset keeps it.

## Create the dataset

1. Open **New dataset** ([Create a Dataset](Create-a-Dataset)). For each camera choose **Light Camera** and select its board images.
2. Under **CalibrationTarget**, choose **Checkerboard**.
3. Enter the inner-corner counts in **Nb squares horizontal** and **Nb squares vertical** (inner corners, not squares). Enter the side of one square in **Squaresize**. All 3D results are in that unit, so if you enter it in centimetres, results are in centimetres.
4. Click **Ok**. The dataset opens in the **Calibration** workspace.

![The New dataset dialog with Checkerboard chosen](images/dialog-new-dataset.png)

## Find the corners

1. In each image, the Toolbox asks you to **Click on the interior upper left corner of the chessboard**. Click that inner corner.
2. RustXMALab finds every corner of the board and numbers them from your click. Once a camera has corners in two or more images, it is calibrated over all of them automatically.
3. If the board is not found, a message says "Could not detect chessboard. Please try the manual mode". The Toolbox then asks you to click the board's **four outer inner corners**: the upper-left one first, then the others in turn around the board, clockwise. RustXMALab predicts the remaining corners from these four and refines each one to the exact corner. If the four clicks do not outline the board, it refuses them and says why.
4. Repeat for every image of every camera, moving between images with the frame bar.

To always use the four-click method, tick **Disable automatic Checkerboard detection** in **View › Settings**, **Calibration**. If the refinement pulls your clicked corners to the wrong place, tick **Disable corner refinement during manual checkerboard placement**.

## Check and correct

Look closely at the corners in each image. Show them with **visualization**, **text**, **id** to see their numbering, or **error** to see their errors. The camera's info box (the info button in the view's title bar) shows the errors.

- **Double-click** a corner to leave it out (or use it again).
- **Ctrl+click** (Command+click on macOS) to place a corner where you click.
- Click **recompute calibration** after changes.

## Two or more cameras

Each camera numbers the board's corners from the corner you clicked. If two cameras number them differently, their calibrations do not fit together, and **optimize camera setup** and every 3D point are wrong. This happens if you clicked another corner in one camera, the board appears turned in one view, or a camera sees the board from behind.

XMALab 3 gives no sign of this. RustXMALab gives a warning after the calibration and at **optimize camera setup**. The warning names the camera and the images it numbered differently. It does not renumber anything for you. To fix it, find the board again in those images, clicking the same physical corner as in the other camera. If you had already optimised, undo that first.

The check can miss a problem when the cameras share few images, or when the board is tilted in only one direction (the Console says when it cannot tell). With three or more cameras it can name the wrong images. Clicking the same corner everywhere avoids the problem.

## Optimise

With ten or more image sets in every camera, click **optimize camera setup** and give it plenty of iterations. You can run it again until the error stops falling. The options are described in [Calibration with a Calibration Object](Calibration-with-a-Calibration-Object). Then check in **View › 3D world view** that the cameras stand as they do in your lab ([3D World View](3D-World-View)).

To model lens distortion, see [Undistortion of Light Cameras](Undistortion-of-Light-Cameras). Do this only after the board has been found in every image.

## Differences from XMALab 3

Several faults of XMALab 3 are corrected. RustXMALab either refuses these cases with a message or calibrates them correctly:

- four clicks with an inverted axis;
- four clicks that do not span the board;
- a detection that fails on an image that already had corners;
- "recompute" on a camera with only one image;
- an image that was reset and then calibrated again.

A checkerboard project made by XMALab 3 with an inverted axis is recognised when you open it, with a warning, even if your setting differs.
