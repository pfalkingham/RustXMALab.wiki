Some markers cannot be tracked over part of a trial: hidden behind dense bone, out of a camera's view, or lost in an overlap. This page shows how to mark such frames untrackable, so that tracking leaves them alone, and how to fill short gaps by interpolation.

## Selecting frames in the Plot

Both tasks start from a range of frames selected in the Plot (**View › Plot**):

- hold **Ctrl** (Command on macOS) and drag across the plot; or
- hold **Shift** while you change the frame (with the arrow keys, Q and W, or by clicking in the plot).

The selected range shows as a yellow band. A Ctrl-click without dragging removes the selection.

## Marking frames untrackable

1. In the Plot, show the marker (**Marker :**) and, for the 2D positions or reprojection error plot, the camera (**Camera :**, or **All Cameras**).
2. Select the frames.
3. Press **Ctrl+U**.
4. A question names the marker, camera and frames ("Are you sure you want to delete your data and set it to untrackable for ..."). Press **OK**.

The marker's points in those frames and cameras are deleted and marked **Untrackable**. No tracking, ordinary or multi-camera, writes a point there, so a run that passes over those frames leaves them empty. With a rigid body's plot, Ctrl+U marks every marker of the body in every camera.

To undo it, use **Edit › Undo** (Ctrl+Z).

## Interpolating gaps

Interpolation fills frames where a marker has no point from the frames on either side. It happens in two steps: choose a method for the frames, then fill.

1. In the Plot, choose **2D positions** or **3D positions** as **Plot type :** (if another type is shown you are offered the switch), and make the marker active.
2. Select the frames of the gap (a range of at least two frames; otherwise "No Range Selected" asks you to select one).
3. Press **Ctrl+I**, or **Set Interpolation** in the **Interpolation** group of the Toolbox.
4. Under **Choose interpolation method**, pick **None**, **Repeat** (the last point repeated), **Linear** or **Cubic**.
5. Fill the gaps: **active** in the Interpolation group (or the key **I**) for the active marker, **all** (or **Shift+I**) for every marker of the trial.

Interpolated points get the status **Interpolated** (see [Marker Status](Marker-Status)); with **Display status** ticked, the Plot shows each frame's interpolation method in colour. Each fill replaces the interpolated points made before, so you can change a method and fill again.

By default each camera's 2D points are interpolated on their own. Tick **interpolate in 3D** in the trial's settings (the cog beside the **Trial** list) to interpolate the 3D position instead and project it into every camera.

Tracking does not write over interpolated points unless **Override interpolated points during tracking** is ticked in **View › Settings**, **Tracking**.

![The Interpolation group of the Toolbox](images/toolbox-tracking.png)

## Differences from XMALab 3

- Filling gaps with **active**, **all**, I or Shift+I keeps the untrackable marks. In XMALab 3 it erased every untrackable mark of the marker, so later tracking could enter those frames again.
- Marking untrackable and interpolating are undo steps.
- With no marker or rigid body to act on, Ctrl+U asks nothing and changes nothing.
