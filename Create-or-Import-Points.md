Before anything can be tracked, the trial needs its markers: one point per radio-opaque bead, each placed at one frame. This page shows how to make them by clicking, and how to bring in names and coordinates from elsewhere.

## Placing markers by clicking

While the trial has no markers, the Toolbox says "You first have to add points by using CTRL + left Click in the image or by using the point widget" (COMMAND on macOS).

1. Go to a frame where the markers are easy to see in every camera.
2. Hold **Ctrl** (**Command** on macOS) and click a marker in one camera view. A new marker is made and placed there; the program's detection snaps the point to the centre of the dark bead. If the view says **Loading frame N**, wait for the picture: a click before it appears sets no point.
3. Repeat for each marker in the same camera. Each Ctrl-click places the next marker that has no point yet at this frame, or makes a new one.
4. In the other camera, select each marker in turn (click its row in the **Points** window, or use the **▲** and **▼** keys) and click the same bead there. A plain click moves the active marker to the click and snaps it. Its epipolar line, drawn in the other view, shows where the bead must lie.

![Two camera views with markers and their numbers](images/camera-tracking.png)

Each placement is one undo step: **Edit › Undo** (Ctrl+Z) takes back the last one, and you can undo further back than that. A **Shift**-click on a point in a view makes the nearest marker (within 20 pixels) the active one.

To place a point exactly where you click, with no snapping, click in the **Detailed View** instead of the main view: the point gets the status "Manual from detailwindow" (see [Marker Status](Marker-Status)). This is the way for beads that are faint, partly covered, or not round.

## The Points window

The **Points** window, always shown in the Marker tracking workspace, lists the markers (and rigid bodies) of the active trial.

![The Points window](images/panel-points.png)

- Click a row to make that marker active; **Ctrl**-click or **Shift**-click to select several (the selection is what the **selected** tracking buttons follow). **Ctrl+A** selects all.
- Right-click a marker and choose **Change Description** to give it a name.
- **Set Number Markers** asks "Set Number of Markers to" and adds empty markers, or removes the last ones after a question. This is a quick way to make, say, twelve markers and then place each by selecting its row and clicking.
- The cog at the end of a marker's row opens its settings (see [Marker Settings](Marker-Settings)).
- Other entries of the right-click menu: **Delete Data from selected points** (over a range of frames), **Delete selected points**, **Change Detectionmethod of selected Points**, **Refine center of selected Points by polynomial fit** (see [Refinement of Marker Position](Refinement-of-Marker-Position)), **Change tracked data with data from another point** (to swap two markers that tracking mixed up), **Save the 3D data of selected points**, and the rigid-body entries (see [Rigid Bodies](Rigid-Bodies)).

## Importing markers

**Import/Export** in the Points window opens **Import/Export  Markers and Rigid Bodies**. Choose one of:

![The Import/Export Markers and Rigid Bodies dialog](images/dialog-import-points.png)

- **Import CSV**: markers with names and CT coordinates (their reference positions for rigid bodies). Choose the file with **...**. The file has two lines: the first holds three column names per marker (`name_x,name_y,name_z`), the second the coordinates in the same order. If the trial already has markers you are asked whether to **Update markers** (marker 1 of the file updates marker 1, and so on) or **Add as new markers**; **Cancel** imports nothing. Every coordinate must be a number, each marker's x, y and z stand side by side, and the file can have no other columns. Only the first two lines are read.
- **Import from xma**: the markers and rigid bodies of a trial in another `.xma` project (you choose the trial after choosing the file). Marker 1 takes the name and settings of the imported marker 1, and so on. Nothing is deleted: your markers keep their 2D points under their new names.
- **Copy From trial** (shown when the dataset has more than one trial): the same from another trial of this dataset. The question says exactly which markers and rigid bodies will be renamed or removed.
- **Rename**: renames markers from a CSV file. Each line gives a marker number (counting from 1) first and the new name last. A header line is skipped; any other line that does not start with a marker number stops the import, and nothing is renamed.

Press **OK**. The whole import is one undo step.

2D points tracked elsewhere (for example in another program) come in through **File › Import › 2D Points**, which asks how the coordinates are written (header row, distorted or undistorted, counted from 0 or 1, y axis up or down) and whether to import them as set by hand or as tracked. The file has x and y for each camera, marker by marker, separated by commas, with a decimal point and no frame column. An empty cell, `NaN`, `NA` or `#N/A` means the point is missing. A file with other text among its numbers, or with columns left over, is refused with a message naming the line, and nothing is imported. With a header row, names of the form `name_cam1_X` are checked against the project's cameras.

## Tips

- Small spherical beads give the best results with the default detection.
- Place every marker in every camera at the starting frame before tracking several markers together.
- For a marker that moves fast, set its point at two neighbouring frames before multi-camera tracking: the run then knows its speed (see [Multi-Camera Tracking](Multi-Camera-Tracking)).

Next: [Tracking Points](Tracking-Points).
