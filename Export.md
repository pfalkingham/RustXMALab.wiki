**File › Export** writes the results of a trial to files for animation and analysis: rigid-body transformations and 3D points for Maya or Blender, 2D points, camera files, undistorted images, and quality reports. This page lists every entry. Exports work on the trial shown, and most entries are available only in the **Marker tracking** workspace with a trial open.

Each export writes a line in the **Console** (hidden at first: **View › Output** shows it) naming what it wrote, and a file that cannot be written is reported (XMALab 3 says nothing). Long exports (images) run with progress in the **Progress** panel and can be stopped. If files in the folder would be replaced, RustXMALab says how many and asks first. Names that cannot be used in a file name (with `/`, `\`, `:` and the like) have those characters replaced by `_`. In CSV files a name holding a comma or a quote is written in quotes, as spreadsheets and R expect.

## For animation in Maya or Blender

The usual set for the XROMM tools for Maya or Blender is the rigid-body transformations, the MayaCams and the undistorted trial images.

- **RigidBodyTransformations**: each body's transformation at every frame, as the 16 numbers of a 4×4 matrix per body and frame (column by column; it maps the body's CT frame to the world). An options dialog comes first: **single files** (one per body) or **combined file**, **no header row** or **header Row**, **unfiltered** or **filtered**, and **no leading colums** or **Frame Number (allows saving of subsequence)**. With the frame number you are asked for a range of frames. Filtered export needs the recording speed and the cutoff to be set ([Filtering](Filtering)); the file names then end in the cutoff, for example `RigidBody001_femur_transformationFiltered_25Hz.csv`. Frames without a transformation are written as `NaN`.
- **MayaCams 2.0**: one text file per camera (`<calibration image>_MayaCam1.txt` and so on) with the image size, camera matrix, rotation and translation, and the lens distortion coefficients when the camera uses a lens model. You are asked whether to write them for every calibration image or only for the trial's reference calibration. Needs calibrated cameras.
- **Undistorted Trial images**: asks for a range of frames, the format (**jpg**, **tif** or **avi**) and **unfiltered** or **filtered** (filtered means through the image filter of **Display Options › filter images**, not the motion filter; with **filtered** chosen a check box appears, **follow the Display Options strength**: unticked, the full filter is used whatever the **Strength** slider is set to; ticked, the filter is applied as strongly as the slider is set, so the images match what the views show), then a folder. Each camera gets a folder `<video name>UND` holding its frames undistorted with the undistortion grid (and the lens model, if any), named like `<video name>_UND.0001.jpg`. A camera without undistortion gets its frames as they are. With **tif** and **unfiltered**, sources deeper than 8 bits are written at their own depth; jpg, avi and filtered images are 8-bit.

## Points

- **3D Points**: the markers' 3D positions. An options dialog first (**single files** or **combined file**, header row or not, frame number column or not); then **Do you want to filter 3D Points?**; **Yes** asks **Enter cutoff frequency (Hz)**, offering the trial's cutoff ([Filtering](Filtering)). With the frame number column you are asked for a range of frames. Single files are named like `Marker001_tip_points3d.csv`.
- **2D Points**: each marker's position in each camera's image. The options dialog chooses single or combined files, a header row, **distorted coordinates** or **undistorted coordinates**, **start coordinates at 0** or **start coordinates at 1 (Matlab)**, **y axis down** or **y axis up (Matlab)**, and **no leading colums** or **cam offset columns(Matlab xromm tools)**. These are the files to take to other analysis software (see also [Export for Other Programs](Export-for-Other-Programs)).

The **Points** window has the same 3D Points and RigidBodyTransformations exports for selected markers or bodies only: right-click and choose **Save the 3D data of selected points** or **Save the transformation of selected rigid bodies**.

## Events

- **Events**: asks for a folder and writes one file per event, `<event name>.csv`, with one line per frame: 1 where the event is marked, 0 elsewhere ([Events](Events)). Two events with the same name, or an event with no name, each get their own file (XMALab 3 writes one over the other).

## Quality reports

- **Marker to Marker Distances (range)** and **Precision Info**: see [Precision Information](Precision-Information).
- **Reprojection Errors**: asks for a folder and writes one file per marker, `Marker001_<description>_reprojectionError.csv`, with one line per frame and one column per camera (`NaN` where there is no error).

The **Export** button of the [Plot Window](Plot-Window) writes whatever is plotted.

## For other programs

- **All Trials for External**: appears in the menu once **Show File › Export › All Trials for External** is ticked in **View › Settings**, **General**. See [Export for Other Programs](Export-for-Other-Programs).

## Not in RustXMALab yet

- **XRayProject Matlab Format** is in the menu but greyed out: it is not available in RustXMALab yet.
- **XROMM-VR**, **DLT** and **MayaCam version 1** exports are not in RustXMALab yet (XMALab 3 hides XROMM-VR and has no menu entry for the other two either).

## Blender

**File › Export › Blender scene** makes a whole Blender scene of the cameras, their images and, for a trial, the moving bones: see [Export to Blender](Export-to-Blender).
