The **3D world view** shows the calibrated cameras, the markers, the rigid bodies and their bone models in 3D, in the calibration's coordinate system. Use it to see that the cameras stand as they did in the lab after calibration, and to watch the animated bones. Everything on this page works in RustXMALab.

Open it with **View › 3D world view**. It is available in the **Calibration** and **Marker tracking** workspaces once the cameras are calibrated.

![The 3D world view](images/world-view.png)

## What it shows

- The world axes at the origin: x red, y green, z blue.
- Each calibrated camera, with its own small axes, the lines of its field of view, and its current image on a plane in front of it.
- In **Calibration**: the beads of the calibration cube at the calibration image shown, the four reference beads in red, green, blue and yellow (not for a checkerboard).
- In **Marker tracking**: every marker with a 3D position at the current frame as a small sphere, the active marker red and the others green; each rigid body that is drawn, as lines from its centre to its points (dotted to its virtual points); and the bone model of each body with **Draw bone mesh model** ticked ([Mesh Models](Mesh-Models)).

**Focal plane distance** sets how far in front of each camera its image plane is drawn. The distance is for viewing only and not to scale.

A camera hidden with the camera selector keeps its outline, but its image plane is empty while it is hidden.

## Moving the view

| To | Do |
|---|---|
| Turn the view | Drag with the left button |
| Move the view sideways | Drag with the middle button, or Ctrl (Command on macOS) and the right button |
| Zoom | Mouse wheel |
| Re-centre; again to go back to the starting view | Right-click, or R with the pointer over the view |
| Move nearer | P with the pointer over the view |

## Playing the trial in the view

In **Marker tracking**, tick **enable** under the view. The view then has its own frame number, slider and buttons (back, play backwards, stop, play, forward) and can play the trial over and over without moving the main window's frame. Untick **enable** to follow the main window's frame again. The camera images are not shown on their planes while the view follows its own frame.
