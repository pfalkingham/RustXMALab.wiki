Some programs, such as DeepLabCut or your own scripts, want each camera's images, its calibration and the tracked 2D points side by side. **File › Export › All Trials for External** writes all of that for every trial of the dataset in one go.

## Switch it on

1. Open **View › Settings** and the **General** page.
2. Tick **Enable Option ' Export all for external (requires restart of RustXMALab)**.

The entry **All Trials for External** appears in **File › Export** at once; despite the label, RustXMALab does not need a restart (XMALab 3 does).

## Export

1. Choose **File › Export › All Trials for External**.
2. Pick the folder to write into (**Save to Directory**).
3. The export runs as a job in the **Progress** panel and can be stopped.

## What it writes

For every trial, a folder with the trial's name, and in it one folder per camera, numbered from 0 (`Camera 0`, `Camera 1`, ...). Each camera's folder holds:

| Folder | Contents |
|---|---|
| `calib` | The camera's MayaCam 2.0 file for every calibrated calibration image |
| `images` | The camera's frames of the whole trial as TIFF, undistorted where the camera has an undistortion grid or a lens model |
| `markers` | The camera's 2D points, one file per marker, undistorted coordinates, no header |
| `reprojection_errors` | Each marker's reprojection errors, one file per marker, one column per camera |

The images are written unfiltered, and each camera's folder holds only that camera's images. XMALab 3 puts every camera's images in every camera's folder and runs all but the first camera's through the image filter; that is a fault, fixed here.

## Only one trial, or other options

To export one trial, or with other choices (distorted coordinates, a header row, coordinates starting at 1, y axis up), use the separate entries **2D Points**, **MayaCams 2.0** and **Undistorted Trial images** of **File › Export** ([Export](Export)).
