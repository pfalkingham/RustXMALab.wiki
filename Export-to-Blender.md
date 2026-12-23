**File › Export › Blender scene** writes everything Blender needs to show your calibrated cameras, their X-ray images and, for a trial, the moving bones. XMALab 3 has no such export.

![The Export Blender scene dialog](images/dialog-blender-scene.png)

## What you get

A folder, named after the project and the trial, holding:

- `build_scene.py`: a script that builds the scene in Blender;
- `scene.json`: the cameras, frames, bodies and points of this export;
- `images/`: each camera's undistorted pictures;
- `meshes/`: the bone meshes, when you asked for them;
- `README.txt`: how to use the folder;
- the finished `.blend` file, when Blender made it.

A `.blend` file can only be written by Blender itself. If Blender is installed, RustXMALab runs it for you in the background; if not, you still get the folder and run the script yourself (below).

## The choices

**Cameras only** makes a scene of the cameras as they stood for one calibration image, chosen under **Calibration image**. With **Undistorted calibration image on each camera's plane** ticked, each camera shows that picture.

**Trial** makes a scene for one trial:

- **Undistorted trial images**, **from frame**, **to frame**: the pictures of those frames as an image sequence on each camera's plane. The scene's frame range and frame rate are the trial's.
- **Rigid bodies**: each rigid body as an object that moves with the body's transformation at every frame. At a frame where the body has no pose the object and its bone mesh are hidden; nothing is invented in between.
- **Filtered transformations and 3D points**: use the filtered data, as the other exports offer it. It is greyed out, with the reason, where the trial has no recording speed or cutoff frequency.
- **Bone meshes**: each body's mesh file attached to its body (this ticks **Rigid bodies**). A mesh that cannot be read is left out and the Console says why.
- **3D points**: each marker as a small object at its 3D position, hidden at frames where it has none.

Under **Blender**, the dialog says whether Blender was found on your computer. **Create the .blend file now** has RustXMALab run it; **Pack still images into the .blend** puts still pictures inside the file. Blender cannot pack an image sequence, so a trial's pictures always stay in the folder beside the `.blend`: keep the folder together when you move it.

Press **OK**, choose where the folder should go, and watch the **Progress** panel; **Cancel** there leaves nothing behind. A folder that already exists and is not empty is refused, never overwritten. Afterwards the Console (**View › Output**) says what was written and what was left out.

## If Blender was not found

Either open Blender, go to the **Scripting** tab, open `build_scene.py` from the folder and press **Run Script**, or copy the command the Console shows into a terminal. To have RustXMALab find Blender, put it on the `PATH` or set the environment variable `XMALAB_BLENDER` to Blender's program.

Running the script again in the same Blender file replaces what it made before.

## In Blender

Each camera is a Blender camera named `Camera1`, `Camera2`, …, with its picture on a plane in front of it (`Camera1_plane`). The camera has the lens and principal point of the X-ray camera, so looking through it (numpad 0) shows the X-ray image with the bones and points lying where they belong. The scene has one render size; each camera carries its own in its custom properties, and the script's `use_camera("Camera2")` sets the scene to that camera's.

The cameras are locked (location, rotation and scale), as the XROMM Blender tools lock them: the calibration fixes them. The locks stop the move, rotate and scale tools; a value typed into the camera's fields in the sidebar (N) still moves it, so leave those alone.

A plane can only be moved toward or away from its camera. Select it and press **G**, then **Z** twice (the plane's own axis, which points back at the camera), and move the mouse or type a distance: a positive number brings it nearer the camera, a negative one takes it further away. It stays on the camera's line of view whatever you do, stops just in front of the camera, and grows or shrinks so that it keeps filling the view. It cannot be rotated or stretched. Its custom property **SID** shows its distance from the camera.

Positions are in the units of your calibration object, unchanged. Rigid bodies and points are in the collections **Rigid bodies** and **Points**.

The cameras are placed exactly as the XROMM Blender tools place them from a MayaCam file, so a scene made here and one made with those tools agree.

## What has been checked, and what has not

In Blender 5.3, points projected through the exported cameras land within 0.001 pixel of where RustXMALab puts them, and bodies, meshes and 3D points sit where RustXMALab has them. The script is written for Blender 4.2 and later; versions older than 5.3 have not been tried, and neither have Windows and macOS.

The same export is in the command-line program: `xma export project.xma --out folder blender-scene --trial 1 --rigid-bodies --meshes --points --blend` (see [Command-Line Program xma](Command-Line-Program-xma)).
