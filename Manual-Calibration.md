Manual calibration lets you tell RustXMALab, bead by bead, where the cube's beads are in an image. Use it when clicking the four reference beads does not work: for example when the beads are hard to see, or your cube has no reference shapes.

## Steps

1. In the **Calibration** workspace, select the camera and image, and tick **manual mode** in the Toolbox. A **manual references** list appears with one row per bead of the frame specification. Each row has a button to select the bead, its clicked position, and a check box that says whether the bead is used.
2. Select a bead's row and click that bead in the image. The next row is then selected.
3. Place at least **7** beads; about 9 is better. Spread them widely over the cube, and do not take them all from one face (they must not lie in one plane). Untick the check box of any bead you placed by mistake.
4. Click **compute calibration**. With fewer than 7 beads ticked, RustXMALab says "You need to at least select 7 points for a manual calibration".
5. Untick **manual mode**. Under **visualization**, set **text** to **id** to see which projected bead is which.
6. Add the remaining beads: **Ctrl+click** (Command+click on macOS) on each bead in the image. The nearest projected bead (within 20 pixels) is placed at your click.
7. Click **recompute calibration**, then check the errors in the camera's info box as for an ordinary calibration ([Calibration with a Calibration Object](Calibration-with-a-Calibration-Object)).

## Snapping clicks to the bead

Hold **Alt** while you click to have the click moved to the centre of the bead under it. The method used is set under **Use Detection Method when Alt key is held** in **View › Settings**, **Calibration** (by default **default Xray marker**; choose **none** to switch snapping off). The other choices are for dark blobs, white markers, corners and white blobs. Without Alt, the point goes exactly where you clicked.
