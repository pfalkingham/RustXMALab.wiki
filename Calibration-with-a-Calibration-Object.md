Calibration tells RustXMALab where each camera stands and how it projects the scene. It needs this to turn 2D points in two or more cameras into 3D points. The usual method for X-ray cameras is a calibration cube: a block (acrylic or Lego) with small metal beads at known positions. Four of those beads are marked with lead shapes so you can tell them apart. This page explains how to calibrate with such a cube.

Calibrate again whenever a camera moves, or its focus or aperture changes. Undistort the X-ray cameras first ([Undistortion of X-ray Images](Undistortion-of-X-ray-Images)). Until then, the Calibration page only says "You first have to perform an undistortion!".

## Images and files

- Film the cube in at least three positions, turning it between each. Each position gives one set of images, one per camera, taken at the same moment.
- The bead positions should be known to about 0.1 mm. They are given in the frame specification file, and the reference points file names the four marked beads (see [Building a Calibration Object](Building-a-Calibration-Object)). Your 3D results use the same unit as the frame specification.

## Calibrate each camera

Switch to the **Calibration** workspace with the **Workspace** list in the top bar.

![The Calibration workspace](images/workspace-calibration.png)

1. Select a camera view. The Toolbox shows **Select the references** and the **references** group, with four rows, one for each marked bead (its number and name from the reference file).
2. Click the four marked beads in the image, in the order of the rows. After each click, the row's position is filled in and the next row is selected. To redo one, select its row and click again.
3. After the fourth click, the calibration runs by itself: RustXMALab finds the cube's orientation, locates all the other beads and calibrates the camera. (If you untick **Automatically run calibration after selection of last reference point** in **View › Settings**, **Calibration**, click **compute calibration** yourself.)
4. Do the same in every camera, then move to the next image set with the frame bar under the views. Once two cameras are calibrated in one image set, the cube's position in the other images is carried over between cameras where possible. Check every image anyway.

If a bead number in the reference file is wrong for this cube, click the button showing that row's number and name, and enter the right bead number. Hold **Alt** while clicking to have the click snap to the bead, using the method chosen under **Use Detection Method when Alt key is held** in **View › Settings**, **Calibration**.

![Cube beads after calibration](images/camera-calibration.png)

*Projected cube points: green are used, red are left out as outliers, blue were not detected.*

## Check and improve

Open each camera's info box with the info button in the view's title bar. **Calibration Info** shows the focal length, the image centre, the rotation and translation, and the error in pixels for the current image and over all images (distorted and undistorted), plus **Frames calibrated** and **Inlier**. An error under 1 to 2 pixels is usually good enough.

The Toolbox page (it now reads **Modify calibration**):

- **visualization**: **points** chooses what is drawn (detected, or projected, cube points), **image** shows the distorted or the undistorted image, and **text** labels the beads with their **id**, their **error** (also colour coded) or their names.
- **mouseclick mode**:
  - **Double-click** a bead to switch it between used and outlier.
  - **Ctrl+click** (Command+click on macOS) near a projected bead to place that bead at the click. Use this for a bead that was missed or found in the wrong place.
- **recompute calibration** applies your changes. If you leave the workspace or save with changes waiting, you are asked whether to recompute.
- **Reset Frame** clears this camera's calibration in the current image, **Reset Camera** clears the whole camera, and **Delete Frame** removes the image set from every camera. Each asks first. Like everything else, each can be undone (**Edit › Undo**).
- **frame list** shows the image sets that are calibrated, with a mark per camera. Click one to go to it.

![The Calibration page of the Toolbox](images/toolbox-calibration.png)

If beads are not found, the thresholds **Distance threshold during automatic point identification** and **Reprojection error threshold for a considering point as outlier** in **View › Settings**, **Calibration** control how far a bead may be from where it is expected (in pixels). These settings are saved with the project.

## Optimise the camera setup

With more than one image set, click **optimize camera setup** (under **advanced**). This refines all cameras and all cube positions together, so every image set contributes to every camera.

- Normally it asks only for the **Iterations** (default 10000).
- With **show advanced options** ticked in Settings, the **Optimization of camera setup** dialog opens instead. There you choose the method (**Without Modeldistortion - norm**, the default; **Without Modeldistortion - x and y seperate**; **With Modeldistortion - norm**, which also refines a lens model), the **Number of iterations** (default 1000) and the **Scale factor for initial λ** (default 0.01).

![The Optimization of camera setup dialog](images/dialog-optimization.png)

When every camera is optimised, **is optimized** is ticked. Untick it to remove the optimisation. Trials are recomputed with the new calibration straight away; XMALab 3 kept the old 3D points until something else made it recompute. Every camera must be calibrated first: RustXMALab says so if one is not. It also warns when a camera matrix has skew, which the optimisation ignores.

Finally, open **View › 3D world view** and check that the cameras stand as they do in your lab ([3D World View](3D-World-View)).

## Differences from XMALab 3

- The same images and clicks always give the same calibration. In XMALab 3 the result could depend on what was calibrated earlier in the session.
- A calibration whose last step fails is reported as failed, not kept as a calibrated camera.
- **Fix principal at image center during calibration** (Settings, **Calibration**) fixes the principal point at the true centre of the image. XMALab 3's is one pixel off.
- A calibration image whose size differs from the camera's other images is reported.
- On ordinary data the calibration is otherwise the same as XMALab 3's.

The command-line program can also calibrate a dataset from a script, without the window: see [Command-Line Program xma](Command-Line-Program-xma).

Calibrating by clicking every bead yourself is described in [Manual Calibration](Manual-Calibration).
