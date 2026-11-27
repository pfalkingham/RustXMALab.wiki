Every rigid body has its own settings window. Open it with the cube icon at the right of the body's row in the **Points** window. Its title is **RB :** followed by the body's description. To make a rigid body in the first place, see [Rigid Bodies](Rigid-Bodies).

![The rigid body dialog](images/dialog-rigid-body.png)

## How changes are applied

Most controls change the body as soon as you use them. **Cancel** closes the window but does not take those changes back. Use **Edit › Undo** (Ctrl+Z, Command+Z on macOS) for that: each change is its own undo step. The exception is the **Correspondances** box, which is applied only when you press **OK**.

Unlike XMALab 3, opening the dialog changes nothing, and after any change the body's transformations and filtered transformations are brought up to date at once.

## Correspondances

One row per reference point, with the point's name, a list of the body's markers, and the chosen marker's description. Choose which marker each reference point belongs to. A marker may be used only once; if you choose one twice the dialog says so and stays open.

## Visualization

- **Draw Rigid body**: show or hide the body in the views.
- The colour swatch: the body's colour. A colour picker opens; **OK** applies the colour, **Cancel** keeps the old one.
- **load Obj-file**: load a bone model for this body (Wavefront `.obj`). Its file name is shown beside the button.
- **Draw bone mesh model**: draw that model. Available once a model is loaded.
- **mesh scale**: scales the model, for example to convert its units to those of the calibration.

More on bone models: [Mesh Models](Mesh-Models).

## Filter

- **Override Trial Cutoff Frequency**: tick it to filter this body with its own cutoff frequency, entered in the box beside it, instead of the trial's. Unticked, the box shows the trial's cutoff.

Read [Filtering](Filtering) before choosing a cutoff: the number does not mean the same as in XMALab.

## Virtual Points

- **Add virtual point**: adds a point that is not a marker, defined in this body's frame. The steps are on [Virtual Points](Virtual-Points).
- **Delete all virtual points**: removes every virtual point of this body at once, without asking (undo brings them back).

The names of the body's virtual points are listed in this box.

## Reference buttons

- **Set Body from File**: read the body's reference coordinates (CT coordinates) from a CSV file. If the body already has references, you are asked first. A file that does not fit the body is refused with a message, and the body keeps its old references.
- **Set Body from Frame**: asks for a **Frame Number** and takes the markers' 3D positions at that frame as the reference. Every marker of the body must have a 3D position there. Not available in the Default trial.
- **Reset To Marker References**: throws away references set from a file or a frame and goes back to the markers' own CT coordinates (or to none). You are asked first when this would lose references.
- **optimized from tracked**: replace the reference by the average shape of the tracked markers. See [Optimizing Rigid Bodies](Optimizing-Rigid-Bodies).
- **Update Optimzed** (spelled so in the program): recompute the transformations with the optimised reference. Available while **optimized from tracked** is ticked.
- **Export references**: save the body's reference coordinates (the optimised ones when optimised) to a CSV file, in the same two-line form that **Set Body from File** reads.

## When the controls are greyed out

In a trial linked to the Default trial (**from default** ticked in the Points window), every group of this dialog is greyed out: the body is edited in the Default trial.
