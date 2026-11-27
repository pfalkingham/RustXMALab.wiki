Every point of every marker carries a status: how it got there (tracked, set by hand, interpolated, and so on). The status decides what tracking may overwrite, and can be shown in colour so you see at a glance which parts of a trial still need work.

## The statuses

From most to least trusted:

| Status (as named in the colour dialog) | How a point gets it |
|---|---|
| **Manual and Optimized**, **Manual from detailwindow** | Placed by a click in the Detailed View (no snapping); "Optimized" after refinement |
| **Set and Optimized**, **Set from mainwindow** | Placed by a click in a camera view (snapped by detection); "Optimized" after refinement |
| **Tracked and Optimized**, **Tracked** | Written by tracking; "Optimized" after refinement |
| **Interpolated** | Filled in by interpolation (see [Untrackable Markers and Interpolation](Untrackable-Markers-and-Interpolation)) |
| **Predicted (held during an overlap)** | Written by XMALab 3's merge-aware tracking, which RustXMALab does not have; such points can come from projects made with XMALab 3 |
| **Undefined** | No point |
| **Untrackable** | Marked untrackable: no point, and tracking does not enter |

"Optimized" means the point was refined with **Refine center of selected Points by polynomial fit** (see [Refinement of Marker Position](Refinement-of-Marker-Position)).

Points placed by hand rank above tracked points: tracking never moves a point you set or placed manually. It writes over tracked points only (and over refined tracked points or interpolated points if you tick **Retrack tracked and optimized points** or **Override interpolated points during tracking** in **View › Settings**, **Tracking**).

## Seeing the status

- **In the Points window**: tick **Show marker status**. Each marker's row gets a small coloured box per camera, showing the status at the current frame.

![The Points window with marker status shown](images/panel-points-status.png)

- **In the Plot**: tick **Display status** (for the 2D positions, 3D positions and reprojection error plots). A row of colours under the curves shows each camera's status over the whole trial, with the interpolation method of each frame.

![The 2D positions plot with the status rows](images/plot-status.png)

- **In the camera views**: **View › Settings**, **Tracking**, "Show Marker ids in the status color of the marker" and "Show Marker Cross in the status color of the marker" colour the ids and crosses by status.

## Changing the colours

**View › Settings**, **Tracking**, **Set marker status colors** opens the colour dialog. Click a colour swatch to change it: a colour picker opens, with a colour field, a hue bar and an `#rrggbb` field; **OK** applies, **Cancel** changes nothing. The second group, **Interpolation method**, sets the colours of the interpolation rows in the Plot (None, Repeat, Linear, Cubic).

![The marker status colours](images/dialog-status-colors.png)

The colours are kept on your computer, not in the project.
