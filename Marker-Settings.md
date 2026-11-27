Each marker has its own detection settings: how a click or a tracking step finds the bead's centre. The defaults suit small, dark, spherical X-ray beads; markers of another kind track better once their settings are changed. This page covers the marker's settings dialog and the **Detection Settings** window, where you can see what the detection does.

## The marker's settings

Click the cog at the end of the marker's row in the Points window. The **Marker** dialog has:

- **Detectionmethod**: how the bead's centre is found (the list below).
- **Threshold offset in percent** (0 to 100): shifts the grey level that separates the bead from its background. New markers take the value of "Default detection threshold for new markers" in **View › Settings**, **Tracking** (8 unless changed).
- **Maximum penalty for prediction distance (in percent)** (0 to 100, 50 for a new marker), under **Tracking**: how strongly tracking prefers a match close to where the marker is predicted to be over a better-looking match further away. Raise it if the tracker jumps to a neighbouring bead; lower it if a fast marker is left behind.

**OK** writes your changes as one undo step; **Cancel** writes nothing. In a trial linked to the Default trial the detection method cannot be changed here, and in the Default trial itself the threshold and penalty cannot.

<!-- PICTURE WANTED: the Marker dialog opened from a marker's cog in the Points window -->

To give several markers the same method at once, select them in the Points window, right-click, and choose **Change Detectionmethod of selected Points**.

## The detection methods

| Method | For |
|---|---|
| **default Xray marker** | Dark, spherical beads in X-ray images (the default) |
| **xray marker (center of mass)** | Dark markers that are not spheres: takes the centre of mass of the dark pixels instead of fitting an outline |
| **Blobdetection** | Larger round dark blobs |
| **white marker** | Bright beads on a dark background, as in light video |
| **white Blobdetection** | Larger bright round blobs |
| **corner detection** | Sharp corners, such as a checkerboard's |
| **no detection** | No snapping: the point stays exactly where you click, and tracking uses the image match alone |

## The Detection Settings window

**View › DetectionSettings** opens a small window that shows, for the active marker, each stage of the detection at the last point you clicked:

1. Open the window and click the marker's bead in a camera view.
2. Choose the stage in the first list: **Input**, **Blurred Orignial**, **Difference (Original - Blurred)**, **Median filtered Difference**, **Thresholded Difference**, **Blurred Thresholded**, **Detected**. "Detected" shows the outline found, or "Nothing detected".
3. Change **Detectionmethod** or **Threshold offset in percent** here and the picture is computed again at once. The change is made to the active marker (one undo step each).

**draw crosshair** marks the clicked point in the picture. The stages are shown for **default Xray marker**, **xray marker (center of mass)** and **white marker**; for the other methods the window says "Method not supported", but the method can still be changed from it. The window closes when you leave the Marker tracking workspace.

![The Detection Settings window](images/dialog-detection-settings.png)

A good threshold leaves the bead as one clean white shape in **Thresholded Difference**, without its neighbours or the background joined to it.

## Differences from XMALab 3

- The Detection Settings window changes the method of any marker. XMALab 3 ignored the choice for blob, corner and "no detection" markers.
- Detection works on the image at its own bit depth (16-bit TIFF or PNG, `.cine`); XMALab reduces such images to 8 bits first.
