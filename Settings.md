This page goes through the Settings dialog page by page, says where settings are kept, and explains which settings travel with a project. Open the dialog with **View › Settings**.

The dialog has three pages, chosen with the buttons **General**, **Calibration** and **Tracking** on the left. A change takes effect as soon as you make it. **Reset to Default** is not available (it does nothing in XMALab 3 either).

## Settings that change results belong to the project

Some settings change the numbers a project produces: the triangulation method, the rigid-body options, the error thresholds, the detection threshold for new markers and a few calibration settings. In XMALab 3 these are kept on each computer, so the same project could give different results on two computers. In RustXMALab:

- **A project stores these settings** and is saved with them. Changing one while a project is open changes that project: it is recomputed as far as needed, and the change is one undo step (**Edit › Undo** takes it back).
- **Your choice is also remembered as this computer's default.** A project that stores none of these settings (one saved by XMALab 3, or a new one) takes this computer's defaults when it is opened.
- **With no project open**, the dialog shows and changes only this computer's defaults.
- XMALab 3 ignores the stored settings when it opens a project saved here.

Below, these settings are marked *(project)*. All others are kept on this computer only.

## General

![The General page of the Settings dialog](images/dialog-settings.png)

- **Automatically update data when changes are pending without asking**.
- **Confirmation required to quit RustXMALab**: ask before the program closes.
- **Use custom workspace to save data imported from XMA Portal**, with **Workspace path** and its **...** button: where trials downloaded from the XMA Portal are unpacked (see [Data from the XMA Portal](Data-from-the-XMA-Portal)).
- **Number of frames to advance when '5' or '6' is clicked** (10 at first).
- **Show File › Export › All Trials for External**: shows that menu item (see [Export for Other Programs](Export-for-Other-Programs)), at once. XMALab calls this box "Enable Option ' Export all for external (requires restart of XMALab)" and needs a restart.
- **Disable searching and relinking for images when they are not found at startup**: see [Troubleshooting](Troubleshooting).
- **Update trials when saving if they require recomputation**.
- **Autosave a recovery copy of a changed dataset every** *N* **minutes (0: off)**: new in RustXMALab, 5 minutes at first. See [Troubleshooting](Troubleshooting).
- **Keep up to** *N* **GB of video frames in memory** (1 to 256): new in RustXMALab, 4 GB at first. Frames you have seen are kept in memory (not on disk), so going back to them is immediate; beyond this amount the longest unseen are dropped. Memory is used only as frames are visited. Lower it on a computer with 8 GB of memory or less; raise it for long or high-resolution trials if your computer has the memory. A larger value takes effect at once, a smaller one when you close Settings. If a trial's images need more than this, the Console (View › Output) says so and gives the amount; the frames that do not fit are read from disk when they are shown.
- **Read the trial's frames (start to end frame) into memory in the background** (on at first): new in RustXMALab. While you look at a trial, its frames from the start frame to the end frame are read into that memory, beginning at the frame shown, so scrubbing is smooth from the first pass. Anything you ask for comes first. It stops when the memory above is full, without dropping frames you have seen, and pauses while tracking or another job runs. Choosing another trial lets go of the previous trial's frames to make room. Switch it off if reading the frames slows your computer, for example from a network drive.

## Calibration

![The Calibration page of the Settings dialog](images/dialog-settings-calibration.png)

- **Automatically run calibration after selection of last reference point**: calibrate as soon as the fourth reference point is clicked.
- **Use Detection Method when Alt key is held:** the detection used when you hold Alt while clicking a calibration point: none, default Xray marker, dark Blobs, white marker, corner detection or white Blobs *(project)*. Each item's tooltip describes that method.
- **Distance threshold during automatic point identification** *(project)*.
- **Reprojection error threshold for a considering point as outlier** *(project)*.
- **do not show warnings during calibration**.
- **show advanced options**: shows **use camera distortion model** in the Calibration Toolbox (for light cameras; see [Undistortion of Light Cameras](Undistortion-of-Light-Cameras)) and the options of **optimize camera setup**.
- **Disable automatic Checkerboard detection** *(project)*.
- **Disable corner refinement during manual checkerboard placement** *(project)*.
- **Invert an axis during checkerboard calibration so that z is up**: **none**, **x** or **y** *(project)*.
- **Fix principal at image center during calibration** *(project)*.

See [Calibration with a Checkerboard](Calibration-with-a-Checkerboard) and [Manual Calibration](Manual-Calibration) for when to use these.

## Tracking

![The Tracking page of the Settings dialog](images/dialog-settings-tracking.png)

Drawing and the Detailed View:

- **Always center detail window**.
- **Show an advanced crosshair in the detail window**.
- **Draw projected 2d positions for all points**.
- **Show the epipolar line in the detail view**.
- **Show the 3d reconstructed point in the detail window**.
- **Precision for the drawing of an epipolar line**.
- **Show Marker ids in the status color of the marker** and **Show Marker Cross in the status color of the marker**.
- **Show marker id's in detail window**.
- **Set marker status colors**: opens the dialog that sets the colour of each marker status (see [Marker Status](Marker-Status)).

Computation, all *(project)*:

- **Triangulation method**: how a 3D point is computed from the 2D points of the cameras.
- **Maximum reprojection error before point is marked lost**.
- **Retrack tracked and optimized points**.
- **Override interpolated points during tracking**.
- **Optimze Rigid Body transformations based on the detected 2d positions** (the label's spelling is XMALab's).
- **Disable computation of rigid bodies with less than 3 2d correspondences**.
- **Filter3D points instead of transformations. This will disable all advanced features for computation and optimizations of transformations**.
- **Default detection threshold for new markers**.

The settings of multi-camera tracking are not here: its check boxes are in the Marker tracking Toolbox (see [Multi-Camera Tracking](Multi-Camera-Tracking)).

## Where settings are kept

Settings are kept in a file named `settings.json` in a folder called `RustXMALab`:

| System | Folder |
|---|---|
| Linux | `~/.config/RustXMALab/` (or under `$XDG_CONFIG_HOME` if that is set) |
| macOS | `~/Library/Application Support/RustXMALab/` |
| Windows | `%APPDATA%\RustXMALab\` |

If the environment variable `XMALAB_RS_CONFIG_DIR` is set, that folder is used instead. The same folder holds the panel layout, the recent files and, after a crash, `crash.log`. XMALab's own settings are never read or changed, so the two programs can be used side by side.

The theme (**View › Theme**) and the panel layout are kept there too. To start again from the defaults, close RustXMALab and move `settings.json` somewhere else.
