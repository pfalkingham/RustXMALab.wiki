If another program has already calibrated your cameras (for example a wand calibration), you can enter each camera's calibration in RustXMALab instead of calibrating with a cube or a checkerboard. RustXMALab uses the OpenCV pinhole camera model. For each camera you need the image size, the camera matrix, the rotation and translation from world to camera, and, if you have them, the lens distortion coefficients.

## Steps

1. Click **New dataset with external calibration** on the start window, or choose **File › New dataset (external calibration)**. If the open dataset has unsaved changes, you are asked whether to save them first.
2. Under **Set number of Cameras**, enter the number of cameras (1 to 20; the default is 2) and click OK. The dataset opens in the **Calibration** workspace. Each camera view shows a form in place of an image.
3. Fill in each camera's form:
   - **Camera Resolution (width,height)**: the image size in pixels.
   - **Camera Matrix**: the 3 × 3 intrinsic matrix, with the focal lengths **fx** and **fy** and the principal point **px**, **py**.
   - **Rotation Matrix (world to camera)**: 3 × 3.
   - **Translation Vector (world to camera)**: three values, in the unit you want your 3D results in.
   - **model undistortion**: tick this to show the lens coefficients **k1,k2,p1,p2** and **k3,k4,k5,k6** (OpenCV's order).
4. Click **APPLY CHANGES** in each camera's form. Nothing you type is used until you click it, and each Apply is one undo step.
5. Add trials as usual ([Create a Trial](Create-a-Trial)) and save the dataset.

<!-- PICTURE WANTED: the Calibration workspace of a dataset with external calibration, showing one camera's form (resolution, camera matrix, rotation, translation, "model undistortion", "Load MayaCam 2.0", "APPLY CHANGES") -->

## From MayaCam 2.0 files

Instead of typing the values, click **Load MayaCam 2.0** and choose the camera's MayaCam 2.0 text file (as written by **File › Export › MayaCams 2.0** in XMALab or RustXMALab). This fills in the boxes but does not apply them, so you still need to click **APPLY CHANGES**. All eight lens coefficients are read. XMALab 3 reads only the first.

## Good to know

- These cameras have no undistortion grid. Any lens distortion comes from the coefficients you enter.
- Below the boxes, the form shows the links XMALab gave: Matlab scripts that convert projection matrices (for example from Easywand) and OpenCV's calibration documentation.
- When you apply a calibration, trials that already hold points are recomputed with it. XMALab 3 keeps their old 3D points until something else makes it recompute them.
- **View › 3D world view** shows where the cameras stand, which is a quick check for a wrong sign or a transposed matrix (see [3D World View](3D-World-View)).
