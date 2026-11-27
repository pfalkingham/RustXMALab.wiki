The markers of one rigid body are fixed in the bone, so the distances between them should not change during a trial. How much they do change is a direct measure of the precision of your tracking and calibration. RustXMALab reports it in three places.

## Project Overview

**View › Project Overview** opens a window listing the dataset: the calibration (cameras, calibration images and their point counts, the calibration object) and every trial. For each trial it shows:

- the first and last tracked frame, the **trial filter freq.** and the **frame rate**;
- the trial's **mean reprojection error** and **intermarker dist. mean s.d.** (the marker-to-marker standard deviation, pooled over all bodies);
- the trial's video files (**Movies**);
- for each rigid body: the first and last tracked frame, the number of tracked frames, its **intermarker dist. mean s.d.**, and **rigid body error 3D unfilt.** and **rigid body error 3D filt.**;
- for each marker: the first and last tracked frame and the number tracked per camera, and its **mean reprojection error**.

The window stays open beside the main window; press **Update** after you change something to refresh it. The calibration error figures under each camera ("Camera error", "Camera file error") are left empty in RustXMALab for now.

![The Project Overview window](images/window-project-overview.png)

## Exports

Both are in **File › Export**, in the **Marker tracking** workspace. Each asks for a range of frames (**Select Range**, the trial's start and end frames at first) and a file name.

- **Precision Info**: one table of the rigid bodies (number of tracked frames, marker-to-marker standard deviation, 3D error unfiltered and filtered) and one of the markers (number of tracked frames, mean reprojection error and its standard deviation).
- **Marker to Marker Distances (range)**: the mean and the standard deviation of the distance between every pair of markers, first for all markers, then for the markers of each rigid body.

A saved project also carries these two reports for each trial, over all its frames (`PrecisionInfo_<trial>.txt` and `MarkerDistances_<trial>.txt` inside the project file).

## Differs from XMALab 3

The marker-to-marker standard deviation is 0.3 % to 0.6 % higher than XMALab 3 gives for the same data. XMALab divides by the wrong count when it pools the pairs; RustXMALab uses the standard pooled standard deviation. In the Project Overview a rigid body's first and last tracked frame and its number of tracked frames count the frames where the body really has a transformation; XMALab 3 shows the first frame, the last frame and every frame whatever was tracked.

## Looking for the cause

When a body's standard deviation or error is high, find the frames in **View › Plot**: **Marker to Marker distance** for a pair of the body's markers, or **Rigid Body Error** for the body ([Plot Window](Plot-Window)). A single marker that jumps shows as a spike in its distances to all the others. Correct it ([Correcting Tracking Errors](Correcting-Tracking-Errors)) and check again.
