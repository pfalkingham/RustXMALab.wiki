Refinement moves each tracked point of the chosen markers to the centre of the marker as found by fitting a smooth surface (a polynomial) to the image around it. On round bead markers it usually lowers the reprojection error. It is meant for round markers; on markers of other shapes it can move points the wrong way.

## Refine markers

1. In the **Marker tracking** workspace, finish tracking and correcting the markers first.
2. In the **Points** window, select the markers to refine (Shift-click or Ctrl-click, Command-click on macOS).
3. Right-click one of them and choose **Refine center of selected Points by polynomial fit**.
4. **Which points do you want to refine?** offers three choices:
   - **set from Mainwindow + tracked** (the first, chosen at the start): points found by tracking and points you clicked in a camera view;
   - **only tracked**: points found by tracking only;
   - **All (including set from detailwindow)**: also points you placed by hand in the **Detailed View**, which are otherwise left exactly where you put them.
5. **Select Range**: give the first and last frame (**From**, **to**; the trial's start and end frames at first) and press **OK**.

The refinement runs frame by frame in every camera, with **Refining center** in the Progress panel. **Cancel** stops it; the frames already done stay refined.

Each refined point is marked as optimised in its status (for example tracked becomes tracked and optimised; see [Marker Status](Marker-Status)). The point's marker size is updated from the fit. Points of white markers (detection method white marker or white blob detection) are refined as bright spots, all others as dark ones.

## It can be undone

In XMALab 3 a refinement could not be taken back. In RustXMALab the whole refinement, including one stopped with **Cancel**, is one step: **Edit › Undo** (Ctrl+Z, Command+Z on macOS) puts every point back where it was.

## Check the result

Open **View › Plot**, choose **Reprojection Error** and the marker ([Plot Window](Plot-Window)), and compare the mean error before and after (undo and redo with Ctrl+Z and Ctrl+Shift+Z to see both). If a marker's error grew, undo the refinement and run it again without that marker.

On images deeper than 8 bits the refinement works on the image at its full depth, where XMALab 3 reduces it to 8 bits first, so results on such images differ from XMALab's (see [Coming from XMALab 3](Coming-from-XMALab-3)).
