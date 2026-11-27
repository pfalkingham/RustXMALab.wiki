Every key and mouse shortcut of RustXMALab, as listed in **View › Help** under "XMALab Shortcuts". The keys are XMALab 3's. Where a key says **Ctrl**, use **Command** (⌘) on macOS; the Help window shows ⌘ there.

![The Help window](images/window-help.png)

While you type in a text or number field, the keys it needs (digits, letters, arrows, Delete and the editing keys) go to the field, not to the shortcuts. Press Enter, or click or drag anywhere else in the window, when you are done, and the keys are shortcuts again. In a floating panel's own window only the left and right arrows are shortcuts; for the others click the main window first.

## General

| Keys | What they do |
|---|---|
| Ctrl+N | New dataset |
| Ctrl+O | Open dataset |
| Ctrl+X | Close dataset |
| Ctrl+S | Save dataset |
| Shift+Ctrl+S | Save dataset as |
| ◄ or Q | Go to the previous frame |
| ► or W | Go to the next frame |
| 5 | Go n frames backward (n is set in **View › Settings**, **General**; 10 to start with) |
| Ctrl+5 | Set n, then go n frames backward |
| 6 | Go n frames forward |
| Ctrl+6 | Set n, then go n frames forward |
| Mouse wheel | Zoom |
| Hold the right mouse button while moving | Pan |

## Marker tracking

| Keys | What they do |
|---|---|
| ▲ | Select the previous point in the Points window |
| ▼ | Select the next point in the Points window |
| Click in a camera view | Move the selected (active) point there |
| Ctrl+click in a camera view | Place the next point that is not yet set |
| Ctrl+Z | Undo (see below) |
| Shift+click | Select the clicked point (the nearest marker within 20 pixels) |
| Ctrl+A | Select all points |
| 1 | Track the active point to the previous frame |
| Ctrl+1 | Track the selected points to the previous frame |
| Alt+1 | Track the active point backward (runs on) |
| Alt+Ctrl+1 | Track the selected points backward (runs on) |
| 2 | Track the active point to the next frame |
| Ctrl+2 | Track the selected points to the next frame |
| Alt+2 | Track the active point forward (runs on) |
| Alt+Ctrl+2 | Track the selected points forward (runs on) |
| Esc | Stop tracking and playing |
| 3 | Go to the last tracked frame of the current tracked stretch |
| Ctrl+3 | Go to the first tracked frame of the current tracked stretch |
| 7 | Go to the next frame in which the active point is set in at least one camera but not all |
| Ctrl+7 | Go to the previous such frame |
| I | Fill the gaps of the active point by interpolation |
| Shift+I | Fill the gaps of all points by interpolation |
| H | Hide or show everything drawn over the images |
| C | Centre the camera views on the active marker |

The tracking keys use the ordinary tracking; multi-camera tracking has buttons only (see [Multi-Camera Tracking](Multi-Camera-Tracking)). While a run goes on, only the key of the running run (which stops it) and Esc act.

## Plot window

| Keys | What they do |
|---|---|
| Hold Shift and change the frame | Select the frames from where Shift was pressed to the new frame |
| Hold Ctrl, press the left mouse button and drag | Select the frames from the clicked to the dragged frame |
| Ctrl+click | Remove the selection |
| Backspace or Del (with the plot clicked) | Delete the data of the selected frames, after a question |
| Ctrl+I | Set the interpolation method for the selected frames |
| Ctrl+U | Set the point untrackable for the selected frames |
| O | Mark the selected frames in every event that is drawn |
| Ctrl+O | Unmark them (see below) |
| Mouse wheel | Zoom horizontally |
| Hold Ctrl + mouse wheel | Zoom the left y axis |
| Hold Alt + mouse wheel | Zoom the right y axis |
| Hold the right mouse button while moving | Pan horizontally |
| Hold Ctrl + right mouse button while moving | Pan the left y axis |
| Hold Alt + right mouse button while moving | Pan the right y axis |

## Reprojection or rigid-body error plot, with a threshold set

| Keys | What they do |
|---|---|
| 4 | Go to the next frame above the threshold |
| Ctrl+4 | Go to the previous frame above the threshold |
| Shift+Backspace or Shift+Del | Delete all frames above the threshold, after a question |

## Not in the Help window, and differences from XMALab 3

- **Undo and redo.** Ctrl+Z is **Edit › Undo** and takes back the last change of any kind (a click, a whole tracking run, an import, a deletion), and further changes before it. The Help window still gives XMALab 3's description, where only the last click could be undone. **Edit › Redo** is Ctrl+Shift+Z or Ctrl+Y (new in RustXMALab).
- **Ctrl+O** is both Open dataset and "unmark frames" in XMALab 3, where which one happens depends on what has the focus. In RustXMALab Ctrl+O opens a dataset whenever that is possible; use the **Unmark frames** button of the Events window instead (see [Events](Events)).
- **3** goes to the last frame of the tracked stretch; XMALab 3 went one frame past it when the stretch reached the end of the trial.
- In the **3D world view**, with the mouse over it: **R** centres the view (pressed again, resets it) and **P** zooms in.
- Dialogs close with **Esc**.
