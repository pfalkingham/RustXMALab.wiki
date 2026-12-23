Images from an X-ray image intensifier are distorted: straight lines appear curved, with an S-shaped twist and a pincushion bulge toward the edges. RustXMALab measures this distortion from an image of a regular grid of holes, one for each X-ray camera. It then corrects every point it computes. You still track on the original, distorted images.

## The grid

- Use a flat sheet of precision-perforated metal and place it flat against the image intensifier. XMALab's manual suggested McMaster-Carr part 9255T641. For a non-magnetic grid it suggested stainless steel such as 9358T45, or 9358T11 if you need finer spacing.
- Record grid images before and after each data collection session. This way you have a record if a camera or intensifier moves in between.
- Choose the grid images when you create the dataset (see [Create a Dataset](Create-a-Dataset)).

## Compute the undistortion

A new dataset with X-ray cameras opens in the **Undistortion** workspace, which shows each camera's grid image. You can switch workspaces with the **Workspace** list in the top bar.

![The Undistortion workspace](images/workspace-undistortion.png)

1. In the Toolbox, click **compute undistortion**. RustXMALab finds the holes in every grid and fits the correction. The Progress panel shows "Detect Points".
2. When it finishes, the Toolbox shows **Modify Undistortion**. The views switch to the undistorted image with the grid points drawn on it: green points are used (inliers) and red points are left out (outliers).
3. Open the camera's info box with the info button in the view's title bar. **Undistortion Info** shows **Nb Points** (inliers of all holes found) and **Error** (mean +/- standard deviation, in pixels).
4. Look at the undistorted image: the rows of holes should be straight and evenly spaced.

![A grid image with its detected points](images/camera-undistortion.png)

*Green points are used for the fit and red points are left out.*

![The Undistortion page of the Toolbox](images/toolbox-undistortion.png)

## If the result is poor

- **The centre was found in the wrong place.** Under **mouseclick mode**, choose **set center**. Confirm the warning (setting a new centre resets all inliers), show the **distorted** image under **visualization**, **image**, and click the centre of the grid. Then click **recompute undistortion**.
- **Holes cut off at the edge of the image.** Partial holes near the round edge of the intensifier give wrong positions. Click **remove outlier at border**. It asks for two distances in pixels: **Threshold (Border)** from the image edge (default 10) and **Threshold (Circle)** from the edge of the bright circle (default 25). Holes nearer than these become outliers. Unlike XMALab 3, outliers you set by hand stay outliers. Then click **recompute undistortion**.
- **Single bad points.** Choose **toggle outlier**, show grid points or reference points under **points**, and click a point to switch it between used and not used. Then click **recompute undistortion**.

If you leave the workspace or save while changes are waiting, RustXMALab asks whether to recompute first. **Yes** recomputes the undistortion, calibrates the cameras again and marks the trials for recomputation. **Automatically update data when changes are pending without asking** in **View › Settings**, **General**, skips this question.

## What to look at

Under **visualization**, **image** offers the distorted and undistorted grid and five maps of the distortion (angles, distance, horizontal and vertical displacement). **points** chooses which points are drawn. These choices change only what you see.

## Differences from XMALab 3

- A grid turned about 30 degrees, or with a hole missing next to the centre hole, is oriented correctly. XMALab 3 can be 5 to 15 degrees off there, which bends the correction. Other grids give the same result as in XMALab 3.
- **File › Undistort sequence** writes undistorted copies of image folders or videos using a camera's grid, if you need them for another program (see [Export for Other Programs](Export-for-Other-Programs)). If files would be replaced, RustXMALab says how many and asks first.

Next: [Calibration with a Calibration Object](Calibration-with-a-Calibration-Object).
