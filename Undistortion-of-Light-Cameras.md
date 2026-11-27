Ordinary video cameras have no undistortion grid. Their lens distortion (straight lines bowing near the edges, especially with wide-angle lenses) is instead estimated as part of the calibration, using a lens distortion model. This page explains how to switch that model on. Use it only after the camera has been calibrated without it.

## Steps

1. Calibrate the cameras first, without the lens model (see [Calibration with a Checkerboard](Calibration-with-a-Checkerboard) or [Calibration with a Calibration Object](Calibration-with-a-Calibration-Object)). It is best to wait until the board or cube has been found in every image.
2. Open **View › Settings**, go to **Calibration** and tick **show advanced options**.
3. In the **Calibration** workspace, select a calibrated image of the camera. In the Toolbox, under **advanced**, a check box **use camera distortion model** now appears. Tick it for each camera that needs it.
4. Click **recompute calibration**. The camera is calibrated again, now with the lens coefficients.
5. Click **optimize camera setup**. With advanced options on, the **Optimization of camera setup** dialog opens. Choose **With Modeldistortion - norm** so that the lens coefficients are refined together with the cameras (see [Calibration with a Calibration Object](Calibration-with-a-Calibration-Object) for the dialog).
6. Under **visualization**, set **image** to **undistorted** and check that straight edges in the scene now look straight.

The coefficients are shown in the camera's info box (open it with the info button in the view's title bar), under **Modeldistortion**.

![The Calibration settings](images/dialog-settings-calibration.png)

## Good to know

- To remove the lens model, untick **use camera distortion model** and recompute.
- Results that use a lens distortion model can differ a lot from XMALab 3's, which were wrong in several places for such projects (rigid-body poses and errors in particular). See [Coming from XMALab 3](Coming-from-XMALab-3).
