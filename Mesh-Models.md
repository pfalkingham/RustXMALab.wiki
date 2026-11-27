A rigid body can carry a 3D model of its bone, drawn over the X-ray images and in the 3D world view as the body moves. It is a quick visual check that the body's transformations are right. Everything named on this page works in RustXMALab.

## Load a model

1. Make the bone's model as a Wavefront `.obj` file, in the same coordinate system as the body's reference (CT) coordinates, for example by exporting it from the program you used to place the markers on the CT scan.
2. In the **Points** window, click the cube icon beside the body to open its [Rigid Body Dialog](Rigid-Body-Dialog).
3. Under **Visualization**, click **load Obj-file** and choose the file. Its name appears beside the button. A file that cannot be read gives the message "Could not load OBJ-file", and the body keeps the model it had.
4. Tick **Draw bone mesh model**.
5. If the model is in other units than the calibration, set **mesh scale** (1 leaves it as it is).

The model, its scale and whether it is drawn are saved with the project.

## Show it in the camera views

In the **Marker tracking** workspace:

- **Meshmodels** in the **Display Options** panel switches the models on and off in every camera view (**Hide all** hides them with everything else).
- Each camera's info box has a **Transparency** slider (0 to 1) and a check box **Draw transparent bone models**. With the pointer over a camera view, Ctrl and the mouse wheel (Command on macOS) also change the transparency. **Reset** in the info box sets it back to 0.5.
- **Use filtered transformations** in Display Options draws the models with the filtered transformations instead of the unfiltered ones.

![Two camera views with markers](images/camera-tracking.png)
<!-- PICTURE WANTED: a camera view with a bone mesh model drawn over the X-ray image -->

A model is drawn only at frames where the body has a transformation.

## Show it in the 3D world view

Open **View › 3D world view**: every body with **Draw bone mesh model** ticked shows its model in the body's colour. See [3D World View](3D-World-View).
