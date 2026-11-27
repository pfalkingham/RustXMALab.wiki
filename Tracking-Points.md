Once a marker has a point at one frame, RustXMALab can follow it through the following (or earlier) frames. This page covers the ordinary tracking buttons and keys of the Marker tracking workspace; tracking with all cameras together has its own page, [Multi-Camera Tracking](Multi-Camera-Tracking).

## The Toolbox page

In the **Marker tracking** workspace the Toolbox shows three groups of the same four buttons:

- **single**: the active marker only (the one whose row is highlighted in the Points window). Available when that marker has a point at the current frame.
- **selected**: every marker selected in the Points window.
- **all**: every marker of the trial.

In each group the top row tracks one frame back or one frame on; the bottom row runs on, backward or forward, until the start or end of the trial or until you stop it. A running button stays pressed.

![The Marker tracking page of the Toolbox](images/toolbox-tracking.png)

*The single, selected and all groups, then the Interpolation group and "Enable multi-camera tracking".*

The default detection is for small, dark, spherical X-ray beads. For other markers, change the marker's detection method first (see [Marker Settings](Marker-Settings)).

## Tracking one marker

1. Click the marker in the Points window, or Shift-click it in a camera view, to make it active.
2. Make sure it has a point in every camera at this frame. Its epipolar line in the other view (**Epipolar line** in the **Display Options** window) shows where it must lie; if it has no point there yet, click the bead in that view.
3. Press the one-frame forward button under **single** (or the key **2**) to check that it follows the bead, then the run-forward button (or **Alt+2**) to carry on.
4. To stop, press the running button again, press **Escape**, or press the Stop button of the frame bar.

The keys: **1** and **2** track the active marker one frame back or forward; **Alt+1** and **Alt+2** run on. With **Ctrl** (Command on macOS) added, the same keys act on the selected markers. "all" has no key.

![The Help window lists every key](images/window-help.png)

A marker that has a point in one camera only is still tracked in that camera, but gets no 3D position.

## Tracking several markers

1. At one frame, place every marker you want to track in every camera.
2. Select them in the Points window (Ctrl-click or Shift-click the rows, or **Ctrl+A** for all).
3. Use the buttons under **selected**, or those under **all** for every marker.

When a marker fails at a frame during a run of selected or all markers, its point there is removed and the others go on. A run of a single marker stops where the marker fails.

## When tracking stops or goes wrong

A point is refused when its reprojection error (how far apart the two cameras' views of it are, in pixels) is larger than **Maximum reprojection error before point is marked lost** (**View › Settings**, **Tracking**; 5 pixels unless changed). This setting is stored with the project. This happens where markers overlap, where a bead passes over dense tissue or a dark region, or where it is faint. Then:

- change the marker's detection method or its threshold (see [Marker Settings](Marker-Settings)); or
- place the point by hand at that frame, in the main view (with snapping) or in the **Detailed View** (exactly where you click), and track on from there.

Look over the result with the Plot's reprojection error (see [Correcting Tracking Errors](Correcting-Tracking-Errors)).

## Moving through the trial

- **Q** and **W**, or the left and right arrow keys, go one frame back or forward without tracking.
- **5** and **6** jump several frames back or forward (10 to start with; **Ctrl+5** and **Ctrl+6** ask for the number, which is also set by "Number of frames to advance when '5' or '6' is clicked" in **View › Settings**, **General**).
- **3** goes to the last frame of the active marker's tracked stretch, **Ctrl+3** to its first frame.
- **7** goes to the next frame where the active marker is set in some cameras but not all; **Ctrl+7** to the previous one.
- **C** centres the camera views on the active marker. The mouse wheel zooms, dragging with the right button pans.

All keys are in [Keyboard Shortcuts](Keyboard-Shortcuts) and in **View › Help**.

## Where RustXMALab differs from XMALab 3

- **The whole run is one undo step.** **Edit › Undo** (Ctrl+Z) takes back everything a run wrote; **Edit › Redo** (Ctrl+Shift+Z or Ctrl+Y) puts it back.
- **Points you placed by hand are never moved by tracking.** As in XMALab, tracking writes only over points that were tracked (and, if you tick the settings **Retrack tracked and optimized points** or **Override interpolated points during tracking**, over those too).
- **A step changes only the points it tracked.** XMALab 3, when tracking selected or all markers, detects again, and so moves, points tracked earlier, including those of markers you did not select. On the reference data the difference was mostly under a pixel.
- **While a run goes on**, clicks in the views place nothing, the other tracking buttons and keys do nothing, and other changes to the project are refused (XMALab acts on them between the steps of a run). Only the running button, Escape and Stop act. Closing or opening a project during a run ends the run first.
- **Images deeper than 8 bits** (16-bit TIFF or PNG, `.cine`) are detected and tracked at their full depth; XMALab reduces them to 8 bits first. The effect on real data has not been measured yet.
- XMALab 3's **Enable merge-aware tracking** is not in RustXMALab. **Enable multi-camera tracking**, in the same place, replaces it: see [Multi-Camera Tracking](Multi-Camera-Tracking).
