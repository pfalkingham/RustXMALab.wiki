A rigid body groups the markers fixed in one bone, so that RustXMALab can compute the bone's position and orientation (its transformation) at every frame. This page covers making a rigid body and giving it reference coordinates; the settings of a body are on [Rigid Body Dialog](Rigid-Body-Dialog).

## What you need

- At least three markers in the bone, tracked in at least two cameras. For a bone with fewer, or with its markers nearly in a line, see [Virtual Points](Virtual-Points).
- Ideally, the markers' coordinates in the bone's own frame, measured from a CT scan (with the XROMM Maya tools, for example). These are the body's **reference** coordinates. Without them the body can take its reference from one tracked frame (below).

## Create a rigid body

All of this happens in the **Points** window in the **Marker tracking** workspace.

1. Select the bone's markers: click the first, then Shift-click or Ctrl-click (Command-click on macOS) the others.
2. Right-click one of them and choose **Create Rigid Body from selected**. A row **RB1** (then RB2, ...) appears at the top of the list with its markers under it. Markers that already belong to another body are left out.
3. To add more markers later, select them, right-click and choose **Add selected to Rigid Body**, then type the body's id exactly as the list shows it (for example `RB2`). You can also drag markers onto a body's row, or drag them out of a body onto empty space.
4. Right-click the body's row and choose **Change Description** to give it a name, such as the bone's.

**Set Number Rigid Bodies** at the bottom of the window adds empty bodies, or removes bodies from the end of the list after asking.

![The Points window with rigid bodies and their markers](images/panel-points.png)

## Give the body its reference coordinates

The small cube icon at the right of a body's row opens the [Rigid Body Dialog](Rigid-Body-Dialog). Its colour says where the body's reference coordinates came from:

- **red**: the body has no reference coordinates yet;
- **green**: the reference was taken from the markers' own CT coordinates (each marker has one, for example after **Import/Export › Import CSV** in the Points window);
- **blue**: the reference was set with **Set Body from File** or **Set Body from Frame**;
- an orange **+** on the cube: the reference was then optimised from the tracked data (see [Optimizing Rigid Bodies](Optimizing-Rigid-Bodies)).

The usual ways to set it, all in the dialog:

1. **Set Body from File**: pick a CSV of the markers' CT coordinates. The file has two lines: names, three per marker (`name_x,name_y,name_z`), then the coordinates in the same order, one value per name. The program matches the file's points to the body's markers by their shape. Use the **Correspondances** box of the dialog to check or change which marker goes with which point.
2. **Set Body from Frame**, when you have no CT coordinates: give a frame number at which every marker of the body has a 3D position; their positions at that frame become the reference.

As soon as the body has a reference, its transformations are computed for every frame where enough of its markers are tracked.

## Show the body in the camera views

- **Draw Rigid body** in the dialog shows or hides the body; the colour swatch beside it sets its colour.
- **Rigid body constellations** in the **Display Options** panel draws lines between the body's points in the camera views.
- A bone model can be drawn too: see [Mesh Models](Mesh-Models).

## Check the result

Open **View › Plot** and choose **Rigid Body transformation** or **Rigid Body Error** ([Plot Window](Plot-Window)). The error shows how well the reference constellation fits the tracked markers at each frame. The marker-to-marker distances in **View › Project Overview** should stay nearly constant within a body ([Precision Information](Precision-Information)).

Everything on this page can be undone with **Edit › Undo** (Ctrl+Z, Command+Z on macOS).

## In a trial linked to the Default trial

If the Points window shows **from default** ticked, the trial takes its markers and bodies from the Default trial: the body settings are greyed out there. Change them in the Default trial and press **Apply to trials**, or untick **from default** to edit this trial on its own.
