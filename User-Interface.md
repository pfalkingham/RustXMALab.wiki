This page is a tour of the RustXMALab window: the start window, the three workspaces, the bar at the top, the camera views and their info boxes, and the panels and windows of the View menu. The layout is XMALab 3's; what is new is listed at the end.

## The start window

With no project open the window shows **Recent Files** (the last ten projects opened) and the buttons **New dataset**, **New dataset with external calibration**, **New trial without calibration**, **Open .xma file** and **Open .xma trial file with calibration from another xma-file**. [Getting Started](Getting-Started) says what each one is for.

![The start window](images/start-window.png)

## Workspaces

A project is worked through in three workspaces, chosen with **Workspace** at the top left: **Undistortion**, **Calibration** and **Marker tracking**, normally in that order. The **Toolbox** panel changes with the workspace and holds that step's buttons. When a project opens, RustXMALab starts in Marker tracking if every camera is calibrated (or the project has no calibration), otherwise in Calibration if the undistortion is done, otherwise in Undistortion. A new dataset starts in Undistortion if a camera has an undistortion grid, otherwise in Calibration.

![The Undistortion workspace](images/workspace-undistortion.png)
*Undistortion: the grid image of each camera, and the Toolbox for undistortion.*

![The Calibration workspace](images/workspace-calibration.png)
*Calibration: the calibration images, and the Toolbox for calibration.*

![The Marker tracking workspace](images/workspace-tracking.png)
*Marker tracking: the trial's video in each camera, with the Points window on the left, the Toolbox on the right and the Detailed View and Plot below.*

## The bar at the top

![The bar above the camera views](images/top-bar.png)

From left to right:

- **Workspace**: the three workspaces.
- A warning in dark red, **Camera calibration is not optimized! !**, shown in Marker tracking when the cameras were calibrated from more than one calibration image and have not been optimised together (see [Calibration with a Calibration Object](Calibration-with-a-Calibration-Object)).
- **Trial** (Marker tracking only): the trial shown. The **+** button beside it adds a trial ([Create a Trial](Create-a-Trial)); the cog button opens the trial's settings: the reference calibration, the **Recording Speed** and the filter's **Cutoff Frequency**, **interpolate in 3D**, and the buttons **Change Trial Data**, **Force Update Trial**, **Denoise Images** and **Delete Trial**.
- **View**: how the camera views are arranged: **All Cameras - Full Height** (side by side, scrolling sideways), or **All Cameras - 1 Row Scaled**, **2 Row Scaled** or **3 Row Scaled**.
- The cog after View opens **Select Cameras**, where you untick the cameras you do not want to see. A hidden camera is not loaded, so stepping and playing are faster, and it is not tracked. It is hidden for this session only; the project is not changed.

Every drop-down in the program also follows the scroll wheel: with the pointer over it, one notch moves one entry (so you can change workspace without opening the list). A drop-down inside a page that is itself scrolling, such as a long Settings page, leaves the wheel to the page until you have clicked the drop-down.

Below the camera views, the frame bar (not in Undistortion) has the play and step buttons, the frame number and a slider. The two numbers at either end of the slider are the trial's first and last frame; clicking one lets you change it.

## Camera views and their info boxes

Each camera has its own view, titled with the camera's name and the image shown. Above the image are a **Zoom** box (in percent), a button that fits the image to the view, and an info button. The mouse wheel zooms, and dragging with the right button moves the image.

The info button opens the camera's info box, which depends on the workspace:

- **Undistortion Info**: how many grid points are used (**Nb Points**) and their mean **Error** with its spread.
- **Calibration Info**: focal length, camera centre, lens distortion, rotation and translation, the errors in the current frame and in all frames (distorted and undistorted), how many frames are calibrated and the inliers; and **Scale** and **Bias** for brightness and contrast.
- **Digitization Info** (Marker tracking): **Scale** and **Bias**, the **Transparency** of bone models drawn over the image (also changed with Ctrl and the mouse wheel in the view), **Draw transparent bone models**, and **Reset**. Scale and bias are saved with the project.

![A camera view's info box in the Calibration workspace](images/camera-info-box.png)

*The info box of camera 1 in the Calibration workspace. In Marker tracking the box holds the scale, bias and transparency controls instead.*

![Two camera views in Marker tracking](images/camera-tracking.png)

## Panels and windows

Most panels belong to Marker tracking and appear only there. The Toolbox and Points cannot be switched off; the others are switched on and off in the **View** menu.

- **Toolbox**: the buttons of the current workspace (all workspaces).
- **Points**: the markers and rigid bodies of the project, with a cog per marker for its settings; right-click a marker to change its description and for more actions. **Show marker status** adds a coloured box per camera ([Marker Status](Marker-Status), [Create or Import Points](Create-or-Import-Points)).
- **Display Options**: what is drawn over the images: **Marker cross**, **Marker Ids**, **Epipolar line**, **Rigid body constellations**, **Meshmodels**, **Use filtered transformations**, **Hide all**, and **filter images**, a filter for viewing only, with **Strength** under it: how much of the filter the views show, from the images as recorded (0 %) to the filter as set (100 %). The box scrolls when its panel is too low to show every control.
- **Detailed View**: an enlarged view of each camera around the active marker. A click there places the point exactly where you click, without snapping to a detected marker. It has its own scale and bias.
- **Plot**: plots of 2D and 3D positions, distances, reprojection errors and rigid-body movements ([Plot Window](Plot-Window)).
- **Events**: named ranges of frames, such as a foot touching the ground ([Events](Events)).
- **3D world view**: the cameras, points, rigid bodies and bone models in 3D, which you can turn and zoom, with its own frame bar (Calibration and Marker tracking; [3D World View](3D-World-View)).
- **DetectionSettings**: how the active marker is detected, with the stages of the detection shown at the last point clicked ([Marker Settings](Marker-Settings)).
- **Project Metadata**: the information that came with data from the XMA Portal.
- **Project Overview**: the project's files and quality figures ([Precision Information](Precision-Information)).
- **Help**: the link to this manual and a table of every keyboard shortcut ([Keyboard Shortcuts](Keyboard-Shortcuts)).
- **Settings** and **About** are in the View menu too ([Settings](Settings)).
- **Output** (the Console): the program's messages: errors, warnings, what an export wrote, the summary of a multi-camera tracking run. Hidden at first; **View › Output** shows it in any workspace.

![The Display Options window](images/panel-display-options.png)

![The Help window](images/window-help.png)

### Moving panels

Panels can be docked at the sides of the window, stacked on top of each other as tabs, or floated as separate windows:

- Drag a panel by its title row (or its tab) to another place in the window.
- The small button on the right of the title row floats the panel; double-clicking the title row does the same.
- A floating panel is a window of its own. Its dock button, a double-click on its title row, or dragging its grip onto the main window puts it back.
- **View › Lock UI Panes** fixes every panel where it is, so that nothing is moved by accident.

RustXMALab remembers where you left the panels.

## What is new compared with XMALab 3

- **View › Reset layout**, the last item of the View menu, puts every panel and the main window back where they were on the first run. Use it when a panel has opened where you cannot see it, for example after a second monitor was unplugged. Starting the program with `rustxmalab --reset-layout` does the same.
- **Light and dark themes.** **View › Theme** offers **Light**, **Dark** and **Follow System**; Follow System follows your computer's light or dark setting as it changes. Colours that carry meaning (marker status colours, plot curves, overlays) are the same in both.
- **Unsaved changes are marked.** A `*` after the project's name in the window title means there are changes not yet saved. Closing, opening another project or quitting asks **Save changes?** only then.
- **Undo and redo for everything**: **Edit › Undo** (Ctrl+Z) and **Edit › Redo** (Ctrl+Shift+Z or Ctrl+Y); on macOS, Command instead of Ctrl. XMALab 3 could undo only the last point placed.
- **Recovery copies.** While a project has unsaved changes, a copy is saved every 5 minutes next to the project as `<name>.recovery.xma`. If the program stops unexpectedly, the next time you open the project RustXMALab offers the recovered version. See [Troubleshooting](Troubleshooting); the interval is set in [Settings](Settings).
- **Long jobs do not freeze the window.** Tracking, refinement, undistortion, calibration, optimisation and exports show their progress in a Progress panel, and tracking, refinement and exports can be stopped.
- **Stacked panels have their tabs at the top**, and floating panels are ordinary windows of your system.
- **Links open in your browser or mail program** (in Help, About and Welcome).
