The CT coordinates of a body's markers are never perfect: the scan has its own resolution, and the markers' centres are placed by hand. RustXMALab can replace the CT constellation by the average shape the markers actually have in the tracked frames, which usually lowers the rigid-body error. Everything on this page works in RustXMALab.

## Optimise a body

1. Track the body's markers through the trial and correct the tracking errors first ([Correcting Tracking Errors](Correcting-Tracking-Errors)): the optimised shape is an average over the tracked frames, so wrong points spoil it.
2. Set the body's reference ([Rigid Bodies](Rigid-Bodies)), from a file or from a frame.
3. Open the body's [Rigid Body Dialog](Rigid-Body-Dialog) (the cube icon in the **Points** window).
4. Tick **optimized from tracked**. The reference becomes the average of the markers' positions, each frame mapped into the body's frame by its transformation, over every frame where the body has a transformation and every marker is tracked (interpolated points are not used). The transformations are then computed again with the new reference.
5. In the Points window the body's cube gets an orange **+**.

Untick **optimized from tracked** to go back to the reference you set; the optimised coordinates are thrown away. **Edit › Undo** also takes the step back.

## After more tracking

**Update Optimzed** (spelled so in the program) computes the transformations again with the optimised reference as it stands; it does not recompute the reference itself. To build the reference again from the frames you have tracked since, untick **optimized from tracked** and tick it again.

## Check the improvement

Compare the rigid-body error before and after: **View › Plot**, plot type **Rigid Body Error**, the body, **3D** ([Plot Window](Plot-Window)). The mean and standard deviation are written under the plot. **View › Project Overview** shows each body's mean 3D error too ([Precision Information](Precision-Information)).

## Keep the optimised coordinates

**Export references** in the dialog saves the body's reference coordinates, the optimised ones when the body is optimised, to a CSV file. The file can be read back into another trial with **Set Body from File**, so the same constellation is used for every trial of an animal.
