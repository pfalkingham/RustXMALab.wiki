The **Plot** window draws the trial's data against the frame number: marker positions, distances, reprojection errors and rigid-body transformations and errors. It is the main tool for finding tracking errors and judging the filter, and it can also delete data over a range of frames. Open it with **View › Plot** in the **Marker tracking** workspace.

![The Plot window showing 2D positions](images/plot-2d-positions.png)

## Plot types

Choose one in **Plot type :** at the bottom left. The controls beside it change with the type.

| Plot type | What it draws | Choose |
|---|---|---|
| **2D positions** | The marker's x and y position in the image | **Camera :** (one camera or All Cameras), **Marker :** |
| **3D positions** | The marker's reconstructed x, y and z | **Marker :** |
| **Marker to Marker distance** | The 3D distance between two markers, or a marker and a virtual point | the first and second **Marker :** |
| **Reprojection Error** | How far, in pixels, the marker's 2D point lies from its reconstructed 3D point projected back into the camera | **Camera :**, **Marker :**, **Error threshold :** |
| **Rigid Body transformation** | The body's rotation and translation | **Rigid Body :**, filtered or not, and which part: Full, Euler Angles, Translation, Yaw, Roll, Pitch, X, Y or Z |
| **Rigid Body Error** | How well the body's reference fits its tracked markers, frame by frame | **Rigid Body :**, filtered or not, **3D** or **2D**, **Error threshold :** |

Choosing a marker or body in the plot also makes it the active one in the **Points** window, and the other way round. The labels under the plots give means and standard deviations where they apply.

![3D positions of one marker](images/plot-3d-positions.png)

![Distance between two markers](images/plot-marker-distance.png)

![Reprojection error of one marker with the error threshold](images/plot-reprojection-error.png)

![Rigid body transformation](images/plot-rigid-body-transformation.png)

![Rigid body error](images/plot-rigid-body-error.png)

## Filtered and unfiltered

For the two rigid-body plots a list offers **Unfiltered**, **Filtered** or **Both**. **Both** draws the two together, which is how you judge the cutoff frequency ([Filtering](Filtering)). Filtered data needs the trial's recording speed and cutoff frequency to be set.

**Update** (rigid-body plots only) recomputes and filters every rigid body of the trial. RustXMALab keeps them up to date after every change anyway, so you rarely need it; it is there as in XMALab.

## Error threshold

For **Reprojection Error** and **Rigid Body Error**, **Error threshold :** draws a line at that value. With it set:

- the key **4** jumps to the next frame whose error is above the line, Ctrl+4 (Command+4 on macOS) to the previous one;
- Shift+Delete deletes the marker's data (or the body's markers' data) at every frame above the line, after asking.

## Display status and Display time

- **Display status** (2D positions, 3D positions, Reprojection Error) adds a row per camera under the plot coloured by each point's status (tracked, set by hand, interpolated and so on; [Marker Status](Marker-Status)).

![2D positions with the status rows](images/plot-status.png)

- **Display time** (shown when the trial has a recording speed) labels the horizontal axis in seconds instead of frames.

## Moving around the plot

- Click or drag in the plot to go to that frame.
- The mouse wheel zooms the frame axis; Ctrl and the wheel zooms the left value axis.
- Drag with the right button to move along the frames.
- **Fit plot** brings the whole trial and all values back into view.

## Selecting frames

Hold Ctrl (Command on macOS) and drag across the plot, or hold Shift while you change frame (with the keys, the slider or a click). The selected frames show as a yellow band. Then:

- Delete or Backspace (with the plot focused) deletes the data of the plotted marker, or of the body's markers, in those frames, after asking;
- Ctrl+U deletes it and marks those frames untrackable ([Untrackable Markers and Interpolation](Untrackable-Markers-and-Interpolation));
- Ctrl+I sets an interpolation method for the active marker over the range;
- O and Ctrl+O mark and unmark the range in the events that are drawn ([Events](Events)).

Each of these is one undo step (**Edit › Undo**).

## Export

**Export** saves what is plotted to a CSV file (**Save PlotData**, `PlotData.csv` by default). The first column is the frame number, then one column per plotted value. It covers the trial's frames from its start frame to its end frame (as set in the frame bar), not the selected frames.

## A second plot: "+"

The **+** button at the right opens a CSV file of your own (for example force or EMG data) and draws it in a second plot above the first, sharing the frame axis. You are asked how many data values the file has per frame (1 when it has one line per video frame). **-** hides the second plot again.
