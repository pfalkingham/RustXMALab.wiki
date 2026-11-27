After tracking, some points will be off: the tracker took a neighbouring bead, or sat on the edge of a bead. The reprojection error finds them, and the Detailed View puts them right. This page describes that routine.

## What the reprojection error tells you

For each marker and frame, RustXMALab computes the marker's 3D position from the cameras and projects it back into each camera. The reprojection error is the distance, in pixels, between that projection and the tracked point. When the cameras agree it is small (generally under 1 pixel on good data); a jump in it marks a frame where a point is wrong in at least one camera.

## Finding the bad frames

1. Open **View › Plot**.
2. Set **Plot type :** to **Reprojection Error**, and choose the marker under **Marker :** (it follows the active marker). **Camera :** chooses one camera or **All Cameras**.
3. Type a value in **Error threshold :**, for example 1. A line shows it on the plot.
4. Go to frame 1 and press **4**. The frame jumps to the next frame above the threshold. **Ctrl+4** goes to the previous one.

![The reprojection error plot](images/plot-reprojection-error.png)

*One marker's reprojection error over the trial, with a threshold line.*

## Putting a point right

1. Open **View › Detailed View** if it is not open. It shows a close-up of the active marker in each camera.
2. From a bad frame, step back (**Q** or the left arrow) to the last frame where the point is still good, then forward again one frame at a time to see where it leaves the bead.
3. At the first bad frame, click the centre of the bead in the Detailed View of the camera that is wrong. The point goes exactly where you click, with no snapping, and is marked "Manual from detailwindow".
4. Press **2** to track the marker on from there, and check that it now stays on the bead.
5. Press **4** to go to the next frame above the threshold, and repeat.

![The Detailed View](images/detailed-view.png)

*The Detailed View: one enlarged picture per camera around the active marker, with its own Scale and Bias, the marker's cross and the epipolar line from the other camera.*

The Detailed View has its own scale and bias, for making a faint bead easier to see. A click in the main view also places the point, but snaps it by detection, which is what you want for a clean bead and not for a difficult one.

Every placement is one undo step: **Edit › Undo** (Ctrl+Z) takes back a wrong click.

## Removing bad points

To delete the points of a stretch of frames rather than correct them:

1. In the Plot, select the frames: hold **Ctrl** (Command on macOS) and drag across them, or hold **Shift** while you move the frame (with the keys or the frame bar). The selection is a yellow band.
2. Click the plot so it has the keyboard, and press **Delete** or **Backspace**. A question names the marker, the camera and the frames; **OK** deletes.

With the reprojection error plot and a threshold, **Shift+Delete** (or **Shift+Backspace**) deletes, after a question, every point of the plotted marker whose error is above the threshold, over the whole trial.

In the Points window, the right-click entry **Delete Data from selected points** removes the selected markers' points over a range of frames you type. If two markers have been swapped, **Change tracked data with data from another point** exchanges their points over a range of frames, in one camera or in all.

## Also useful

- With multi-camera tracking, check each marker where it reappears after a gap: that is where its rare wrong points come (see [Multi-Camera Tracking](Multi-Camera-Tracking)).
- **7** goes to the next frame where the active marker is set in some cameras but not all.
- Round beads can be refined to sub-pixel accuracy afterwards: see [Refinement of Marker Position](Refinement-of-Marker-Position).
- Marker status colours show at a glance which points were tracked, set by hand or interpolated: see [Marker Status](Marker-Status).
